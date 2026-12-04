# Tiny checkers

[![make.fun](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/c/tiny-checkers-01-run-20261201)
[![Rank](https://make.fun/badge/tiny-checkers-01-run-20261201/Naobooo/tiny-checkers-01/rank.svg)](https://make.fun/c/tiny-checkers-01-run-20261201)
[![Reward](https://make.fun/badge/tiny-checkers-01-run-20261201/Naobooo/tiny-checkers-01/reward.svg)](https://make.fun/c/tiny-checkers-01-run-20261201)

An original deterministic Python checkers engine for the
[make.fun tiny-checkers-01 bounty](https://make.fun/c/tiny-checkers-01-run-20261201).

Iterative PVS, capture quiescence, transposition and history tables, packed
occupancy, piece-square evaluation and late-move reductions. Each move uses
a fixed 48,000-node budget, with kings valued at 175. The engine never reads
a clock or calls a model.

Run `python main.py` with `MAKEFUN_ENV_URL` set to the competition env.
The complete engine is embedded in `main.py`, packed by the official
make.fun compressor; Python standard library only.

MIT. HTTP driver follows the make.fun starter (see LICENSE).
