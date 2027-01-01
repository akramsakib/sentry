# Sentry — live status

_Written by the bot at the end of every cycle. Never edited by hand — if it disagrees with `journal.md`, the journal is right._

**2027-01-01 10:38 UTC** · venue `shadow-ledger(okx-no-key)` → shadow book (paper) · cash $-195,753.55 · equity $74,347.74

_Venue cost: 0.02 % maker / 0.05 % taker per side · **$1,106.82 paid on this book to date** · every graded R is net of it · live orders refused when the fee costs more than 0.25R of the trade's own risk_

## Orders resting on the book now (2)

| symbol | order | trigger | size | notional | risk | tape | to trigger | age |
|---|---|---|---|---|---|---|---|---|
| AVAX/USD | buy_stop | 5.59 | 3045.6 | $17,025 | $100.00 | 5.575 | +0.27% | 0 min |
| LTC/USD | buy_stop | 39.88 | 186.697 | $7,445 | $75.00 | 39.84 | +0.10% | 0 min |

_Entries expire after 6 h (`pending_ttl_h`): a breakout trigger from 6 hours ago is not the same trade, it is just an old order._

## Positions (4)

| symbol | qty | entry | mark | P&L | stop | target | R held |
|---|---|---|---|---|---|---|---|
| BTC/USD | 0.0148865 | 48624 | 49438.81 | $12.13 | 45265.244 | 49965.24 | +0.24R |
| DOGE/USD | 96239 | 0.04600266 | 0.04653 | $50.75 | 0.04522335 | 0.04717162 | +0.68R |
| ETH/USD | 3.22096 | 1585.48 | 1613.01 | $88.67 | 1554.4333 | 1623.6833 | +0.89R |
| SOL/USD | 13.6935 | 61.578792 | 60.66 | $-12.58 | 57.927416 | 63.202283 | -0.25R |

## Last 12 signals (2426 ever logged)

| time | symbol | skill | score | entry | stop | target | size | outcome |
|---|---|---|---|---|---|---|---|---|
| 01-01 10:38 | AVAX/USD | C-M15-marubozu | 4/5 | 5.5843337 | 5.5571657 | 5.6250858 | $100.00 | order placed |
| 01-01 10:38 | AVAX/USD | S4-band-fade-short | 3/5 | 5.579797 | 5.6160023 | 5.51215 | $75.00 | paper-graded (spot cannot short) |
| 01-01 10:38 | LTC/USD | C-H1-tweezer-bottom | 3/5 | 39.812688 | 39.478279 | 40.314302 | $75.00 | order placed |
| 01-01 10:38 | ADA/USD | S23-upthrust-short | 4/5 | 0.1251735 | 0.12631624 | 0.12347162 | $100.00 | paper-graded (spot cannot short) |
| 01-01 10:38 | ADA/USD | S4-band-fade-short | 3/5 | 0.12724771 | 0.12845898 | 0.12463 | $75.00 | paper-graded (spot cannot short) |
| 01-01 10:38 | DOGE/USD | C-M15-three-outside-up | 4/5 | 0.04658778 | 0.04635555 | 0.04693612 | $100.00 | not fired (guard/duplicate) |
| 01-01 10:38 | DOGE/USD | C-M15-marubozu | 4/5 | 0.04658778 | 0.04635555 | 0.04693612 | $100.00 | not fired (guard/duplicate) |
| 01-01 10:38 | SOL/USD | C-M15-shooting-star | 4/5 | 60.577294 | 60.921765 | 60.060588 | $100.00 | not fired (guard/duplicate) |
| 01-01 10:38 | SOL/USD | S21-pivot-R1-long | 3/5 | 60.586039 | 59.516667 | 62.566667 | $75.00 | not fired (guard/duplicate) |
| 01-01 10:38 | SOL/USD | S10-ma-cross-long | 3/5 | 60.765412 | 60.027528 | 61.924943 | $75.00 | not fired (guard/duplicate) |
| 01-01 10:38 | XRP/USD | S4-band-fade-short | 3/5 | 0.74811583 | 0.75076919 | 0.740975 | $75.00 | paper-graded (spot cannot short) |
| 01-01 10:38 | ETH/USD | C-H1-bull-harami | 3/5 | 1605.218 | 1596.4451 | 1618.3773 | $75.00 | not fired (guard/duplicate) |

## Accuracy so far

42 graded outcomes (20 win / 20 loss / 2 scratch) · win rate 50% · avg +0.51R · sizing today: score 3 -> $75.00 · score 4 -> $100.00 · score 5 -> $125.00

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
