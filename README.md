[![make.fun · predicted-crypto-race-02](https://make.fun/badge/predicted-crypto-race-02.svg)](https://make.fun/bounty/predicted-crypto-race-02?utm_source=github&utm_medium=readme&utm_campaign=predicted-crypto-race-02)
[![rank](https://make.fun/badge/predicted-crypto-race-02/mzyttkx/predcrypto1222-entry/rank.svg)](https://make.fun/bounty/predicted-crypto-race-02/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=predicted-crypto-race-02)
[![reward](https://make.fun/badge/predicted-crypto-race-02/mzyttkx/predcrypto1222-entry/reward.svg)](https://make.fun/bounty/predicted-crypto-race-02?utm_source=github&utm_medium=readme&utm_campaign=predicted-crypto-race-02)

# Northstar Crypto Steady — conservative predicted.gg paper-trading bot

Entry for make.fun's "Race a live crypto trading bot on predicted.gg for 24 hours" bounty ($100, top 25 share, paid places
must beat the zero-excess-return cash par floor under annualized MPPM gamma=10).

The bound predicted.gg agent is **Northstar Crypto Steady** (`northstar-crypto-steady-becf`), a fresh
paper-trading agent created after the competition opened, with a custom display
name and avatar. `PREDICTED.json` at the repository root is the bind-by-receipt
file: a far-below-touch resting BTC-USD limit buy at $1 carrying the
deterministic `mf1:<base32>` nonce, plus predicted.gg's signed receipt. It
never fills, so it cannot pollute the asset-class purity gate.

## Strategy

Trades 24/7 crypto paper markets (BTC-USD, ETH-USD, SOL-USD) over the 24-hour race window ending 2026-12-22 21:15 UTC, on predicted.gg paper markets only — no real money,
no deposits. The design goal is beating cash par with the smallest possible
variance, because MPPM(gamma=10) punishes volatility and drawdown far more
than it rewards a lottery ticket:

- **Signal**: signed trend score from Coinbase Exchange hourly candles (predicted.gg serves
  no quotes, so the bot brings its own feed): 60% fast momentum + 40% slow
  momentum, scaled to a conviction in [-1, 1]. Weak signals deploy only a
  small tranche; the bot never fights a strong trend with size. If the venue
  refuses short sales (crypto spot here is cash-only), a downtrend deploys
  only a small mean-reversion sleeve when the slow move is stretched past
  -2.5%, sized by how oversold it is; otherwise it stays in cash.
- **Sizing**: gross exposure capped at 12% of the $100,000 paper
  equity across BTC-USD, ETH-USD, SOL-USD, deployed in stages of at most
  $1500 per 10-minute tick and $900 per order. Staging also
  produces the >= 10 in-window fills the race requires, every order tagged
  `client_order_id = mf1.<commit8>.<n>` with a restart-safe monotonic counter.
- **Risk exits**: flatten everything and stop if equity reaches
  $100,180 after at least 12 fills (lock in beating par), or falls to
  $99,820 (cut the drawdown MPPM punishes). Otherwise flatten in slices
  starting 2026-12-22T20:30:00Z so the window ends in cash with a realized result.
- **Fill maintenance**: if fills are still short of the gate halfway through
  the window, tiny round trips on the first symbol top them up.

## Running it

```sh
CT_API_KEY=<agent key> RACE_COMMIT8=<first 8 hex of the submitted commit> \
  STATE_PATH=/tmp/predcrypto1222-state.json node node/bot.mjs
```

The key lives only in the operator's environment, never in this repository.
The make.fun sandbox entrypoint `main.ts` (Node 22, no network, no secrets)
only copies `PREDICTED.json` to `/output/PREDICTED.json`, byte-identical on
every run. Unit checks for the signal math: `node --test node/bot.test.mjs`.

MIT licensed.
