---
name: gomoku-az-engine
description: "Training, running and auditing the Gomoku/MyGo AlphaZero engine (az_worker): run commands; the 128x10 / 400-800-1600-sim preset; the checkpoint audit recipe (replay labels, on-distribution CE/MSE, threat-plane probes, plus the two target-noise probes that localise a weak policy); measured baselines (60k-step 64x6 net: CE 4.57 vs target entropy 2.54, net top-1 10.5%, 0:20 vs classical d2/0.05 at any time budget, 20:0 vs random); engine budget rules (solver share 0.4, candidate radius default 0 = all 225 cells); VCF/VCT solver role and its blind spot for defence."
---

# The AlphaZero engine of MyGo (`az_worker/`)

Policy + value ResNet with PUCT search, trained by pure self-play. The 2026-11-17
rewrite aligns the method with DeepMind 2018 AlphaZero; teacher warm-start,
distillation, promotion gates and `evolve.py` are gone.

## Setup

```sh
python -m venv .venv
.venv/Scripts/python -m pip install torch --index-url https://download.pytorch.org/whl/cu128
.venv/Scripts/python -m pip install numpy tensorboard tqdm
```

cu128 wheels work on the RTX 4060 Laptop (torch 2.11.0+cu128). Use
`.venv/Scripts/python.exe` for every command. `tensorboard` (2.21) and `tqdm`
(4.70) are hard requirements of `train.py`.

## Architecture (15 modules)

| file | role |
| --- | --- |
| `board.py` | 15×15 grid, `play`/`wins_with`, `empty_cells()`, `candidates(radius)` |
| `threats.py` | bitboards: `five_mask`, `open_four_mask`, `open_three_mask`, `near_mask`, `bits` |
| `features.py` | 9-plane `encode`, full-board `legal_mask`, 8 symmetries (`CELL_PERMUTATIONS`) |
| `network.py` | `GomokuNet`, `evaluate`, `train_batch`, `save`/`load_model`/`read_meta`/`read_extra` |
| `mcts.py` | `Node`, `MCTS` (official PUCT, pluggable `evaluator`, optional `radius`), `SearchResult` |
| `selfplay.py` | `SelfPlay` (optional solver + evaluator + radius), `save_checkpoint`, worker helpers |
| `inference.py` | `RemoteEvaluator` + `serve` — shared batched GPU inference |
| `dataset.py` | `TensorDataset` (GPU-resident replay buffer) |
| `train.py` | loop, schedules, CLI, pool, TB/CSV/tqdm, probes, `plan_workers`/`plan_games` |
| `vcf.py` | `Solver`, `winning_move`, `PlaySolver` (play **and** self-play) |
| `engine.py` | worker adapter: forced move → VCF → VCT → MCTS, budget clamped |
| `arena.py` | match runner (classical or another AZ checkpoint) |
| `config.py` / `__main__.py` | env settings, worker entry |

## Method mapping (official → repo)

| item | official | repo |
| --- | --- | --- |
| optimizer | SGD + momentum 0.9 | same, momentum saved in checkpoints |
| lr | 0.01 / 0.2 | **0.0125**, ×0.1 at 1/7, 3/7, 5/7 of total steps |
| L2 | `c‖θ‖²`, c=1e-4 | `weight_decay=1e-4` with mean loss |
| batch / tower | 4096 / 20–40×256 | **256 / 10×128** (3,081,258 params; old 6×64 = 565,418) |
| PUCT | `c(s)=log((1+N+c_base)/c_base)+c_init` | 19652 / 1.25 |
| actions | all legal | all 225 empty cells by default (`--candidate-radius`, 0 = all) |
| sims / noise / temp | 800 / α=0.03–0.3, ε=0.25 / τ=1 early | **400–800–1600 / α=0.05, ε=0.25 / first 12 plies** |
| value target | game outcome | ±1/0 |
| buffer | uniform, latest net | 100k, uniform, D4 augmentation **off** |
| self-play moves | pure MCTS | MCTS **+ VCF/VCT solver** (default on) |

## 9 input planes (all side-relative)

`0 self, 1 other, 2 last move, 3 self-five, 4 other-five, 5 self-open-four,
6 other-open-four, 7 self-open-three, 8 other-open-three`.
Bitboards: `STRIDE = 20`, `DIRECTIONS=(1,20,21,19)`, padding makes each direction
a fixed shift. `encode` ≈ 93 µs; `_expand` marks winners with `five_mask`.

## Engine behaviour (`engine.py`)

