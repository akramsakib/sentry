# Sentry — live status

_Written by the bot at the end of every cycle. Never edited by hand — if it disagrees with `journal.md`, the journal is right._

**2026-11-29 10:56 UTC** · venue `shadow-ledger(okx-no-key)` → shadow book (paper) · cash $-88,187.93 · equity $93,448.01

_Venue cost: 0.02 % maker / 0.05 % taker per side · **$470.75 paid on this book to date** · every graded R is net of it · live orders refused when the fee costs more than 0.25R of the trade's own risk_

## Orders resting on the book now (3)

| symbol | order | trigger | size | notional | risk | tape | to trigger | age |
|---|---|---|---|---|---|---|---|---|
| BTC/USD | buy_limit | 58398.2 | 0.230153 | $13,441 | $75.00 | 58359.4 | +0.07% | 0 min |
| ETH/USD | buy_limit | 1610.96 | 14.5019 | $23,362 | $97.97 | 1611.41 | -0.03% | 0 min |
| ETH/USD | buy_limit | 1610.96 | 6.66135 | $10,731 | $75.00 | 1611.41 | -0.03% | 0 min |

_Entries expire after 6 h (`pending_ttl_h`): a breakout trigger from 6 hours ago is not the same trade, it is just an old order._

## Positions (3)

| symbol | qty | entry | mark | P&L | stop | target | R held |
|---|---|---|---|---|---|---|---|
| DOGE/USD | 292204 | 0.05629 | 0.05555 | $-216.23 | 0.05612059 | 0.056744 | -2.88R |
| SOL/USD | 89.9789 | 70.29 | 69.38 | $-81.88 | 69.188628 | 71.689215 | -0.82R |
| XRP/USD | 5578.33 | 0.9326 | 0.9164 | $-90.37 | 0.92035512 | 0.95060611 | -1.20R |

## Last 12 signals (967 ever logged)

| time | symbol | skill | score | entry | stop | target | size | outcome |
|---|---|---|---|---|---|---|---|---|
| 11-29 10:56 | AVAX/USD | S11-dc55-short | 4/5 | 6.3982023 | 6.4317862 | 6.2974507 | $100.00 | paper-graded (spot cannot short) |
| 11-29 10:56 | AVAX/USD | S11-dc20-short | 4/5 | 6.3982023 | 6.4317862 | 6.2974507 | $100.00 | paper-graded (spot cannot short) |
| 11-29 10:56 | LTC/USD | S13-ichimoku-short | 4/5 | 42.800302 | 43.644396 | 42.121099 | $100.00 | paper-graded (spot cannot short) |
| 11-29 10:56 | LTC/USD | S11-dc20-short | 4/5 | 43.296868 | 43.528791 | 42.601099 | $100.00 | paper-graded (spot cannot short) |
| 11-29 10:56 | LINK/USD | C-H1-three-outside-down | 4/5 | 9.0775529 | 9.2971177 | 8.7482058 | $100.00 | paper-graded (spot cannot short) |
| 11-29 10:56 | ADA/USD | S21-pivot-S1-short | 4/5 | 0.14088302 | 0.1454 | 0.1322 | $100.00 | paper-graded (spot cannot short) |
| 11-29 10:56 | ADA/USD | S13-ichimoku-short | 4/5 | 0.13992453 | 0.14400095 | 0.13752638 | $100.00 | paper-graded (spot cannot short) |
| 11-29 10:56 | ADA/USD | S11-dc55-short | 4/5 | 0.14268302 | 0.1435019 | 0.14022638 | $100.00 | paper-graded (spot cannot short) |
| 11-29 10:56 | ADA/USD | S11-dc20-short | 4/5 | 0.14268302 | 0.1435019 | 0.14022638 | $100.00 | paper-graded (spot cannot short) |
| 11-29 10:56 | DOGE/USD | S11-dc55-short | 4/5 | 0.05610756 | 0.05640466 | 0.05521625 | $100.00 | not fired (guard/duplicate) |
| 11-29 10:56 | DOGE/USD | S11-dc20-short | 4/5 | 0.05610756 | 0.05640466 | 0.05521625 | $100.00 | not fired (guard/duplicate) |
| 11-29 10:56 | DOGE/USD | S4-band-fade-long | 3/5 | 0.05594062 | 0.05524534 | 0.056397 | $75.00 | not fired (guard/duplicate) |

## Accuracy so far

17 graded outcomes (5 win / 11 loss / 1 scratch) · win rate 31% · avg -0.52R · sizing today: score 3 -> $75.00 · score 4 -> $100.00 · score 5 -> $125.00

_Risk per trade is this bot's own decision: it scales with the accuracy it has demonstrated on its own fills, bounded by `min_risk`/`max_risk`, then by `live_max_risk` on a live venue._

## This cycle: 3 new order(s), 10 symbols scanned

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
