# Sentry — live status

_Written by the bot at the end of every cycle. Never edited by hand — if it disagrees with `journal.md`, the journal is right._

**2026-12-31 22:18 UTC** · venue `shadow-ledger(okx-no-key)` → shadow book (paper) · cash $-192,459.74 · equity $72,063.12

_Venue cost: 0.02 % maker / 0.05 % taker per side · **$1,089.65 paid on this book to date** · every graded R is net of it · live orders refused when the fee costs more than 0.25R of the trade's own risk_

## Orders resting on the book now (1)

| symbol | order | trigger | size | notional | risk | tape | to trigger | age |
|---|---|---|---|---|---|---|---|---|
| LINK/USD | buy_limit | 7.388 | 1717.62 | $12,690 | $100.00 | 7.462 | -0.99% | 333 min |

_Entries expire after 6 h (`pending_ttl_h`): a breakout trigger from 6 hours ago is not the same trade, it is just an old order._

## Positions (5)

| symbol | qty | entry | mark | P&L | stop | target | R held |
|---|---|---|---|---|---|---|---|
| BTC/USD | 0.0148865 | 48624 | 49525.07 | $13.41 | 45265.244 | 49965.24 | +0.27R |
| DOGE/USD | 96239 | 0.04600266 | 0.04627 | $25.73 | 0.04522335 | 0.04717162 | +0.34R |
| ETH/USD | 3.22096 | 1585.48 | 1603.25 | $57.24 | 1554.4333 | 1623.6833 | +0.57R |
| SOL/USD | 13.6935 | 61.578792 | 60.19 | $-19.02 | 57.927416 | 63.202283 | -0.38R |
| XRP/USD | 8860.89 | 0.74586119 | 0.7421 | $-33.33 | 0.73739703 | 0.75855742 | -0.44R |

## Last 12 signals (2389 ever logged)

| time | symbol | skill | score | entry | stop | target | size | outcome |
|---|---|---|---|---|---|---|---|---|
| 12-31 22:18 | AVAX/USD | S13-ichimoku-short | 4/5 | 5.5431481 | 5.6612039 | 5.4221715 | $100.00 | paper-graded (spot cannot short) |
| 12-31 22:18 | AVAX/USD | S18-rsi2-short | 4/5 | 5.552 | 5.6228156 | 5.4634805 | $100.00 | paper-graded (spot cannot short) |
| 12-31 22:18 | BCH/USD | C-M15-bear-engulfing | 4/5 | 184.21235 | 185.74414 | 181.91466 | $100.00 | paper-graded (spot cannot short) |
| 12-31 22:18 | BCH/USD | S13-ichimoku-short | 3/5 | 184.50352 | 187.23296 | 180.45161 | $75.00 | paper-graded (spot cannot short) |
| 12-31 22:18 | LTC/USD | S11-dc20-short | 4/5 | 39.689803 | 39.971179 | 38.845675 | $100.00 | paper-graded (spot cannot short) |
| 12-31 22:18 | LTC/USD | S18-rsi2-short | 3/5 | 40.15 | 40.632359 | 39.547051 | $75.00 | paper-graded (spot cannot short) |
| 12-31 22:18 | ADA/USD | C-M15-evening-star | 3/5 | 0.12344402 | 0.12448995 | 0.12187511 | $75.00 | paper-graded (spot cannot short) |
| 12-31 22:18 | ADA/USD | C-H1-tweezer-top | 4/5 | 0.12294402 | 0.12458995 | 0.12047511 | $100.00 | paper-graded (spot cannot short) |
| 12-31 22:18 | ADA/USD | S18-rsi2-short | 3/5 | 0.1244 | 0.12627178 | 0.12206027 | $75.00 | paper-graded (spot cannot short) |
| 12-31 22:18 | DOGE/USD | S23-spring-long | 3/5 | 0.04608721 | 0.04562198 | 0.04678436 | $75.00 | not fired (guard/duplicate) |
| 12-31 22:18 | DOGE/USD | S18-rsi2-short | 3/5 | 0.04628 | 0.04684649 | 0.04557189 | $75.00 | not fired (guard/duplicate) |
| 12-31 22:18 | SOL/USD | S18-rsi2-short | 4/5 | 60.2 | 61.045962 | 59.142547 | $100.00 | not fired (guard/duplicate) |

## Accuracy so far

41 graded outcomes (20 win / 19 loss / 2 scratch) · win rate 51% · avg +0.54R · sizing today: score 3 -> $75.00 · score 4 -> $100.00 · score 5 -> $125.00

_Risk per trade is this bot's own decision: it scales with the accuracy it has demonstrated on its own fills, bounded by `min_risk`/`max_risk`, then by `live_max_risk` on a live venue._

## This cycle: 0 new order(s), 10 symbols scanned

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
