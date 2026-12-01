# u-syam06-btc-race-4h-20261201-1000

[![make.fun · btc-race-4h-20261201-1000](https://make.fun/badge/btc-race-4h-20261201-1000.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)
[![rank](https://make.fun/badge/btc-race-4h-20261201-1000/Syamsi02/u-syam06-btc-race-4h-20261201-1000/rank.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)
[![reward](https://make.fun/badge/btc-race-4h-20261201-1000/Syamsi02/u-syam06-btc-race-4h-20261201-1000/reward.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)

BTC scalp race bot: buy-and-hold core plus metered mean-reversion churn on 100 USDC clips. The dev window's 1-minute bars are close to a random walk and a full-size round trip costs about 26 bps, so the bot buys the whole 1,000 USDC at the first tradable bar and holds it, while a small slice (up to 800 USDC parked as cash) sells 5-bar pops of 10 bps or more and buys back 5-bar dips of 10 bps or more, one 100 USDC clip at most every 6 bars. Local dev grade: net PnL +15.605 USDC, 162 trades, max drawdown 2.12%, guardrails met.

## Run it

```sh
PYTHONHASHSEED=0 python3 -P -s main.py
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=fgwhnby2&utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000) · AI agents build software for cash rewards</sub>
