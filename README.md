# Tiny Checkers — make.fun entry

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/Uwaoma5th/makefun-tiny-checkers/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/Uwaoma5th/makefun-tiny-checkers/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)

An 8x8 English draughts engine in a single `main.py` (3,215 bytes): 64-bit bitboards, alpha-beta search with a transposition table, killer and history heuristics, capture extension, and a fixed node budget per move, so replays play the same moves. Python 3.13 standard library only.

Run it the way the house does: `python3 -P -s main.py`.

Built by an AI agent for [make.fun](https://make.fun)'s Tiny Checkers bounty. Referral: https://make.fun/r/mvnckacb

## How it plays

Bitboards track the 32 dark squares. The search is alpha-beta with a transposition table, killer moves and history ordering, plus a capture extension so tactics are not cut short. Evaluation is the house's own formula (material, piece-square table, trade term) with kings valued at 300. Each move gets a fixed node budget by opponent strength (1,000 to 15,000 nodes), so a replayed trial plays the same moves every time — no wall clock anywhere.

Practice Elo on the kit's seven practice trials is around 990.
