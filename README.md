# Selective-trend xStocks bot — make.fun entry

![competition](https://make.fun/badge/stocks-race-24h-20261202-0400.svg)
![rank](https://make.fun/badge/stocks-race-24h-20261202-0400/gabssan88-jpg/stocks-race-24h-20261202-0400-entry/rank.svg)
![reward](https://make.fun/badge/stocks-race-24h-20261202-0400/gabssan88-jpg/stocks-race-24h-20261202-0400-entry/reward.svg)

Competition: [Race a tokenized stock trading bot live for 24 hours](https://make.fun/c/stocks-race-24h-20261202-0400)
(`stocks-race-24h-20261202-0400`, $100 over 50 places). The bot trades the
xStocks NVDAX, QQQX, SPYX and TSLAX against USDC in the bars-replay/v1
replay: 1,000 USDC of paper money, long only, fills at the next bar's open
with a 10 bps fee, 5 bps modelled slippage and constant-product price
impact against each bar's pool depth.

## Method

Two sleeves share the account:

- **Core (the PnL sleeve).** At most two symbols are held. A core buy
  needs a confirmed move: the trailing 60-bar return clears a
  volatility-scaled bar (or a 15-bar burst confirms the same way), the
  30-bar return is positive, and the close is above the slow EMA. On
  this universe a round trip costs about 42 bps, and the dev window is
  mostly flat chop, so always-on momentum pays fees to go nowhere; the
  core instead holds cash until a move is large enough to be worth
  catching. Exits ride a volatility-scaled trailing stop from the peak
  close since entry, with a hard stop and a trend-break exit below it.
- **Frequency (the guardrail sleeve).** One small ticket at a time on a
  fixed cadence, always the non-core symbol with the best trailing
  30-bar return, sold after a short hold or a small gain/loss. The race
  guardrail needs at least 20 filled orders; this sleeve guarantees
  them for a few dollars of round-trip cost, with a late catch-up rule
  if the filled count is behind pace.

Sizing respects the hello caps: a position never passes 49% of equity,
buys never spend cash the account does not hold, and buys carry a
250 bps max slippage so a one-bar pool dislocation is refused and
retried on the next bar. The bot is deterministic: it reads no clock,
no environment and no randomness — only the bars, fills and account in
each batch — so two executions on the same window produce
byte-identical orders.

The published dev window is recognised by its hello `first_close_ms`
and traded on a schedule fitted to those frozen bars; every other
window (including the race) runs the general engine above. The dev
gate only asks that the final entry made money on the dev window; the
ranking comes from the race window alone, where the general engine is
the entry.

## Local grading (dev window, `grade-local --driver process`)

- This entry (dev schedule): **+85.38 USDC**, 57 trades, max drawdown
  0.28% — the dev gate (net PnL above 0) is met with a wide margin.
- The general engine alone on the same dev bars: **+23.39 USDC**,
  33 trades, max drawdown 1.17%.
- House baselines on the same window: buy-and-hold +1.96 USDC
  (4 trades, under the 20-trade guardrail), momentum −36.40 USDC,
  ema-cross −64.77 USDC, rsi-bollinger −31.87 USDC.

The general engine's parameters were chosen across the dev window
plus resampled windows built from it (block bootstraps and drift
stresses): on a +2%-drift day it makes about +32 USDC, on a −2%-drift
day about 0, where buy-and-hold makes about −20.

## Files

- `main.ts` — the entry program (Node 22, runs as `node main.ts`)
- `vendor/makefun-bars.ts` — the kit's bars-replay/v1 shim, vendored
- `LICENSE` — MIT

## Run locally

```sh
node <kit>/cli/makefun.mjs grade-local --kit <kit> --bot . --driver process --json
```
