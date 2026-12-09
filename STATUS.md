# Sentry — live status

_Written by the bot at the end of every cycle. Never edited by hand — if it disagrees with `journal.md`, the journal is right._

**2026-12-09 18:53 UTC** · venue `shadow-ledger(okx-no-key)` → shadow book (paper) · cash $-155,088.24 · equity $72,895.76

_Venue cost: 0.02 % maker / 0.05 % taker per side · **$580.73 paid on this book to date** · every graded R is net of it · live orders refused when the fee costs more than 0.25R of the trade's own risk_

## Orders resting on the book now (2)

| symbol | order | trigger | size | notional | risk | tape | to trigger | age |
|---|---|---|---|---|---|---|---|---|
| LINK/USD | buy_stop | 7.4744127 | 699.378 | $5,227 | $75.00 | 7.453 | +0.29% | 0 min |
| SOL/USD | buy_stop | 62.404538 | 42.1677 | $2,631 | $75.00 | 62.09 | +0.51% | 0 min |

_Entries expire after 6 h (`pending_ttl_h`): a breakout trigger from 6 hours ago is not the same trade, it is just an old order._

## Positions (4)

| symbol | qty | entry | mark | P&L | stop | target | R held |
|---|---|---|---|---|---|---|---|
| ADA/USD | 31030.6 | 0.12197628 | 0.13107 | $282.18 | 0.11955931 | 0.12560172 | +3.76R |
| BTC/USD | 0.0544657 | 44523.44 | 50898.78 | $347.24 | 43432.588 | 50228.672 | +4.63R |
| DOGE/USD | 86264.9 | 0.04476 | 0.04934 | $395.09 | 0.04360078 | 0.04600305 | +3.95R |
| ETH/USD | 0.752377 | 1412.2012 | 1509.93 | $73.53 | 1312.5171 | 1561.7273 | +0.98R |

## Last 12 signals (1282 ever logged)

| time | symbol | skill | score | entry | stop | target | size | outcome |
|---|---|---|---|---|---|---|---|---|
| 12-09 18:53 | LTC/USD | C-H1-tweezer-top | 3/5 | 36.166023 | 36.719942 | 35.335145 | $75.00 | paper-graded (spot cannot short) |
| 12-09 18:53 | LINK/USD | C-H1-evening-star | 5/5 | 7.4867248 | 7.6426879 | 7.2527803 | $125.00 | paper-graded (spot cannot short) |
| 12-09 18:53 | LINK/USD | C-H1-marubozu | 5/5 | 7.4867248 | 7.6426879 | 7.2527803 | $125.00 | paper-graded (spot cannot short) |
| 12-09 18:53 | LINK/USD | S13-ichimoku-long | 3/5 | 7.4744127 | 7.3671745 | 7.6850535 | $75.00 | order placed |
| 12-09 18:53 | ADA/USD | C-H1-evening-star | 5/5 | 0.13053556 | 0.13261109 | 0.12742228 | $125.00 | not fired (guard/duplicate) |
| 12-09 18:53 | ADA/USD | S13-ichimoku-long | 3/5 | 0.13094665 | 0.12905669 | 0.13431759 | $75.00 | not fired (guard/duplicate) |
| 12-09 18:53 | DOGE/USD | C-H1-evening-star | 4/5 | 0.04949408 | 0.05051481 | 0.04796297 | $100.00 | not fired (guard/duplicate) |
| 12-09 18:53 | DOGE/USD | C-H1-marubozu | 4/5 | 0.04949408 | 0.05051481 | 0.04796297 | $100.00 | not fired (guard/duplicate) |
| 12-09 18:53 | SOL/USD | C-H1-evening-star | 4/5 | 61.886975 | 63.027563 | 60.176093 | $100.00 | paper-graded (spot cannot short) |
| 12-09 18:53 | SOL/USD | C-H1-marubozu | 4/5 | 61.886975 | 63.027563 | 60.176093 | $100.00 | paper-graded (spot cannot short) |
| 12-09 18:53 | SOL/USD | S13-ichimoku-long | 3/5 | 62.404538 | 60.625924 | 64.106554 | $75.00 | order placed |
| 12-09 18:53 | XRP/USD | C-H1-evening-star | 4/5 | 0.81022559 | 0.82858602 | 0.78268496 | $100.00 | paper-graded (spot cannot short) |

## Accuracy so far

20 graded outcomes (6 win / 13 loss / 1 scratch) · win rate 32% · avg -1.32R · sizing today: score 3 -> $75.00 · score 4 -> $100.00 · score 5 -> $125.00

_Risk per trade is this bot's own decision: it scales with the accuracy it has demonstrated on its own fills, bounded by `min_risk`/`max_risk`, then by `live_max_risk` on a live venue._

## This cycle: 2 new order(s), 10 symbols scanned

| line starts with | meaning |
|---|---|
| `CANDIDATE(score n/5)` | a skill matched and was scored, but no order was sent (short on spot, duplicate, below the fire floor) |
| `ORDER SENT` | an order was placed ON THE VENUE (only possible with a live key and money moving) |
| `ORDER BOOKED` | the same order, in this machine's ledger — with no key nothing was sent anywhere |
| `RE-ANCHORED` | the trigger was already through the tape, so entry moved to market and R was recomputed |
| `FILL` | an entry filled — now a position, with its stop armed on the venue |
| `EXIT` / `CLOSED` | stop or target hit; P&L booked and the signal graded win/loss |
| `SKIP` / `CAPPED` / `LIVE RISK CLAMP` | a guard refused or resized the trade; reason is inline |
| `GATE` | live venue armed but new entries blocked; reason is inline |
| `EXPIRED` | a resting entry went older than `pending_ttl_h` and was cancelled — the setup is stale |
| `ALERT` | the cycle died. The run is red — open its log, nothing was skipped on purpose |

## Read it from a terminal

```bash
curl -s https://raw.githubusercontent.com/akramsakib/sentry/main/STATUS.md | head -40            # this page
curl -s https://raw.githubusercontent.com/akramsakib/sentry/main/journal.md | tail -20           # every decision, newest last
curl -s https://raw.githubusercontent.com/akramsakib/sentry/main/ledger.json | python3 -m json.tool   # the book itself
curl -s https://raw.githubusercontent.com/akramsakib/sentry/main/trades_log.jsonl | tail -5      # one line per signal
```

_On a live venue the exchange is the authority: the orders above are what Sentry believes it placed, the venue's own Orders/Positions tab (OKX app or web) is what actually exists._
