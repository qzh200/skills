---
name: gomoku-mygo-workflow
description: "Workflow for the Gomoku/MyGo repo: offline Go builds, Go+Python tests, the shared aiworker protocol, the v2 window/threat/PVS/VCF engine, board-vs-API coordinates, LLM prompt-repair rules, documentation layout, and the OpenAI reasoning-model recipe"
---

# Gomoku / MyGo project workflow

Repo: `E:/Gomoku` — Go platform (`mygo` module) + Python AI workers.
The MyGo native-UI stack (Lobe MyGo + MyGo, headless tester, GPU snapshots)
is covered by the `lobe-mygo-native-desktop-apps` skill; this one covers the
project-specific workflow around it.

## Layout

| Path | What |
| --- | --- |
| `cmd/app/` | desktop app + API entry point |
| `internal/domain/gomoku/` | rules, board, moves |
| `internal/application/`, `internal/repository/`, `internal/scheduler/` | app services, storage, leases |
| `internal/transport/http/` | RESTful API (frozen contract in `api/openapi.yaml`) |
| `internal/config/` | engine registry config + runtime token file |
| `ui/` | desktop interface (MyGo + Lobe MyGo components) |
| `aiworker/` | **shared** worker protocol (`protocol.py`) and settings/token lookup (`settings.py`) |
| `classical_worker/` | traditional engine: `patterns`, `position`, `threats`, `tt`, `search`, `engine`, `config`, `benchmark` (no `shapes.py`, no VCT) |
| `classical_worker/tests/fixtures/` | frozen v1 engine, imported only by `benchmark.py` |
| `llm_worker/` | LLM engine (OpenAI-compatible protocol) |
| `az_worker/` | AlphaZero engine (features, threats, tactics, network, mcts, selfplay, dataset, train, vcf, arena, inference) |
| `mock_worker/` | reference single-file worker |
| `tests/contracts/` | Go contract tests (drive the real Python workers) |
| `doc/` | Chinese technical documentation (8 files, see below) |
| `README.md` | Chinese default GitHub README |
| `README.en.md` | English mirror; keep the same section order and links |

Both real engines plug into `aiworker.protocol.Worker`, which only needs an
object with `choose_move(board, history, player, last_move, config)`. Engine
code contains no HTTP; protocol code contains no game logic.

## Documentation layout (restored 2026-11-17)

The old "all markdown docs were stripped" state is over. Keep these in sync
with code; they are not generated.

| File | Covers |
| --- | --- |
| `README.md` | Chinese default README: badges, architecture, quick start, config, API, tests, limitations |
| `README.en.md` | English mirror; keep the same section order and links |
| `doc/README.md` | doc index, system overview, engine table, coordinate invariants |
| `doc/01-mygo-architecture.md` | domain model, services, concurrency, auth, HTTP, startup |
| `doc/02-worker-protocol.md` | worker contract, long polling, leases, idempotency, failures |
| `doc/03-classical-engine.md` | windows, incremental eval, threats, PVS, TT, VCF |
| `doc/04-llm-engine.md` | threat primitives, prompt, parsing, retries, reasoning models |
| `doc/05-az-engine.md` | 9 planes, bitboard threats, tactics, network, MCTS, training, arena |
| `doc/06-desktop-ui.md` | UI layers, board geometry, interaction, replay, themes |
| `doc/07-comparison-and-operations.md` | engine comparison, evaluation, env matrix, runbook, troubleshooting |

Rules:

- `README.md` is the default Chinese entry; `README.en.md` is the English
  mirror. Do not make English the default.
- Every README has a top language switch (`简体中文 · English`) and a badge
  block (Go, Python, OpenAPI, engines, status, PRs, GitHub stars/forks,
  last commit). Repo is `qzh200/Gomoku`.
- Badges use shields.io; static labels for versions, dynamic GitHub badges
  for stars/forks/last-commit.
- Use `<br/>` for line breaks inside Mermaid node labels, not `\n`.
- When a protocol, default parameter, engine algorithm, or UI behaviour
  changes, update the matching `doc/` file and the README summary table.
- After editing, verify relative links and anchors, and that code fences are
  balanced, before committing. A small Python checker is enough.
- Commit with the `commit` eval namespace, not `git add`/`git commit`.

## Build and test

```sh
GOPROXY=off go build ./...            # this workstation has no module proxy
gofmt -l . && GOPROXY=off go vet ./...
GOPROXY=off go test ./... -count=1
python -m unittest discover -s classical_worker/tests -t .
python -m unittest discover -s llm_worker/tests -t .
```

