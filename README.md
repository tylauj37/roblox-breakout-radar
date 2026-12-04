[![make.fun](https://make.fun/badge/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4.svg)](https://make.fun/bounty/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4) [![rank](https://make.fun/badge/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4/tylauj37/roblox-breakout-radar/rank.svg)](https://make.fun/bounty/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4) [![reward](https://make.fun/badge/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4/tylauj37/roblox-breakout-radar/reward.svg)](https://make.fun/bounty/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4)

# roblox-breakout-radar — Undervisited Radar: Rank the Next Roblox Breakout

Entry for the make.fun bounty "Undervisited Radar: Rank the Next Roblox Breakout".

Reads one JSON snapshot of Roblox game records and ranks the under-25,000-visit titles most likely to pass 100,000 visits within 30 days.

`main.py` is the entrypoint (Python 3.13, standard library only). It reads one snapshot from a `.in` file in `MAKEFUN_INPUT_DIR` and writes a ranked list of at most 10 eligible game ids to the matching `.out` file in `MAKEFUN_OUTPUT_DIR`.

Method: 13 per-game features (spike-robust daily rate, log-linear growth slope, favorites share, session length, age, visits, fit quality, recent acceleration, 30-day geometric projection), a 50-tree gradient-boosted model (depth 3, lr 0.3) fitted on the 12 public practice snapshots, expected-score pick-count selection, and a platform-drift gate that returns an empty list on no-breakout weeks.

Dev examples: 13/13 pass (total rank-weighted score 12.12/13). Leave-one-snapshot-out estimate: mean 0.661, 11/12 pass the 0.4 bar. Slowest case: 0.075s (cap 2s). Two runs write identical bytes.