1. empty board → `(7,7)`; full board → `EngineError`;
2. own immediate five, else block the opponent's immediate five;
3. VCF (`AZ_VCF_BUDGET` 0.25 s), then VCT (`AZ_VCT_BUDGET` 0.25 s) — each capped at
   `SOLVER_SHARE = 0.4` of the **remaining** per-move budget, so a small
   `--time-budget` no longer starves the search or overshoots the budget;
4. MCTS with `simulations` capped by the remaining wall clock
   (`max(MIN_SEARCH_TIME = 0.05, remaining)`); the deadline is checked every sim;
5. temperature 0 → `best_move()`.
6. `--candidate-radius` / `AZ_CANDIDATE_RADIUS` (default **0** = all 225 cells)
   narrows the children to `Board.candidates(radius)` — an experiment switch, not
   the default: it caps where the engine may play.

## Run order

```sh
# train (25k steps, 100 iterations, 128x10, 400/800/1600 sims, solver + TB + CSV)
.venv/Scripts/python.exe -m az_worker.train --device cuda \
  --model models/az/current.pt --buffer-file models/az/replay.pt --seed 1

# stable while the desktop holds VRAM
.venv/Scripts/python.exe -m az_worker.train --device cuda --workers 8 \
  --model models/az/current.pt --buffer-file models/az/replay.pt --seed 1

# resume (weights + momentum + buffer + step/iteration/games)
.venv/Scripts/python.exe -m az_worker.train --device cuda \
  --model models/az/current.pt --init models/az/current.pt \
  --buffer-file models/az/replay.pt --resume

# curves
.venv/Scripts/tensorboard.exe --logdir models/az/tensorboard --port 6006

# arena — compare at >= 2 s/hand; 0.3 s gives the search ~0.1 s only
.venv/Scripts/python.exe -m az_worker.arena --model models/az/current.pt \
  --games 20 --device cuda --time-budget 2.0 \
  --classical-depth 2 --classical-time 0.05 --opening-moves 2 --seed 42

# worker
.venv/Scripts/python.exe -m az_worker
```

## Auditing a trained checkpoint (do this before blaming the arena)

Read artifacts, don't re-run games.

1. `models/az/<model>.log` — per-iteration CSV (losses, buffer, steps, probe).
2. Replay labels (`models/az/replay.pt`: `planes` (**fp16**, cast with `.float()`),
   `policy`, `legal`, `value`): value mean ≈0, ≈50/50 ±1; policy rows sum to 1.
3. On-distribution fit: sample ~4k rows, reshape planes to `(N,9,15,15)`, run the
   net, report policy CE vs `ln(225)=5.42`/the target entropy, value MSE vs 1.0,
   `pred.std()`, and **net top-1 and argmax-agreement with the target**.
4. Threat probes via the planes: rows with `PLANE_OTHER_FIVE > 0` (must block) →
   mass on block cells and argmax-in-block share; `PLANE_SELF_FIVE > 0` → argmax
   on a winning cell.
5. **Target-noise probe (the one that localises a weak policy).** Duplicate the
   search: same position, two `MCTS` seeds, `add_noise=True` → CE between the two
   visit distributions. If that CE exceeds `ln(225)`, the *target* is noise at
   this sims/branching ratio and no amount of training on it helps. Cross-check on
   the buffer itself: group byte-identical plane rows and compute the CE between
   their policy targets (958 groups / 9,936 rows existed).
6. Capacity vs optimizer probe: overfit 2,048 buffer rows for 600 steps at
   lr 2e-3 (drops CE 4.55 → 2.84 ⇒ capacity is enough to memorize), then retrain
   on the whole buffer from the checkpoint at 5e-4/2e-3 (held-out CE got **worse**,
   4.535 → 4.72/4.92 ⇒ the checkpoint sits in a local optimum for its lr).
7. **Do not diagnose on synthetic sparse boards.** A trained net outputs ≈+0.99
   for hand-built 3-stone positions (no last-move plane, off-distribution) while
   its real-position value head has sd 0.89.

## Measured baselines

2026-11-17 60k-step 64×6 run (100→140 iterations, 3,840 games, buffer full):
value targets 50.9 % +1 / 49.1 % −1; policy target entropy 2.54, top-1 0.405;
net fit CE **4.568** (train 4.536 ≈ held-out 4.535 ⇒ pure underfit), value MSE
0.427, pred sd 0.890, sign agreement 88 %; **net top-1 0.105, argmax matches the
target only 21.8 %**; block-cell mass 0.0136 vs 0.0070 uniform; win-cell argmax
16 % (42 % at 25k steps); 25k→60k steps bought nothing.

