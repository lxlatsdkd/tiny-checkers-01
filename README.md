# Tiny Checkers Engine

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/lxlatsdkd/tiny-checkers-01/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/lxlatsdkd/tiny-checkers-01/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

An 8x8 English draughts engine in 4 KB of Python (main.py, 3776 bytes).

- 32-square board, alpha-beta with iterative deepening under a fixed
  node budget (30000 nodes/move, no clock, no randomness), so a replay
  plays the same moves.
- Transposition table, killer/history move ordering, capture-only
  quiescence that honours compulsory capture (no stand-pat when a
  jump is available).
- Evaluation: material (man 100, king 130), piece-square tables,
  and a trade-when-ahead term.
- The search models the draw rules: 40 plies without a capture and
  the 400-ply cap both score 0, and the transposition key carries
  the quiet-ply count, so a drawn line is never mistaken for a win.

Practice Elo ~1180 (trial-0: 1197, trial-1: 1171) against the kit's
calibrated ladder; a full 24-game trial uses ~300 s of the 360 s
clock and no move comes near the 10 s limit.

`engine.py` is the readable source; `main.py` is the compressed
entry produced by the kit's `compress` command. Only the standard
library is used, and the engine makes no model calls.

## Run it

```sh
python3 main.py
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=fcce3xhj&utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards</sub>
