# Tiny checkers

A deterministic English draughts engine in Python 3.13, using only the
standard library. It plays through `MAKEFUN_ENV_URL` with a fixed budget
of 48,000 search nodes per move, iterative PVS alpha-beta, compulsory-capture
quiescence, a transposition table, capture/killer/history ordering and
conservative late move reductions. Evaluation combines men (100), kings
(175), advancement, centre squares and mobility. No randomness or clock
based search decisions.

Build from this repository: `node ../kit/cli/makefun.mjs compress engine_src.py --out main.py`.
Run: `python main.py` with `MAKEFUN_ENV_URL` set by the competition environment.

Licensed under MIT; see LICENSE.

Men step and jump forward; kings step and jump in either direction. Captures
are compulsory, jump chains continue until blocked, and crowning ends a turn.
The capture clock draws after 40 plies; the game also has a 400-ply cap.

[![make.fun](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/c/tiny-checkers-01-run-20261201)
[![Rank](https://make.fun/badge/tiny-checkers-01-run-20261201/Naobooo/tiny-checkers-01/rank.svg)](https://make.fun/c/tiny-checkers-01-run-20261201) [![Reward](https://make.fun/badge/tiny-checkers-01-run-20261201/Naobooo/tiny-checkers-01/reward.svg)](https://make.fun/c/tiny-checkers-01-run-20261201)
