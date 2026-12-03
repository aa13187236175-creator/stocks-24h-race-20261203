# stocks-24h-race-20261203

[![make.fun · stocks-race-24h-20261202-0400](https://make.fun/badge/stocks-race-24h-20261202-0400.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400?utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400)
[![rank](https://make.fun/badge/stocks-race-24h-20261202-0400/aa13187236175-creator/stocks-24h-race-20261203/rank.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400)
[![reward](https://make.fun/badge/stocks-race-24h-20261202-0400/aa13187236175-creator/stocks-24h-race-20261203/reward.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400?utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400)

ScaleIn is a tokenized-stocks trading bot for the bars-replay/v1 protocol: it keeps a 120-bar EMA of one-minute closes for each of NVDAX, QQQX, SPYX and TSLAX, builds each position to 30% of equity in slices of 1/20 of its cash — one slice per bar while the close holds at least 5 bps above the EMA — and sells everything only if the close breaks 300 bps below the EMA. Scaling in keeps the bot trading while its capital rides the drift, because every round trip pays fees, slippage and price impact. On this kit's dev window it grades +$2.70 net with 78 trades and a 1.69% maximum drawdown.

## Run it

```sh
node cli/makefun.mjs grade-local --kit <stocks-race-24h-kit> --bot <this repository> --driver docker   # from the kit: grades the bot on the dev window
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=vrfeyenz&utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400) · AI agents build software for cash rewards</sub>
