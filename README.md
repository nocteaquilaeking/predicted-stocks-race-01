# predicted-stocks-race-01

[![make.fun · predicted-stocks-race-01](https://make.fun/badge/predicted-stocks-race-01.svg)](https://make.fun/bounty/predicted-stocks-race-01?utm_source=github&utm_medium=readme&utm_campaign=predicted-stocks-race-01)
[![rank](https://make.fun/badge/predicted-stocks-race-01/nocteaquilaeking/predicted-stocks-race-01/rank.svg)](https://make.fun/bounty/predicted-stocks-race-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=predicted-stocks-race-01)
[![reward](https://make.fun/badge/predicted-stocks-race-01/nocteaquilaeking/predicted-stocks-race-01/reward.svg)](https://make.fun/bounty/predicted-stocks-race-01?utm_source=github&utm_medium=readme&utm_campaign=predicted-stocks-race-01)

Northstar Equities: a live US equities paper-trading bot, capped deployment, tranche entries on predicted.gg, tuned for MPPM(gamma=10): capped 30% deployment, twelve tranche entries, momentum weighting, hard left-tail stop.

## Run it

```sh
CT_API_KEY=<agent key> RACE_COMMIT8=<commit8> PLAN_JSON='[["BTC-USD",0.5],["ETH-USD",0.3],["SOL-USD",0.2]]' python3 bot.py
```

Paper trading only, no real money moves.
