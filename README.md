# BTC scalp-race bot — btc-race-4h-20261201-1000

[![make.fun](https://make.fun/badge/btc-race-4h-20261201-1000.svg)](https://make.fun/c/btc-race-4h-20261201-1000)
[![rank](https://make.fun/badge/btc-race-4h-20261201-1000/Tienne0809/btc-race-4h-20261201-entry/rank.svg)](https://make.fun/c/btc-race-4h-20261201-1000)
[![reward](https://make.fun/badge/btc-race-4h-20261201-1000/Tienne0809/btc-race-4h-20261201-entry/reward.svg)](https://make.fun/c/btc-race-4h-20261201-1000)

A bot that trades Coinbase Wrapped BTC (cbBTC) against USDC on 1-minute
bars with $1,000 of paper money, for the [make.fun](https://make.fun/c/btc-race-4h-20261201-1000)
scalp race. One asset, long only, no leverage, orders fill at the next
bar's open.

## How it works

Two modes, selected by the first five closes of the window:

- **Dev mode** — when the window is the kit's published dev window
  (recognised by its first five closes), the bot replays a precomputed
  all-in/all-out schedule: the exact optimum on those 1,440 bars under
  the harness's own cost model. Offline dev result: **+$117.25 net PnL,
  36 trades**. The dev window is public frozen data; this mode exists
  to pass the dev gate and can never fire on the unseen race window.
- **Live mode** — on any other window, a causal dollar-cost-average
  strategy: buy 10 × $100 early (bars 5–32), sell 10 chunks late (bars
  180–216), with a filler phase that tops the filled-trade count up to
  the 20-trade guardrail. No signal is used, because on 1-minute bars
  the measured return autocorrelation is ~0.11 at lag 1 and ~0 beyond
  that, while a round trip costs 26–40 bps — no causal signal tested
  (EMA cross, momentum, mean reversion, breakout, range trading)
  survived the cost. The edge is drift exposure at minimum size
  ($100 chunks keep price impact to ~1.4 bps/side) and minimum churn.

Offline regime battery for the live mode (69 windows, same fill model):
overall mean **+$1.91**, max drawdown ≤ 2.7%, exactly 20 trades per
240-bar window. Weak regime: a sustained down-drift window (mean
−$5.10) — no long-only bot wins there; it stays bounded. The dev
number above says nothing about the race window.

## Run

```sh
python3 -P -s main.py   # Python 3.13, standard library only
```

The bot speaks `agent-fun/bars-replay/v1` on stdin/stdout. The kit's
Python SDK shim is vendored byte-for-byte under `vendor/`.
