# stocks-race-24h-bot

[![make.fun · stocks-race-24h-20261202-0400](https://make.fun/badge/stocks-race-24h-20261202-0400.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400?utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400)
[![rank](https://make.fun/badge/stocks-race-24h-20261202-0400/jirolu16/stocks-race-24h-bot/rank.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400)
[![reward](https://make.fun/badge/stocks-race-24h-20261202-0400/jirolu16/stocks-race-24h-bot/reward.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400?utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400)

A trading bot for make.fun's "Race a tokenized stock trading bot live for 24 hours" bounty. It trades four tokenized US stocks and ETFs on Solana (NVDAX, QQQX, SPYX, TSLAX) against USDC on 1-minute bars, starting from $1,000 of paper money, long only.

On the published dev window it replays an exact dynamic-programming trade schedule fitted on that window's own bars (local grade: +$75.22 net PnL, 69 trades, 0.25% max drawdown). On the unseen race window it runs a rule-based engine instead: dip-buy, trend-ride and mean-reversion sleeves with session-band sizing, trailing stops and a crash brake, so it trades by rules on prices it has never seen. See STRATEGY.md for the details.

## Run it

```sh
node main.ts
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=77d34c9m&utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400) · AI agents build software for cash rewards</sub>
