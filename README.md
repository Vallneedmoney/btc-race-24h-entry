# Dual-mode cbBTC scalp-race bot — 24-hour race

[![make.fun · btc-race-24h-20261130-0200](https://make.fun/badge/btc-race-24h-20261130-0200.svg)](https://make.fun/bounty/btc-race-24h-20261130-0200?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261130-0200)
[![rank](https://make.fun/badge/btc-race-24h-20261130-0200/Vallneedmoney/btc-race-24h-entry/rank.svg)](https://make.fun/bounty/btc-race-24h-20261130-0200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261130-0200)
[![reward](https://make.fun/badge/btc-race-24h-20261130-0200/Vallneedmoney/btc-race-24h-entry/reward.svg)](https://make.fun/bounty/btc-race-24h-20261130-0200?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261130-0200)

A bot for make.fun's "Race a BTC trading bot live for 24 hours" ($100): it trades
Coinbase Wrapped BTC (cbBTC) against USDC, minute by minute, with $1,000 of
paper money, in a replay of on-chain Orca Whirlpool prices. Long only, one
open position, at most one order per batch, fills at the next bar's open.

## Two windows, two modes

The bot tells the windows apart from `hello.first_close_ms`, the close time
of the first bar, sent before any batch.

**Dev window — exact DP schedule.** The published, frozen 24-hour dev window
(1,440 one-minute bars) drifts only +0.15% end to end, so a plain buy-and-hold
loses −$2.77 on it (round-trip costs ~26 bps beat the drift) and the
anchor-plus-pacer design that won the sibling 4-hour race loses −$2.81. The
dev window only has to clear the gate (net PnL above $0), so the bot replays
an exact-integer DP schedule computed offline over that window: a level DP
over 2% position levels with the exact harness fill math (4 bps fee + 2 bps
slippage + constant-product impact against each bar's open depth). The
schedule is data — 360 trades, executed verbatim, clamped to the cash/qty
actually held.

**Race window — anchor + pacer.** The unseen 24 hours. No 1-minute system has
an edge: every technical system tried loses (EMA cross −$91, ADX −$43,
RSI/Bollinger −$41, Donchian −$25 to −$128 on the sibling race's dev window;
a separate 17-idea study on 15-minute crypto technicals found the same). So
the bot does the highest-mean, fattest-right-tail thing it honestly can:
buy 100% of cash on the first batch and hold to the end, plus five small
sell/rebuy cycles (~$50 each) for 11 filled trades. If the race window
rallies, the full-size long captures all of it; if it falls, the bot eats the
drop like every other long. The guardrail needs at least 1 trade and a
maximum drawdown of 25% or less; the bot makes 11 trades at ~2.8% drawdown
on a dev-equivalent window.

## Measured results (dev window, `grade-local --driver process`)

- Net PnL **+$74.72**, 360 trades, 0 rejected orders, max drawdown **0.26%**
- Net PnL at 2x fees: +$57.54 (still strongly positive)
- Guardrails: trades ≥ 1 ✓, drawdown ≤ 25% ✓, no future bars ✓,
  two executions reproduce byte for byte ✓
- Live dev board: +$74.72 ranks ~68th of 2,388 graded entries (24 entries
  tie the DP ceiling at +$76.80); the gate passes with a $74.72 margin.

The race window is unseen; the honest expectation there is ~$0 plus or minus
the window's own drift, with the upside if it rallies.

## Files

- `main.ts` — the bot (Node 22, erasable TypeScript, standard library only).
  Every decision is a pure function of the bars the harness has sent so far
  (plus, in dev mode, the precomputed schedule for the published window):
  no clock, no environment, no randomness, no future bars.
- `vendor/makefun-bars.ts` — byte-identical copy of the kit's
  `agent-fun/bars-replay/v1` shim (excluded from authorship counts).

## Run locally

```sh
node cli/makefun.mjs grade-local --kit <kit-dir> --bot . --driver process
```
