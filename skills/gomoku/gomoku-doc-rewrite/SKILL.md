---
name: gomoku-doc-rewrite
description: Rewrite or audit the Gomoku doc/ files and READMEs as reader-facing reference material while keeping every factual claim source-verified.
---

# Rewriting doc/ files in E:/Gomoku as reference material

## When this applies
- "重写/更新 doc 文档或 readme" / "avoid the engineering tone" / "严禁调试性语言".
- Any doc/ or README file whose claims must be re-verified against the code.

## The rule that matters
A rewrite is not a copy-edit. Every number, default, flag name, env var, and behavioural
claim must be re-checked against the source **before** the prose is written. Rewriting from
memory silently preserves stale claims and dresses them up.

## Procedure

1. **Read the current doc and the source side by side.** Scope the doc's subject
   (`doc/03` → `classical_worker/`, `doc/05` → `az_worker/`, `doc/07` + README → everything,
   especially `packaging/`).
2. **Fan out read-only scouts**, one per 1–2 docs, each instructed to report:
   - contradictions (doc says X, code does Y) with `file:line` anchors;
   - imprecise statements;
   - important code behaviour the doc omits;
   - author-facing/debugging narrative with line anchors.
   Give each task a full path list and require citations. A scout report without anchors is
   not usable evidence. Keep the audit and the editing in the parent; do not let scouts edit.
3. **Verify the load-bearing numbers yourself.** Scouts read code; benchmarks are run.
   For `classical_worker`: `python -m classical_worker.benchmark --games 20 --budget 0.2`
   (time-budgeted, so the score moves with machine load — run it twice, and say so in the
   doc).
4. **Write the prose, then re-read the source for anything the scouts flagged** — a
   correction may change a whole paragraph, not just one clause.
5. **Validate**: balanced ``` fences, every relative link resolves, JSON samples parse
   (prompt templates with placeholders excepted), line endings preserved per file.

## Line endings
Do not blanket-normalise. Check `git ls-files --eol <paths>`: `doc/01`–`06` are LF;
`README.md`, `README.en.md`, `doc/README.md`, `doc/07-*` and `packaging/*.md` are CRLF in
the index (`core.autocrlf=true`). A full-file rewrite of a CRLF file produces a huge diff;
write with `newline=None` or restore CRLF afterwards.

## De-engineering the tone (what "not engineering voice" means here)
- Replace pseudo-code blocks with prose describing the algorithm. Keep formulas that
  carry meaning (PUCT, the loss, window encoding) — those are reference material.
- Drop the class/struct field dumps; describe what a node holds in a sentence.
- Delete author-facing asides: "don't read the old checkpoint", "after the fix, use…",
  "this used to be…", "曾录到 14–19 胜", "旧预设". Those belong in the commit log.
- Rewrite design justification as behaviour: "重试一次是必要的，因为…" →
  "冲突后刷新一次再提交；第二次仍冲突则报错".
- Lead with what the thing *is* and how it decides, then the mechanism, then the knobs.
- Keep tables for reference data (env vars, flags, defaults) — those are what an operator
  looks up. Prose for everything else.
- Keep the mermaid module graphs; add rows for modules the table missed.

## Facts that were wrong and had to be corrected (2026-11-17 audit)
- `CLASSICAL_VCT_BUDGET`, `--value-target`, `--min-baseline-winrate` do not exist in the code.
- `az_worker` expansion mixes priors: `0.9 * normalize(policy) + 0.1 * normalize(tactical weight)`.
- `az_worker` probe defaults are `--eval-every 50 --eval-games 8`, not 20/4.
- `classical_worker`'s `Threat.five` means "playing here completes five", not "the board
  already has five".
- Only the transposition table survives across moves in `classical_worker`; killers and
  history are cleared every `best_move`.
- `doc/README.md`'s engine table and index rows must match the rewritten files
  (e.g. classical has VCF, not VCF/VCT).

## Facts corrected in the full 2026-11-20 sync
- `Game.Undo` increments `version` (`game.go`), it does not preserve it. Undo on a finished
  game is allowed; pause/resume PATCH does not check game status.
- The auth registry keeps plaintext engine tokens; only the reverse lookup and owner-token
  storage are hashed. Startup logs engine tokens only when generated.
- `Create` idempotent replay returns the stored `owner_token` again.
- `MYGO_RUNTIME_CONFIG`, when set, is the only token path tried. First lease is fixed 60s;
  no TTL is accepted from callers. `wait_seconds` is bounded 0–120 server-side.
- Worker treats every 409 as discard-without-release; DELETE on an expired lease returns 204.
- Classical search is time-bounded, so identical input can move differently under load;
  `--vcf`/`--budget` exist; `search.py` clamps depth≥2, width≥4, budget≥0.05.
- LLM retries cover parse/occupancy only; API/empty/`finish_reason=length` abort the turn.
  Worst case is 4 HTTP requests per move (thinking-400 fallback).
- AZ tactical weights are additive on a floor of 1 (4:2:1), not 3×/1×. VCT gate is
  "own move can make an open four or open three". `--workers auto` has three formulas.
  Round-start checkpoints contain only `step`/`games`; `--resume` needs `--buffer-file`.
- Release bundle: `runtime/GomokuWorkers.exe`, `models/az/run_last.pt`, `使用说明.md`;
  `configs/engines.json` is generated inline by `pack.ps1`, not copied from
  `engines.example.json` (whose tokens are non-empty placeholders).
- README's per-game override example must include `"mode"` + `"players"` wrapper.

## Commit
Use the `commit` eval namespace (`commit.draft()` → `take(path)` → `commit(subject, body)`).
If a doc/ file already had uncommitted changes from earlier work, `take()` the whole
path explicitly — otherwise the tool leaves those hunks out and marks them for review.
Commit style in this repo: `scope: short description` with `-` bullet body lines.

## Also update the skills
If the rewrite changes a measured number or a deleted feature, update
`gomoku-classical-engine` and `gomoku-mygo-workflow` in `~/.omp/agent/managed-skills/`
with `manage_skill` — they carry the same facts and go stale the same way.
