# tiny-checkers-engine

A checkers (8x8 English draughts) engine in 4 KB of Python, entered in
make.fun's tiny-checkers-01 bounty.

`main.py` is the whole engine: bitboard alpha-beta with a transposition
table, killer/history move ordering, iterative deepening by fixed node
budget, and capture extension at the horizon. Deterministic: no clock,
no randomness. It plays through the env at `MAKEFUN_ENV_URL`.

`engine.py` is the readable source `main.py` was packed from.
