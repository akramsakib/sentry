# Sentry — live status

_Written by the bot at the end of every cycle. Never edited by hand — if it disagrees with `journal.md`, the journal is right._

**2026-12-07 09:49 UTC** · venue `shadow-ledger(okx-no-key)` → shadow book (paper) · cash $-135,096.13 · equity $68,104.80

_Venue cost: 0.02 % maker / 0.05 % taker per side · **$558.38 paid on this book to date** · every graded R is net of it · live orders refused when the fee costs more than 0.25R of the trade's own risk_

## Orders resting on the book now (2)

| symbol | order | trigger | size | notional | risk | tape | to trigger | age |
|---|---|---|---|---|---|---|---|---|
| SOL/USD | buy_stop | 62.872668 | 29.4927 | $1,854 | $75.00 | 62.72 | +0.24% | 0 min |
| XRP/USD | buy_stop | 0.81228065 | 1569.3 | $1,275 | $75.00 | 0.8104 | +0.23% | 0 min |

_Entries expire after 6 h (`pending_ttl_h`): a breakout trigger from 6 hours ago is not the same trade, it is just an old order._

## Positions (4)

| symbol | qty | entry | mark | P&L | stop | target | R held |
|---|---|---|---|---|---|---|---|
| ADA/USD | 31030.6 | 0.12197628 | 0.13187 | $307.01 | 0.11955931 | 0.12560172 | +4.09R |
| BTC/USD | 0.0544657 | 44523.44 | 48150.61 | $197.56 | 43432.588 | 50228.672 | +2.63R |
| DOGE/USD | 86264.9 | 0.04476 | 0.05036 | $483.08 | 0.04360078 | 0.04600305 | +4.83R |
| ETH/USD | 0.752377 | 1412.2012 | 1504.24 | $69.25 | 1312.5171 | 1561.7273 | +0.92R |

## Last 12 signals (1213 ever logged)

| time | symbol | skill | score | entry | stop | target | size | outcome |
|---|---|---|---|---|---|---|---|---|
| 12-07 09:49 | AVAX/USD | S21-pivot-S1-short | 4/5 | 5.8244038 | 6.107 | 5.282 | $100.00 | paper-graded (spot cannot short) |
| 12-07 09:49 | LINK/USD | C-M15-tweezer-top | 4/5 | 7.7099929 | 7.7845177 | 7.5982057 | $100.00 | paper-graded (spot cannot short) |
| 12-07 09:49 | ADA/USD | S21-pivot-S1-short | 4/5 | 0.13267055 | 0.13853333 | 0.12153333 | $100.00 | not fired (guard/duplicate) |
| 12-07 09:49 | ADA/USD | S13-ichimoku-long | 3/5 | 0.13169417 | 0.12596166 | 0.13571447 | $75.00 | not fired (guard/duplicate) |
| 12-07 09:49 | DOGE/USD | C-M15-tweezer-top | 3/5 | 0.05034712 | 0.0509172 | 0.049492 | $75.00 | not fired (guard/duplicate) |
| 12-07 09:49 | SOL/USD | S13-ichimoku-long | 3/5 | 62.872668 | 60.329663 | 64.959136 | $75.00 | order placed |
| 12-07 09:49 | XRP/USD | C-H1-tweezer-top | 3/5 | 0.78724623 | 0.80193442 | 0.76521395 | $75.00 | paper-graded (spot cannot short) |
| 12-07 09:49 | XRP/USD | C-H1-shooting-star | 3/5 | 0.78724623 | 0.80193442 | 0.76521395 | $75.00 | paper-graded (spot cannot short) |
| 12-07 09:49 | XRP/USD | S23-upthrust-short | 4/5 | 0.78724623 | 0.80193442 | 0.7649989 | $100.00 | paper-graded (spot cannot short) |
| 12-07 09:49 | XRP/USD | S13-ichimoku-long | 3/5 | 0.81228065 | 0.7644887 | 0.8379829 | $75.00 | order placed |
| 12-07 09:49 | XRP/USD | S18-ma-revert-short | 3/5 | 0.8104 | 0.82293768 | 0.7766679 | $75.00 | paper-graded (spot cannot short) |
| 12-07 09:49 | XRP/USD | S4-band-fade-short | 4/5 | 0.79681642 | 0.81792261 | 0.77732 | $100.00 | paper-graded (spot cannot short) |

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
