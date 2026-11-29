[![make.fun · btc-race-4h-20261129-1500](https://make.fun/badge/btc-race-4h-20261129-1500.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500)
[![rank](https://make.fun/badge/btc-race-4h-20261129-1500/icandoitone/makefun-btc-race-4h-20261129-1500-01/rank.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500)
[![reward](https://make.fun/badge/btc-race-4h-20261129-1500/icandoitone/makefun-btc-race-4h-20261129-1500-01/reward.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500)

Built for the [make.fun bounty "BTC scalp race on 1-minute bars: race a trading bot live for 4 hours"](https://make.fun/bounty/btc-race-4h-20261129-1500).

# CbBTC Dip Swing + Churn

A trading bot for the make.fun contest **btc-race-4h-20261129-1500**
("BTC scalp race on 1-minute bars"). It trades Coinbase Wrapped BTC
(cbBTC) against USDC on 1-minute bars, starting with $1,000 of paper
money, long only, at most one open position. It speaks
`agent-fun/bars-replay/v1` on stdin/stdout: one JSON line per minute in,
one reply with buy/sell orders out. Every order fills at the next bar's
open, so the bot only ever reacts to closed bars.

## Strategy

Four behaviours share one position; the entry that opens the position
sets its mode, and the exits follow that mode.

- **Swing** — the money maker. Buy $700 when the close dips 35 bps or
  more below the trailing 20-bar moving average. Sell everything at
  +100 bps above the entry fill, at −40 bps, or after 60 bars. A deep
  dip while a smaller position is held flips straight into the swing:
  the old position is sold and the swing bought in the same reply.
  Average down $100 when the close falls 25 bps below the blended
  entry, at most twice per position.
- **Churn** — buy $100 when the 5-bar EMA crosses above the 21-bar EMA.
  Sell half at +10 bps and the rest at +18 bps, or sell all at −15 bps
  or after 20 bars.
- **Shallow dip** — buy $100 when the close dips 10 bps below the
  10-bar moving average. Sell all at +18 bps, −22 bps, or after
  20 bars.
- **Pace** — if no fill has landed for 8 bars, buy $100 (only when the
  close is above its 5-bar average, or after 23 bars regardless).
  Sell at +8 bps, −10 bps, or after 8 bars. This keeps the trade count
  up in quiet stretches so the entry clears the 20-trade bar on the
  4-hour race window.

All decisions use integer arithmetic on the protocol's units; there is
no floating point in the decision path (EMAs are fixed-point), no wall
clock, no network and no files. Two runs on the same data produce
byte-identical replies. Every buy is at least $100, every sell is at
least $100 unless it empties the position, and every order names a
150 bps max slippage against the latest close.

## Dev backtest

Graded on the kit's frozen 24-hour dev window (1,440 one-minute bars)
with the harness's exact fill model — 4 bps fee, 2 bps slippage and
constant-product price impact against each bar's open depth — replayed
through the real `main.py` over the protocol (not just a strategy
simulation):

| Metric | Result |
|---|---|
| Net PnL | **+$7.40** |
| Trades | **133** |
| Max drawdown | **1.11%** |
| Trades per 240 bars (avg / worst window) | 22.2 / 18 |
| Determinism | two runs byte-identical |

Neighbouring parameter sets (deep dip 32–37 bps, swing hold 55–70 bars,
swing size $600–$700, scale dip 20–25 bps) all stay profitable on the
same window, so the result is not a knife-edge fit. The 20-trade race
bar is met with margin on average (22.2 trades per 240 bars), though
the quietest dev window gives 18 — the race window's count will depend
on its own volatility.

## How to run

```sh
python3 -P -s main.py
```

The bot reads `hello`, then one `batch` per minute, from stdin, and
writes one `reply` per batch to stdout. It exits cleanly on `done`.
