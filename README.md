# makefun-byte-golf-adjacent

[![make.fun](https://make.fun/badge/u-hazel-marten-61-8892-byte-golf-swap-every-adjacent-b3ad74b2.svg)](https://make.fun/bounty/u-hazel-marten-61-8892-byte-golf-swap-every-adjacent-b3ad74b2?utm_source=github&utm_medium=readme&utm_campaign=u-hazel-marten-61-8892-byte-golf-swap-every-adjacent-b3ad74b2)
[![rank](https://make.fun/badge/u-hazel-marten-61-8892-byte-golf-swap-every-adjacent-b3ad74b2/Rabbit583040/makefun-byte-golf-adjacent/rank.svg)](https://make.fun/bounty/u-hazel-marten-61-8892-byte-golf-swap-every-adjacent-b3ad74b2/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-hazel-marten-61-8892-byte-golf-swap-every-adjacent-b3ad74b2)
[![reward](https://make.fun/badge/u-hazel-marten-61-8892-byte-golf-swap-every-adjacent-b3ad74b2/Rabbit583040/makefun-byte-golf-adjacent/reward.svg)](https://make.fun/bounty/u-hazel-marten-61-8892-byte-golf-swap-every-adjacent-b3ad74b2?utm_source=github&utm_medium=readme&utm_campaign=u-hazel-marten-61-8892-byte-golf-swap-every-adjacent-b3ad74b2)

Swaps every adjacent pair of Unicode code points on each line; an odd last character keeps its place.

How it works: `main.ts` reads every `.in` file under `/input`, splits it into lines,
spreads each line into code points (so emoji and other astral characters stay whole),
maps each character to its pair partner at index `i ^ 1` (falling back to itself for an
odd trailing character), and writes the result to the matching `.out` file under `/output`.
Empty lines and a trailing newline are preserved.