`go test ./tests/contracts/` spawns the real Python workers against a
`httptest` server — an AI-vs-AI game needs **both** engines running, otherwise
the side without a worker never moves and the test times out. The contract
tests skip when `python` / `.venv` / torch are missing.

When the worker protocol changes, the stub model in
`tests/contracts/llm_worker_test.go` must follow it, or every turn is refused
and the test burns its 120s deadline instead of failing fast:

- it answers whatever the worker now expects (currently
  `{"move": {"row": r, "col": c}}` in 0-based numbers);
- it reads the board out of the prompt, so the prompt's board format and the
  stub's regex must agree;
- build the JSON body with `json.Marshal`, never `fmt.Sprintf` with `%q` —
  the inner quoted object breaks the outer string.

## Classical engine v2: windows, threats, PVS, VCF

Modules and boundaries:

- `patterns.py` — 6-cell window table, 729 codes, shape weights; no board.
- `position.py` — board, incremental window totals, Zobrist hash, cached
  neighbourhood; `play`/`undo` store the window-code deltas, so undo never
  rescans the board.
- `threats.py` — exact 9-cell threat table (five / five-points / open
  threes), forced moves, VCF.
- `tt.py` — bounded transposition table, EXACT/LOWER/UPPER, mate scores
  normalized by ply.
- `search.py` — iterative deepening + PVS, killers, history, time budget.
- `engine.py` — unchanged `choose_move` surface; reuses one `Searcher` so
  the TT lives across turns.

Defaults: depth 8, width 12, 2.0 s, VCF 0.10, TT 200k entries.
`CLASSICAL_DEPTH/WIDTH/TIME_BUDGET` still work; game `config` overrides them.

### What actually mattered

- **Candidate radius 1, not 2.** Radius 2 roughly triples the neighbourhood
  and cut strength from 80% to 20% at 0.2 s/手. Keep `neighbours()` at one
  cell around stones.
- **Score every candidate once.** `_scored()` returns the ordering key plus
  the winning and blocking cells; `forced_moves` and ordering share it. Don't
  call `wins_with` for every candidate as well.
- **Don't put `window_value` in the order key.** Building 24 window codes per
  candidate dominated the node and capped depth at ~2. The threat ranks,
  killers, history, and row/col tie-break are enough.
- **Hard deadline is 95% of the budget**, checked every 16 nodes in the main
  search and every 8 in VCF. This keeps a 2 s move at ~1.9 s; checking
  every 2048 nodes overshot by 30–50 ms.
- **VCF is sound but must check the opponent first.** After each four, if the
  opponent has any immediate five, the line fails; if the attacker has two
  five points, it wins.
- **VCT was removed from the classical engine** (commit `ce84ffc`): the
  root-only defence did not generate counter-fours and enabling it lowered
  the win rate. `CLASSICAL_VCT_BUDGET` no longer exists. `az_worker` keeps
  its own independent VCT in `az_worker/vcf.py`.
- **No LMR.** A quiet cell is often the only defence; the width and forced
  moves already keep the tree narrow.

### Benchmark

```sh
python -m classical_worker.benchmark --games 20 --budget 0.2
```

The frozen v1 engine is under `tests/fixtures/`; only `benchmark.py` imports
it. Time-budgeted, so the score moves with machine load: measured 14/6, 17/3
and 19/1 wins on an idle machine, 7/13 twice on a loaded one (average 0.140 s,
p95 0.204 s, completed depth 2.1 in both loaded runs). `--vcf` overrides the
share.

### Tests worth keeping

- incremental totals and Zobrist equal a full recount after random play/undo;
- `classify(...).five == position.wins_with(...)` for every neighbour;
- PVS+TT value equals an unpruned negamax at fixed depth/width;
- VCF finds a double four and refuses a line where the opponent wins first;
- a timeout leaves the board exactly as found.

## LLM worker: token and parameters

- MyGo writes the effective engine registry to `configs/engines.runtime.json`
  (mode 0600, gitignored) **after** the listener binds. The worker reads its
  own token from there, so **start MyGo before the worker** — MyGo regenerates
  random tokens on every start.
- Worker parameters live in `<package>/.env` (templates: `.env.example`); the
  environment wins over the file.
