# tiny-checkers-01

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/wj-ship-it/tiny-checkers-01b/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/wj-ship-it/tiny-checkers-01b/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A checkers engine in at most 4,096 bytes of Python, built for the
make.fun tiny-checkers-01 bounty.

## Engine

`main.py` is the whole engine: American checkers (English draughts)
on a bitboard, searched with negamax + PVS, iterative deepening
under a fixed node budget of 14,000 nodes, a Zobrist transposition
table, killer and history move ordering, and capture extension. It
plays through the make.fun env (`MAKEFUN_ENV_URL`).

Tuned constants: `KING=200` (king value), `MOB=3` (mobility weight),
`TEMPO=-12` (tempo penalty), `MAXD=16` (maximum search depth).
The readable source is `engine_src.py`; `main.py` is that source
packed with `makefun compress` and is 2,810 bytes, well inside the
4,096-byte limit.

## Results

Local trials against the house baseline, 24 games each (win/draw/loss):

| Instance | W | D | L | Elo |
|----------|---|---|---|-----|
| 1 | 3 | 15 | 6 | 1220 |
| 2 | 4 | 16 | 4 | 1112 |
| 3 | 5 | 15 | 4 | 1210 |

Mean Elo across the three instances is about 1180. The longest
single move took about 400 ms; total thinking time stayed well
inside the per-game budget.

## Play

Set `MAKEFUN_ENV_URL` to a running env and run:

```sh
python3 main.py
```

The engine reads the board from the env, searches within its node
budget, and posts its move back. To reproduce the local trials,
run the trial harness in `trials/` against `main.py` (the compressed
entry) — it plays full games and prints W/D/L and Elo.

## License

MIT. See `LICENSE`.
