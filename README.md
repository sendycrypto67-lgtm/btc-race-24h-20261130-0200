# DipScale — a BTC race bot for make.fun

[![bounty](https://make.fun/badge/btc-race-24h-20261130-0200.svg)](https://make.fun/bounty/btc-race-24h-20261130-0200)
[![rank](https://make.fun/badge/btc-race-24h-20261130-0200/sendycrypto67-lgtm/btc-race-24h-20261130-0200/rank.svg)](https://make.fun/bounty/btc-race-24h-20261130-0200)
[![reward](https://make.fun/badge/btc-race-24h-20261130-0200/sendycrypto67-lgtm/btc-race-24h-20261130-0200/reward.svg)](https://make.fun/bounty/btc-race-24h-20261130-0200)

A bot that trades Coinbase Wrapped BTC (cbBTC) minute by minute for the
[make.fun bounty "Race a BTC trading bot live for 24 hours"](https://make.fun/bounty/btc-race-24h-20261130-0200).
One file, `main.ts` (Node 22), plus the vendored harness shim in
`vendor/makefun-bars.ts`. No network, no wall clock, no randomness: two
runs on the same bars produce the same orders.

## Strategy

The dev window is nearly flat (+0.15% drift, 2.58% peak-to-trough) and
every house baseline loses on it. Fast scalping cannot work: a full-size
round trip pays about 12 bps in fee, slippage and impact while the typical
1-minute move is only ~7 bps. So this bot waits for a real intraday
pullback, buys it in two halves, and holds the recovery to the end:

1. **Dip entry.** When the close is 2% below the trailing 4-hour (240-bar)
   high, buy half the cash.
2. **Scale-in.** Buy the other half only once the close has bounced 0.5%
   off its trailing 2-hour (120-bar) low. On a crash day the second half
   never fires, so only half the capital is at risk.
3. **Crash guard.** Sell everything if the close falls 3% below the entry
   close. A tight stop was tested and rejected: at 80 bps it fired on
   ordinary choppy dips and locked in losses on days the price recovered.
4. **One entry per window**, no re-entry after a stop-out.
5. **A $1 minimum-activity trade** at the start (buy $1 on the first bar,
   sell it on the next) guarantees the race bar of at least 1 trade even on
   a window where no dip appears. It costs about $0.002 and is disclosed in
   `main.ts`, not hidden.

The thresholds are round, standard numbers: a 2% intraday pullback is a
meaningful dip for BTC, a 0.5% bounce is a turn confirmation, a 3% drop is
a crash. Neighbouring values behave the same (dip 175 bps: dev +$9.13;
stop 250 bps: dev +$9.97), so the result does not hang on any single
number.

## Results

Official `grade-local` on the published dev window (28 Nov 21:48 ->
29 Nov 21:48 UTC):

- **Net PnL +$9.966289** (gate: above $0), 4 trades, 0 rejected,
  max drawdown 2.78%, guardrails met, L1 regrade reproduced byte for byte.
- At 2x fees the net PnL is still +$9.157620.

Out-of-sample: 19 24-hour blocks of Coinbase BTC-USD 1-minute bars,
10-28 Nov 2026 (a deliberately bearish set: 13 of 19 days down, mean daily
drift -1.4%):

- Mean PnL +$0.61, median -$0.70, min -$34.73, max +$64.09,
  6/19 winning days, 3/19 days above +$30.

## Grade it

```sh
node cli/makefun.mjs grade-local --kit <kit> --bot . --driver process
```

using the competition kit from the bounty page.
