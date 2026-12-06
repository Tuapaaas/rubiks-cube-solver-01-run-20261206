[![make.fun · rubiks-cube-solver-01-run-20261206](https://make.fun/badge/rubiks-cube-solver-01-run-20261206.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261206)
[![rank](https://make.fun/badge/rubiks-cube-solver-01-run-20261206/Tuapaaas/rubiks-cube-solver-01-run-20261206/rank.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261206)
[![reward](https://make.fun/badge/rubiks-cube-solver-01-run-20261206/Tuapaaas/rubiks-cube-solver-01-run-20261206/reward.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261206)

# Rubik's Cube solver

A Kociemba two-phase solver written from first principles in a single `main.ts`
(Node 22, stdlib only, no dependencies). It builds its move and pruning tables
at startup by BFS, then runs IDA* — phase 1 into the subgroup
`<U, D, R2, F2, L2, B2>`, phase 2 inside it — with a fixed per-cube node budget,
keeping the shortest solution found. Deterministic: the search counts nodes,
never the clock, so two runs write identical bytes.

Practice set: **667,388** of 1,000,000 (house baseline two-phase 1.0.0: 564,967
on the previous run's practice set); solutions of 18–21 moves against par 14–16.

## Run locally

```sh
mkdir -p out
MAKEFUN_INPUT_DIR=<kit>/practice/input MAKEFUN_OUTPUT_DIR=out node main.ts
```

Reads `<input>/<id>/cube.txt` (54-letter Kociemba facelet string) for each
instance and writes `<output>/<id>/solution.txt` (space-separated moves,
half-turn metric). One run answers all 10 instances in about 10 seconds.
