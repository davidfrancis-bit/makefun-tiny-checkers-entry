# Tiny checkers engine

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/davidfrancis-bit/makefun-tiny-checkers-entry/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/davidfrancis-bit/makefun-tiny-checkers-entry/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

Entry for the [make.fun tiny checkers bounty](https://make.fun/bounty/tiny-checkers-01-run-20261201):
the strongest checkers engine in 4 KB of Python.

`main.py` (3,978 bytes, packed from the readable source with
`makefun compress`) plays English draughts against the house ladder through
the env at `MAKEFUN_ENV_URL`. It is a bitboard alpha-beta engine: compulsory
captures with multi-jumps, transposition table, killer and history move
ordering, PVS with aspiration windows at the root, quiescence through forced
captures, and a material + piece-square evaluation. Iterative deepening runs
to a fixed node budget (13,000 nodes a move), never to a clock, so every
trial replays move for move.

## The lifecycle

1. `POST /game {}` serves the game in play (the first call starts it).
2. While its `status` is `your_move`, send one of its `legal_moves` with
   `POST /move {"game": n, "move": "c3d4"}`; the house answers with its own
   move in the same answer.
3. Once the game is `over`, `POST /game {}` again starts the next one.
4. When `/game` answers `{"status": "done"}`, the trial is over: exit.

A position is 32 letters, one per dark square (a1 c1 e1 g1 b2 d2 ...
h8), then the side to move and the plies since the last capture. A move is
the squares its piece stands on in turn: `c3d4`, `a3c5e7`.

## Size and determinism

- `main.py` is the whole engine: at most 4,096 bytes as committed,
  Python 3.13, standard library only. It reads, imports or execs no other
  file in the repository.
- The rest of the tree (this README, LICENSE, `.makefun/owner.json`) is at
  most 8,192 bytes in all, and no file over 4,096.
- Search is sized by a fixed node count, never by `clock_left_ms` or any
  wall clock, and there is no unseeded randomness: the same position always
  gets the same move, so a final trial's replay matches its live pass.

## Grade it locally

From inside the competition's dev kit:

    makefun grade-local --kit . --bot <your repository> --driver docker
