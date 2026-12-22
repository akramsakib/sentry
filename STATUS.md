# Sentry — live status

_Written by the bot at the end of every cycle. Never edited by hand — if it disagrees with `journal.md`, the journal is right._

**2026-12-22 17:44 UTC** · venue `shadow-ledger(okx-no-key)` → shadow book (paper) · cash $-68,532.42 · equity $67,873.30

_Venue cost: 0.02 % maker / 0.05 % taker per side · **$881.43 paid on this book to date** · every graded R is net of it · live orders refused when the fee costs more than 0.25R of the trade's own risk_

## Orders resting on the book now (4)

| symbol | order | trigger | size | notional | risk | tape | to trigger | age |
|---|---|---|---|---|---|---|---|---|
| AVAX/USD | buy_limit | 5.559 | 2589.07 | $14,393 | $75.00 | 5.545 | +0.25% | 0 min |
| AVAX/USD | buy_stop | 5.632828 | 1283.73 | $7,231 | $100.00 | 5.545 | +1.58% | 0 min |
| AVAX/USD | buy_stop | 5.579828 | 2895.98 | $16,159 | $75.00 | 5.545 | +0.63% | 0 min |
| DOGE/USD | buy_stop | 0.04780057 | 125471 | $5,998 | $100.00 | 0.04719 | +1.29% | 0 min |

_Entries expire after 6 h (`pending_ttl_h`): a breakout trigger from 6 hours ago is not the same trade, it is just an old order._

## Positions (2)

| symbol | qty | entry | mark | P&L | stop | target | R held |
|---|---|---|---|---|---|---|---|
| ETH/USD | 0.752377 | 1412.2012 | 1460.17 | $36.09 | 1312.5171 | 1561.7273 | +0.48R |
| LTC/USD | 386.383 | 41.772517 | 41.459 | $-121.14 | 41.513707 | 42.160733 | -1.21R |

## Last 12 signals (1845 ever logged)

| time | symbol | skill | score | entry | stop | target | size | outcome |
|---|---|---|---|---|---|---|---|---|
| 12-22 17:44 | AVAX/USD | C-M15-hammer/takuri | 3/5 | 5.579828 | 5.55393 | 5.6186749 | $75.00 | order placed |
| 12-22 17:43 | AVAX/USD | S23-spring-long | 4/5 | 5.632828 | 5.55493 | 5.7526367 | $100.00 | order placed |
| 12-22 17:43 | AVAX/USD | S4-band-fade-long | 3/5 | 5.5760363 | 5.5300321 | 5.6778 | $75.00 | order placed |
| 12-22 17:43 | BCH/USD | S13-ichimoku-short | 4/5 | 175.41695 | 179.03111 | 171.00187 | $100.00 | paper-graded (spot cannot short) |
| 12-22 17:43 | ADA/USD | C-M15-evening-star | 3/5 | 0.12246939 | 0.12322651 | 0.12133371 | $75.00 | paper-graded (spot cannot short) |
| 12-22 17:43 | ADA/USD | S13-ichimoku-short | 3/5 | 0.12240409 | 0.12509182 | 0.11972667 | $75.00 | paper-graded (spot cannot short) |
| 12-22 17:43 | DOGE/USD | C-H1-hammer/takuri | 4/5 | 0.04780057 | 0.04700357 | 0.04899609 | $100.00 | order placed |
| 12-22 17:43 | SOL/USD | S22-rsi-bear-div | 3/5 | 57.151566 | 57.906086 | 56.019786 | $75.00 | paper-graded (spot cannot short) |
| 12-22 17:43 | BTC/USD | S22-rsi-bear-div | 4/5 | 45111.581 | 45746.047 | 44159.882 | $100.00 | paper-graded (spot cannot short) |
| 12-22 10:44 | AVAX/USD | S18-rsi2-short | 4/5 | 5.706 | 5.7625136 | 5.6353581 | $100.00 | paper-graded (spot cannot short) |
| 12-22 10:44 | BCH/USD | C-H1-tweezer-bottom | 5/5 | 179.72795 | 174.96012 | 186.87969 | $125.00 | order placed |
| 12-22 10:44 | LTC/USD | C-H1-three-inside-up | 5/5 | 41.811906 | 41.055234 | 42.946915 | $125.00 | not fired (guard/duplicate) |

## Accuracy so far

32 graded outcomes (14 win / 16 loss / 2 scratch) · win rate 47% · avg -0.12R · sizing today: score 3 -> $50.00 · score 4 -> $50.00 · score 5 -> $62.00

_Risk per trade is this bot's own decision: it scales with the accuracy it has demonstrated on its own fills, bounded by `min_risk`/`max_risk`, then by `live_max_risk` on a live venue._

## This cycle: 4 new order(s), 10 symbols scanned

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
