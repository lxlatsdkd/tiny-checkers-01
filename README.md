# Tiny Checkers Engine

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
