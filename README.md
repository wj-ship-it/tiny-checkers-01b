# tiny-checkers-01

A checkers engine in at most 4,096 bytes of Python, built for the
make.fun tiny-checkers-01 bounty.

## Engine

`main.py` is the whole engine: a bitboard negamax search with PVS,
iterative deepening under a fixed node budget, a Zobrist transposition
table, killer and history move ordering, and capture-only quiescence.
It plays English draughts through the make.fun env (`MAKEFUN_ENV_URL`).

`engine_src.py` is the readable source `main.py` was packed from
with `makefun compress`.

## Play

Set `MAKEFUN_ENV_URL` to a running env and run:

```sh
python3 main.py
```

## License

MIT. See `LICENSE`.