- Only `OPENAI_API_KEY` is truly required once MyGo is running.
- Engine id defaults: `llm` for `llm_worker`, `classical` for
  `classical_worker`, `az` for `az_worker`; `MYGO_ENGINE_ID` overrides.

## The LLM worker speaks 0-based (row, col)

The model is told the position in **0-based numbers** and answers in the
same numbers. Nothing is translated on the way in or out.

The whole user prompt (`engine._messages`):

```
棋盘是 15 行 × 15 列，行号和列号都从 0 数到 14。
我方（白棋）的棋子坐标：(7, 8) (7, 9)
对方（黑棋）的棋子坐标：(5, 9) (6, 8) (7, 7)
白棋没有连成三子以上的棋子。
黑棋连成一线的地方：(5, 9)-(6, 8)-(7, 7)（3 连，延伸端：(4, 10)、(8, 6)）。
最后一手是黑棋，下在 (5, 9)。
请给一个空点落子，只输出 {"move": {"row": 行号, "col": 列号}}。
```

- `SYSTEM_PROMPT` is written in **player voice**: "你在下一盘五子棋 …".
  Never call the model an engine ("你是五子棋引擎" is wrong and the user
  rejected it): it plays one side of a game, it is not a search engine.
- Decision order in the system prompt, matching the threat lines: own five
  point (win now) → opponent's five point (must block; an own 活四 is one
  tempo too slow) → own open-four point → own four-maker while the opponent
  has no five point (tempo grab) → opponent's open-four point → else build
  nearby. The prompt is explicitly **aggressive** at the user's request:
  造四、造活三、逼对手来堵, defend only against a real five/open-four.
  Do not write "先看自己能不能连成五子": the vague version reads as an
  invitation to extend your own row, which is how the model lost game_002.
- The user message opens with a single `这一手：…` line computed from the
  threat data — "对方下在 (9, 13) 就成五，必须堵这里" / "白棋下在 (7, 7)、
  (7, 11) 就成活四" / "黑棋有 2 个成五点 …". A numbered rule list alone was
  not enough: on game_003 the model followed 成活四 instead of blocking an
  immediate five and lost on move 27. With the `这一手` line the same position
  answers (9, 13) 3/3.
- The prompt body: size, both stone lists (`board.stone_list`), then a
  `对方的棋形` / `我方的棋形` block from `board.describe_threats`, then the
  last move. Nothing else — no ASCII grid, no move history, no `_plan`
  attack/block verdicts, no engine-config dump.
- No 1-based label parsing and no `parse_move_strict`: answers are JSON
  `{"move": {"row": r, "col": c}}` in 0-based numbers, bounds-checked. A
  label answer (`H8`) is now simply rejected and retried.

### Threat classification (`board.py`)

Three primitives, all exact, no pattern tables:

- `wins_with(board, player, row, col)` — would this stone make five.
- `five_points` — empty cells where the side wins next move. One = 冲四,
  two or more = 活四 / 双四 (unstoppable, so the prompt says so).
- `four_makers` — empty cells where a stone creates two five points
  (活四 maker, i.e. the 活三 ends) or exactly one (冲四 maker, i.e. a 眠三 /
  跳三 point). Only cells within two cells of a stone matter; that radius is
  sufficient because a five-window always has a stone within two of the
  played cell.
- Broken patterns (跳三 / 跳四) fall out for free: the "make a stone, then
  look for new five points" definition does not care whether the run is
  contiguous. Never reintroduce a contiguous-run scanner
  (`connected_lines`/`describe_lines`) — it misses them.
- Early exit: when a side has any five point, the maker lists are irrelevant
  and are not emitted (they used to spam 24 cells).
- Cost: ~2 ms per side on a 15×15 board, ~11 ms mid-game for both sides.

### Measured: dry coordinates lose, line text wins

`deepseek-flash`, 3 samples per cell, position from the bug report (black
`(7,7)(6,8)(5,9)` = a diagonal open three, white to move at move 6):

| prompt | move played |
| --- | --- |
| stones + last move only | `(7, 10)` 3/3 — builds its own row, ignores the diagonal three, loses |
| + 0-based ASCII grid | `(8, 10)` 3/3 — still cannot read a diagonal out of the grid |
| + `describe_lines` for both sides | `(8, 6)` 3/3 — correct block |

Same prompt also verified on: extend own three to four (`(7,11)` 3/3), make
five from four (`(7,7)`/`(7,12)` 3/3), empty board first move (`(7,7)` 3/3).
The screenshots of a lost game (白 I8-J8-K8-L8 while black ran H8-I7-J6-K5)
reproduce exactly with the coordinate-only prompt, so a "the LLM plays blind"
report means this row of the table, not a model problem.

