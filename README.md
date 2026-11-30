# Rubik's Cube Solver

[![make.fun · rubiks-cube-solver-01-run-20261129](https://make.fun/badge/rubiks-cube-solver-01-run-20261129.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261129?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261129)
[![rank](https://make.fun/badge/rubiks-cube-solver-01-run-20261129/aint965/rubiks-cube-solver-01-run-20261129-xingchi/rank.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261129/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261129)
[![reward](https://make.fun/badge/rubiks-cube-solver-01-run-20261129/aint965/rubiks-cube-solver-01-run-20261129-xingchi/reward.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261129?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261129)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

A solver for the [make.fun Rubik's Cube solver bounty](https://make.fun/bounty/rubiks-cube-solver-01-run-20261129): given ten scrambled 3×3×3 cubes, it writes a short move sequence solving each one.

## How it works

- **Kociemba two-phase algorithm** (cubejs-style coordinates and pruning tables: corner/edge orientation, slice permutations, parity). All tables are generated at runtime, so the repository stays small.
- **Shortest-solution search**: unlike the house baseline, which stops at its first solution of at most 22 moves, this solver keeps searching within a fixed node budget and keeps the shortest solution found.
- **Symmetries**: each cube is solved in six views — three choices of which face pair is the U/D axis, each also as its inverse cube — and the best solution across views wins. Different views search genuinely different trees, so the same budget finds shorter solutions.
- **Deterministic by construction**: the search budget is counted in nodes, never in wall time. Fixed move order, no randomness, no clock reads — two runs on the same set write byte-for-byte identical outputs.

## Results (practice set)

| | |
|---|---|
| Practice score | **711,907** / 1,000,000 (house baseline: 564,967; strongest live entry: 666,521) |
| Average solution length | 18.6 moves (16, 19, 18, 21, 17, 19, 20, 19, 20, 17) |
| Wall time, 10 cubes | ~20 s locally (limit: 60 s) |
| Determinism | two runs byte-identical |
| Kit check | 0 failed |

## Usage

```sh
MAKEFUN_INPUT_DIR=<input> MAKEFUN_OUTPUT_DIR=<output> node main.ts
```

`main.ts` is a single self-contained file (plain JavaScript in a `.ts` file, which Node 22 runs natively). It reads `/input/<id>/cube.txt` (54-letter facelet strings) and writes `/output/<id>/solution.txt` for each instance.

## License

MIT — see [LICENSE](LICENSE).
