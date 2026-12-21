# Sentry — live status

_Written by the bot at the end of every cycle. Never edited by hand — if it disagrees with `journal.md`, the journal is right._

**2026-12-21 22:44 UTC** · venue `shadow-ledger(okx-no-key)` → shadow book (paper) · cash $-53,707.43 · equity $70,249.55

_Venue cost: 0.02 % maker / 0.05 % taker per side · **$851.34 paid on this book to date** · every graded R is net of it · live orders refused when the fee costs more than 0.25R of the trade's own risk_

## Orders resting on the book now (4)

| symbol | order | trigger | size | notional | risk | tape | to trigger | age |
|---|---|---|---|---|---|---|---|---|
| LTC/USD | buy_stop | 41.69 | 147.865 | $6,164 | $100.00 | 41.58 | +0.26% | 0 min |
| LTC/USD | buy_stop | 41.772517 | 386.383 | $16,140 | $100.00 | 41.58 | +0.46% | 0 min |
| SOL/USD | buy_stop | 58.11 | 58.881 | $3,422 | $100.00 | 57.74 | +0.64% | 0 min |
| XRP/USD | buy_stop | 0.7561 | 5120.49 | $3,872 | $75.00 | 0.7537 | +0.32% | 0 min |

_Entries expire after 6 h (`pending_ttl_h`): a breakout trigger from 6 hours ago is not the same trade, it is just an old order._

## Positions (2)

| symbol | qty | entry | mark | P&L | stop | target | R held |
|---|---|---|---|---|---|---|---|
| ADA/USD | 10526.3 | 0.1347 | 0.12608 | $-90.74 | 0.1252 | 0.151 | -0.91R |
| ETH/USD | 0.752377 | 1412.2012 | 1485.9 | $55.45 | 1312.5171 | 1561.7273 | +0.74R |

## Last 12 signals (1808 ever logged)

| time | symbol | skill | score | entry | stop | target | size | outcome |
|---|---|---|---|---|---|---|---|---|
| 12-21 22:44 | AVAX/USD | S18-rsi2-short | 3/5 | 5.762 | 5.8162207 | 5.6942241 | $75.00 | paper-graded (spot cannot short) |
| 12-21 22:44 | LTC/USD | C-M15-tweezer-bottom | 4/5 | 41.772517 | 41.513707 | 42.160733 | $100.00 | order placed |
| 12-21 22:44 | LTC/USD | S23-spring-long | 4/5 | 41.642517 | 41.013707 | 42.606097 | $100.00 | order placed |
| 12-21 22:44 | ADA/USD | C-M15-three-inside-up | 5/5 | 0.12541545 | 0.12431137 | 0.12707157 | $125.00 | not fired (guard/duplicate) |
| 12-21 22:44 | ADA/USD | C-M15-morning-star | 5/5 | 0.12541545 | 0.12431137 | 0.12707157 | $125.00 | not fired (guard/duplicate) |
| 12-21 22:44 | ADA/USD | S18-rsi2-short | 3/5 | 0.1261 | 0.12748541 | 0.12436823 | $75.00 | not fired (guard/duplicate) |
| 12-21 22:44 | DOGE/USD | S18-rsi2-short | 4/5 | 0.04787 | 0.04841349 | 0.04719064 | $100.00 | paper-graded (spot cannot short) |
| 12-21 22:44 | SOL/USD | C-H1-hammer/takuri | 4/5 | 57.285336 | 56.411659 | 58.595852 | $100.00 | order placed |
| 12-21 22:44 | XRP/USD | S23-spring-long | 3/5 | 0.75151881 | 0.74145297 | 0.76700534 | $75.00 | order placed |
| 12-21 22:44 | XRP/USD | S18-rsi2-short | 4/5 | 0.7561 | 0.76352573 | 0.74681784 | $100.00 | paper-graded (spot cannot short) |
| 12-21 22:44 | ETH/USD | S18-rsi2-short | 4/5 | 1489.71 | 1507.5493 | 1467.4108 | $100.00 | not fired (guard/duplicate) |
| 12-21 22:44 | BTC/USD | S24-fib-short | 4/5 | 44384.641 | 45336.938 | 43600.045 | $100.00 | paper-graded (spot cannot short) |

## Accuracy so far

31 graded outcomes (14 win / 15 loss / 2 scratch) · win rate 48% · avg -0.09R · sizing today: score 3 -> $75.00 · score 4 -> $100.00 · score 5 -> $125.00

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
