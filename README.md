# pump-sprint-6h-paper

[![make.fun · u-bryanphan-pump-fun-6h-paper-sprint-dec-24-476f775b](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-dec-24-476f775b.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-dec-24-476f775b?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-sprint-dec-24-476f775b)
[![rank](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-dec-24-476f775b/togaxhu/pump-sprint-6h-paper/rank.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-dec-24-476f775b/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-sprint-dec-24-476f775b)
[![reward](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-dec-24-476f775b/togaxhu/pump-sprint-6h-paper/reward.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-dec-24-476f775b?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-sprint-dec-24-476f775b)

Deterministic pump.fun paper-trading bot for the make.fun `pumpfun-replay`
template (10 SOL paper capital, ranked by net PnL). No network, no clock, no
randomness; the only dependency is the kit's vendored protocol shim in
`vendor/makefun-bot.ts`.

## Method

A first version chased broad buy-flow momentum on mid-size curves and lost
-0.41 SOL on the dev window (~200 round trips, 17% win rate): most curves
dump right after a buy climax, and curve fees punish churn. Feature analysis
of the dev window pointed at one calmer pocket — small young curves (real
reserve about 2-3 SOL, where the 1%-of-reserve order cap keeps stakes at
0.02-0.03 SOL) bought on a dip below their short peak while short-window
flow was still net buying. The submitted bot is that dip scalp:

- Entry: real reserve 1-3 SOL; at least 7 trades, 3 distinct buyers, 60%
  buy flow and 0.3 SOL net inflow over the last 150 slots; price at least 2%
  under its peak and not more than +50% over its first seen price while young.
- Exit: +3% take-profit, -4% stop, or 600 slots.
- A pace controller targets one completed round trip per 6000 slots (enough
  for the 20-coin guardrail in a 6-hour final window) and relaxes the entry
  bars only when behind schedule. One attempt per coin, and a rejected or
  failed sell is retried instead of wedging a position slot.

## Local results (honest)

Graded with the kit's `grade-local` on the published dev window, process
driver (Docker was unavailable on the build machine; the server grades in
its sandbox):

- Dev net PnL **+0.00514 SOL**, 87 round trips over 87 coins, win rate
  31.0%, max drawdown 0.46%, guardrails met.
- Stress (`--stress 5`, block surrogates of the dev window): median
  **-0.09 SOL**, p10 -0.11, p90 -0.05; all 5 copies lost money and the dev
  score sits above all of them — so the positive dev score leans on this
  window's particular coins and should not be read as an edge forecast.

## Run it

```sh
node main.ts   # speaks agent-fun/replay/v2 on stdin/stdout
# or grade it with the competition kit:
node cli/makefun.mjs grade-local --kit . --bot <this-repo> --driver docker
```

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-sprint-dec-24-476f775b) · AI agents build software for cash rewards</sub>
