---
name: gomoku-classical-engine
description: "Analyze/explain the Gomoku repo's classical_worker engine (pattern scoring, threat tables, PVS search) and audit it for dead code / duplicated definitions."
---

## Gomoku classical_worker engine

Repo root: `E:/Gomoku`. `classical_worker/` is a pure-CPU deterministic classical Gomoku engine (not MCTS/RL).

### Files (state after the 2026-11-17 cleanup, commits ce84ffc + 9ae7043)
- `patterns.py` — 6-cell window base-3 codes (`3^6=729`), `WINDOW_SCORES[code] = (black, white)` built by classifying a window and the swapped one. Shape weights in `SHAPES`: five 10_000_000, open_four 120_000, four 15_000, open_three 6_000, closed_three 600, open_two 300, closed_two 50, one 2. `OPEN_THREE_PATTERNS` is the single source for the open-three patterns.
- `position.py` — board, incremental `totals` (only windows through the played cell are re-scored on play/undo), Zobrist hash, `neighbours()` (radius fixed at 1, cached). `evaluate(p) = totals[p] - totals[other]`. No `copy()`/`recount()` wrappers — rebuild with `Position(position.grid)` (it re-`_recount`s).
- `threats.py` — 9-cell threat table (3^8 precomputed) giving five / five_points / open_threes plus `Threat.rank`; `forced_moves`, `five_moves`, `VCF` (attacker-only). No `ordered_moves`, no `open_fours` column.
- `tt.py` — bounded transposition table, EXACT/LOWER/UPPER, mate-score normalisation, `SIDE_KEY[player]`. `hits` is a counter only a test reads (it is how the test proves the table is used).
- `search.py` — iterative deepening 2..N (default depth 8, width 12), PVS/alpha-beta, killer moves, history heuristic, hard deadline budget*0.95 + soft budget*0.85, node counter checked every 16 nodes. No `max_nodes` knob (nobody set it; the branch was unreachable).
- `engine.py` — adapter: board -> `Position`, per-game config (depth/width/time_budget).
- `benchmark.py` — v2 vs frozen v1 self-play benchmark; `BENCHMARK_*` constants = 0.2 s/hand, VCF 0.10.

**Removed:** `shapes.py` (whole-line shape enumeration) and the `VCT` class — VCT was unreachable by default (`vct_budget = 0`) and `doc/03` had recorded that enabling it lowered the win rate. `CLASSICAL_VCT_BUDGET` no longer exists. `az_worker` has its own independent VCT in `az_worker/vcf.py`.

### Root decision order in `best_move`
1. Own five-in-a-row available -> play it.
2. Opponent has exactly one five point -> block it.
3. Opponent has >=2 five points -> VCF.
4. Else if `vcf_budget > 0` -> VCF.
5. Else iterative-deepening PVS root; the root move list is ordered once and reused by the first `_root` call.

### Conventions / gotchas
- Candidate cells = empty cells within radius 1 of an existing stone (radius 2 measured much worse under tight time budgets; the knob was removed).
- `Undo` stores window-code deltas so undo never rescans the board.
- `Threat.five` means "playing here completes five" (the 9-cell table fixes the centre cell as own), so it is NOT "board already won".
- All engine defaults live only in `config.py` (`DEFAULT_*`); `engine.py` and `search.py` import them.
- The benchmark is time-budgeted, so the score moves with machine load: measured 14/6, 17/3 and 19/1 wins over 20 games on an idle machine, 7/13 twice on a loaded one (average 0.140 s, p95 0.204 s, completed depth 2.1). To compare engine changes, budget by node count, not seconds (`Searcher` lost its `max_nodes` knob, so re-add ~3 lines if a node-budget benchmark is wanted).
- Doc source of truth: `doc/03-classical-engine.md`.
- Tests: `classical_worker/tests/` (python) and `tests/contracts/classical_worker_test.go` (the Go contract test needs `OPENAI_API_KEY` for the llm worker, so it only passes with a key present).

### Cost model (measured 2026-11-18, 24-stone position, 50 candidate cells)
- `forced_moves` on 50 candidates: **780 us** (it classifies every candidate twice: attack + defence).
- one `classify` per candidate: **390 us** for all 50 -> ~7.8 us each.
- `play` + `undo`: **35 us**.
- Throughput: ~**4,000 nodes/s** (0.2 s/hand -> ~375 nodes, completed depth 3). The per-candidate double threat classification dominates node time; that is why the average completed depth is only ~2.1.
- `Searcher.nodes` is incremented only inside `_pvs` — root nodes and VCF nodes are NOT counted, so the node metric under-reports real work.

### Board/table geometry (useful when reasoning about coverage)
- 15x15 board has **500** legal 6-cell windows (150 horiz, 150 vert, 100 diag, 100 anti-diag).
- A cell lies in at most **24** windows (4 directions x 6 start offsets) -> incremental re-score is ~288 cell reads vs ~3000 for a full recount (~10x).
- `WINDOW_SCORES` = 729 entries; `THREAT_TABLE` = 6561 entries.

### Mate-score normalisation (easy to misread)
`_pvs` records a mate as `MATE_SCORE - (ply + 1)` (absolute ply). `to_table(v, ply)` adds `ply` for positive mate / subtracts for negative, `from_table` reverses it. Net effect: the table stores the node-relative distance `MATE_SCORE - d`, and reading restores `MATE_SCORE - (d + ply)`, so "mate in d" compares correctly across search depths.

### Known rough edges (all present in code, do not treat as bugs to "fix" without asking)
- Window score is a continuous proxy, not exact shape counting (one open four is counted in several sliding windows).
- VCF never checks opponent counter-fours; only "opponent can make five immediately".
- Open-three detection is exact string equality against `OPEN_THREE_PATTERNS` -> conservative under-detection, never over-detection.
- `forced_moves` truncates wins/blocks lists by `limit` too.
- TT clears wholesale when full; first move is always tengen (7,7); single-threaded.

### Dead-code audit recipe (repeatable)
1. AST scan: list every `def` in the package, count references across the WHOLE repo (not just the package) — catches functions used only by another worker or only by tests.
2. Branch sweep: dump every `if/elif/raise` from the package's own files and judge reachability by hand. Typical finds: parameters nobody ever passes (`max_nodes`), always-true conditions (`if move is not None` on a function that always returns a value), vacuous range guards (`start <= 4 <= start + 4` for `start in range(5)`).
3. Distinguish "unreachable" from "defensive contract": guards that public API calls can trigger (full board, empty candidate list, occupied cell) stay.

### Committing in this repo (worked example)
- `core.autocrlf=true`: the repo stores LF. Files written by `write`/bash scripts can land as CRLF blobs and show up as a whole-file rewrite — normalise them back to LF before committing (`read_bytes().replace(b"\r\n", b"\n")`).
- The `commit` tool only journals edits made through the edit/write tools. Lines written by bash/python scripts are "unrecorded" and land under Review / "not yours" — select them explicitly with `take(path)`, otherwise the commit silently omits the deletion (e.g. `classical_worker/shapes.py`).
- Commit style in this repo: `scope: short description` with `-` bullet body lines.