Target stability (same position, two seeds, noise on): CE 11.4 / 8.0 / 6.6 / 6.6
at 128 / 400 / 1600 / 4000 sims — 225 actions at 400 sims is 1.8 visits/action,
so the top child is the argmax of ~225 single-sample values. Duplicate buffer rows
disagree at CE 6.77 (> uniform). Radius-2 pruning at 400 sims gives 129 candidates
and CE 3.75, at the price of restricting where the engine may play.

Play strength of that checkpoint: **20:0 vs a random opponent** (so encoding,
colours, negamax and the forced layer are fine), **0:20 vs classical d2/0.05**,
and still 0:6 at 3 s/hand — a sims-budget artefact is ruled out. Losing line: the
opponent builds an open three, the net puts **0.000** policy mass on the two cells
that stop the open four, the value head says **+1.000**, and MCTS picks the far
corner even at 1600 sims (root value +0.15). The forced layer only handles fives;
VCF/VCT only find *own* wins, so open-three defence rests entirely on the net.
A hand-written `open_four_mask(opp)` guard did not help (0:20).

## Monitoring

| channel | location | content |
| --- | --- | --- |
| tqdm | terminal | iteration bar + step bar (`loss`/`lr`); `--progress off` |
| CSV | `<model>.log` | `time,iteration,step,learning_rate,simulations,games,total_games,wins,losses,draws,plies,buffer,policy_loss,value_loss,steps_per_second,seconds,eval_winrate` |
| TensorBoard | `<model dir>/tensorboard/` | `train/*` every 5 steps; `selfplay/*`, `replay/buffer`, `time/*`, `eval/*` per iteration |
| checkpoint | `<model>.pt` | weights + `meta{step,iteration,games,lr,simulations,total_steps}` + optimizer state |

`policy_loss` only means something against the *current* buffer (it rises as
targets sharpen): 4.5+ with 100k rows of a 64×6 net = it learned ~0.9 nats over
uniform. Judge strength on `eval/winrate` (128 sims + VCF/VCT 0.1 s vs d2/0.05)
and on the arena at ≥2 s/hand.

## Measured cost on the RTX 4060 Laptop (16C/32T, 8 GB, desktop ≈4 GB)

| item | value |
| --- | --- |
| gradient step, bs 256 bf16 | 19 ms at 6×64; ≈217 ms at 128×10 |
| 8 CUDA workers, 10 games, 128×10 | 24–59 s per iteration (400→1600 sims), 2.6–6.3 steps/s |
| 13 CUDA workers, 13 games | 3 iterations (128/256/400) in 107 s at 6×64 |
| VRAM | 13 workers ≈ 6.9 GB at 6×64; 16 workers → pool killed |

`plan_workers(auto) = min(physical_cores, (free_vram − 768 MB) // 256 MB)`;
`plan_games(auto) = max(10, workers)`.

## Tests

```sh
.venv/Scripts/python.exe -m unittest discover -s az_worker/tests -t .   # 69 tests
go test ./tests/contracts -run TestAZWorkerFinishesAGame -v            # needs .venv + torch
```

Covers PUCT, full-board expansion, 9-plane geometry + symmetries, Dirichlet,
schedules (reads `SIMULATIONS_SCHEDULE`), planner, pool, shared inference,
checkpoint extras, CSV writer, solver seating, one-hot self-play targets,
candidate-radius expansion, solver-budget clamping, `AZ_CANDIDATE_RADIUS` parsing.

## Gotchas

- Incompatible checkpoint → `权重不可用: ...`, exit 2. No checkpoint → random net.
- A 64×6 checkpoint cannot be continued as 128×10; start a new model file.
- `--leak`: buffer planes are fp16 — `.float()` before a manual forward.
- `--resume` after all steps are done does nothing; raise `--total-steps` (it also
  rescales the LR decay points) and `--iterations` to continue.
- Arena determinism: keep `--opening-moves 2`; 8 games cannot resolve anything.
- Low sims + 225 actions is the structural trap: check target stability (probe 5)
  before spending hours of training on a target that is noise.
- Docs to sync: `doc/05-az-engine.md` (§2, §3, §5, §6.3, §6.4, §8.1, §8.5, §8.7,
  §11, §12), `doc/07` (§3.2, env table, §5.5), `doc/README.md`, `README(.en).md`,
  `az_worker/.env.example`.
