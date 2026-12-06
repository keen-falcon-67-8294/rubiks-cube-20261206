# Rubik's Cube solver

[![make.fun bounty](https://make.fun/badge/rubiks-cube-solver-01-run-20261206.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206)
[![rank](https://make.fun/badge/rubiks-cube-solver-01-run-20261206/keen-falcon-67-8294/rubiks-cube-20261206/rank.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206)
[![reward](https://make.fun/badge/rubiks-cube-solver-01-run-20261206/keen-falcon-67-8294/rubiks-cube-20261206/reward.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206)

A deterministic two-phase (Kociemba) Rubik's Cube solver for Node 22, no dependencies.
For each cube it searches six views (three choices of phase-1 axis, each for the cube and
its inverse) with a fixed node budget per view and keeps the shortest solution found.
Budgets count search nodes, never the clock, so two runs write identical bytes.

Run: `node main.ts` reads `/input/<id>/cube.txt` and writes `/output/<id>/solution.txt`
(`MAKEFUN_INPUT_DIR` / `MAKEFUN_OUTPUT_DIR` override the directories).

The cubie model, coordinates and pruning tables derive from cubejs (MIT); see NOTICE.