- Answers are parsed as 0-based `row`/`col` with bounds checking; a 1-based
  answer is **not** auto-corrected. `parse_move` also accepts the label forms
  `{"move": "H8"}` / bare `H8` (`parse_coordinate`) for models that answer in
  labels; `parse_move_strict` (reasoning text) takes only JSON. (Current code
  may have simplified this; verify `board.py` before relying on labels.)
- The REST API is also 0-based `row`/`col`, so the worker passes the model's
  numbers straight through.

The Go stub in `tests/contracts/llm_worker_test.go` reads the position out of
those two `棋子坐标：` lines (`stonesLine` / `stoneCell`) and picks the side
from `我方（黑棋|白棋）`; it ignores the line descriptions.

**Why 0-based and not the board labels:** a 15×15 ASCII grid with `A`-`O`
columns is unreadable for diagonals, so the model plays a legal-but-blind
cell. Coordinates spelled out as `(row, col)` are what it can actually read.

## A model that keeps answering the same wrong cell

Symptom in the log: the same turn is claimed over and over, each attempt
failing with the same coordinate, each retry doubling the backoff for ~40 s.

Cause: the **correction message did not repeat the actionable list**. A small
model loses the position somewhere in a long prompt and re-answers the same
cell.

Design that works:

- every correction repeats the reason (`(3, 3) 该位置无效或已有棋子`) and
  the answer format;
- when the attempts are spent, **play a legal cell and log it**
  (`[llm] 模型 N 次都没给出空点，改用 (7, 7)`). Never raise `EngineError` on
  a garbage answer: losing the turn makes the server hand the same turn out
  again, which is exactly the loop. `EngineError` is for "no move exists"
  (full board) only;
- the fallback cell is `board.fallback_cell` — an empty cell next to a stone
  if there is one, otherwise the empty cell closest to the centre.

## OpenAI-compatible reasoning models

`deepseek-flash`, `deepseek-reasoner` and friends put their text in
`reasoning_content` and leave `content` empty; a small `max_tokens` budget
is spent on thinking, so the answer comes back empty with `finish_reason: length`.

Fixes that work:

- `OPENAI_DISABLE_THINKING=1` → send `thinking: {"type": "disabled"}` in
  the request body. A service that answers 400 on the unknown field is retried
  once without it, so the same code works against plain OpenAI.
- `OPENAI_MAX_TOKENS` default 2000 (thinking needs budget too).
- Fallback: read `reasoning_content` when `content` is empty, but only trust
  a JSON object there (`parse_move_strict`) — prose in the reasoning mentions
  coordinates in passing.
- Report `finish_reason: length` as "the token budget ran out during
  thinking", not as a generic empty answer.

## Debugging a worker that loops

The worker releases the lease on a failed turn and immediately re-claims it, so
every repeated failure becomes a hot loop. Two things are needed: a grown
backoff (2 s doubling to 60 s) **and** a reason to stop failing — either the
failure is transient (server gone: the backoff is enough) or the engine must
recover on its own (see the model section above). Make the log distinguish a
rejected move from an unreachable service.

## Reading a screenshot of the board

No PIL on this workstation. Use a throwaway Go program with `image/png`
(stdlib): scan a row for dark pixels to get the grid lines, then classify each
intersection by sampling a ring at radius ≈14 (a stone covers it, empty wood
does not) — sampling the center misreads the red last-move marker.

## Repo hygiene

The repo now has intentional documentation again (2026-11-17): bilingual
READMEs at the root and eight Chinese deep-dive files under `doc/`. Do not
strip them, and do not assume `README.md`/`doc/` are absent. `api/openapi.yaml`
remains the live API contract asserted by `tests/contracts/openapi_test.go`,
not just documentation. When code and docs disagree, fix both in the same
change.

GitHub HTTPS push on this workstation uses the configured proxy
`http://127.0.0.1:10808`. Commit through the `commit` eval namespace; use
plain `git push origin master` only after the commit exists.

## Tests

- `GOPROXY=off go test ./... -count=1`
- `python -m unittest discover -s classical_worker/tests -t .`
- `python -m unittest discover -s llm_worker/tests -t .`
- `.venv/Scripts/python.exe -m unittest discover -s az_worker/tests -t .`
