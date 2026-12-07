# Sentry — live status

_Written by the bot at the end of every cycle. Never edited by hand — if it disagrees with `journal.md`, the journal is right._

**2026-12-07 01:10 UTC** · venue `shadow-ledger(okx-no-key)` → shadow book (paper) · cash $-130,470.43 · equity $59,833.15

_Venue cost: 0.02 % maker / 0.05 % taker per side · **$556.07 paid on this book to date** · every graded R is net of it · live orders refused when the fee costs more than 0.25R of the trade's own risk_

## Orders resting on the book now (2)

| symbol | order | trigger | size | notional | risk | tape | to trigger | age |
|---|---|---|---|---|---|---|---|---|
| XRP/USD | buy_limit | 0.7641 | 6737.93 | $5,148 | $100.00 | 0.7685 | -0.57% | 0 min |
| XRP/USD | buy_stop | 0.77233678 | 5986.24 | $4,623 | $75.00 | 0.7685 | +0.50% | 0 min |

_Entries expire after 6 h (`pending_ttl_h`): a breakout trigger from 6 hours ago is not the same trade, it is just an old order._

## Positions (4)

| symbol | qty | entry | mark | P&L | stop | target | R held |
|---|---|---|---|---|---|---|---|
| ADA/USD | 31030.6 | 0.12197628 | 0.12787 | $182.89 | 0.11955931 | 0.12560172 | +2.44R |
| BTC/USD | 0.0544657 | 44523.44 | 45896.62 | $74.79 | 43432.588 | 50228.672 | +1.00R |
| DOGE/USD | 86264.9 | 0.04476 | 0.04872 | $341.61 | 0.04360078 | 0.04600305 | +3.42R |
| ETH/USD | 0.752377 | 1412.2012 | 1417.85 | $4.25 | 1312.5171 | 1561.7273 | +0.06R |

## Last 12 signals (1195 ever logged)

| time | symbol | skill | score | entry | stop | target | size | outcome |
|---|---|---|---|---|---|---|---|---|
| 12-07 01:10 | ADA/USD | C-H1-tweezer-bottom | 4/5 | 0.12931165 | 0.12637088 | 0.1337228 | $100.00 | not fired (guard/duplicate) |
| 12-07 01:10 | ADA/USD | S18-rsi2-long | 4/5 | 0.1277 | 0.12516022 | 0.13087473 | $100.00 | not fired (guard/duplicate) |
| 12-07 01:10 | DOGE/USD | S13-ichimoku-long | 3/5 | 0.04879492 | 0.04660515 | 0.05063889 | $75.00 | not fired (guard/duplicate) |
| 12-07 01:10 | DOGE/USD | S18-rsi2-long | 3/5 | 0.04866 | 0.04758061 | 0.05000924 | $75.00 | not fired (guard/duplicate) |
| 12-07 01:10 | XRP/USD | C-H1-tweezer-bottom | 3/5 | 0.77233678 | 0.75980805 | 0.79112987 | $75.00 | order placed |
| 12-07 01:10 | XRP/USD | S21-pivot-S1-short | 4/5 | 0.76892989 | 0.83273333 | 0.64503333 | $100.00 | paper-graded (spot cannot short) |
| 12-07 01:10 | XRP/USD | S18-rsi2-long | 4/5 | 0.7641 | 0.74925864 | 0.7826517 | $100.00 | order placed |
| 12-07 01:10 | ETH/USD | C-M15-three-outside-up | 3/5 | 1440.0893 | 1423.5918 | 1464.8356 | $75.00 | not fired (guard/duplicate) |
| 12-07 01:10 | ETH/USD | C-M15-tweezer-bottom | 3/5 | 1440.0893 | 1423.5918 | 1464.8356 | $75.00 | not fired (guard/duplicate) |
| 12-07 01:10 | ETH/USD | C-M15-bull-engulfing | 3/5 | 1440.0893 | 1423.5918 | 1464.8356 | $75.00 | not fired (guard/duplicate) |
| 12-07 01:10 | BTC/USD | S13-ichimoku-long | 3/5 | 46031.794 | 44645.611 | 47797.449 | $75.00 | not fired (guard/duplicate) |
| 12-07 01:10 | BTC/USD | S18-rsi2-long | 4/5 | 45902.6 | 44869.046 | 47194.543 | $100.00 | not fired (guard/duplicate) |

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
