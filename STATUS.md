# Sentry — live status

_Written by the bot at the end of every cycle. Never edited by hand — if it disagrees with `journal.md`, the journal is right._

**2026-12-29 11:36 UTC** · venue `shadow-ledger(okx-no-key)` → shadow book (paper) · cash $-131,510.03 · equity $70,139.10

_Venue cost: 0.02 % maker / 0.05 % taker per side · **$1,029.71 paid on this book to date** · every graded R is net of it · live orders refused when the fee costs more than 0.25R of the trade's own risk_

## Orders resting on the book now (1)

| symbol | order | trigger | size | notional | risk | tape | to trigger | age |
|---|---|---|---|---|---|---|---|---|
| LTC/USD | buy_stop | 39.78 | 136.615 | $5,435 | $50.00 | 39.76 | +0.05% | 0 min |

_Entries expire after 6 h (`pending_ttl_h`): a breakout trigger from 6 hours ago is not the same trade, it is just an old order._

## Positions (2)

| symbol | qty | entry | mark | P&L | stop | target | R held |
|---|---|---|---|---|---|---|---|
| BTC/USD | 0.0148865 | 48624 | 48252.43 | $-5.53 | 45265.244 | 49965.24 | -0.11R |
| SOL/USD | 13.6935 | 61.578792 | 59.45 | $-29.15 | 57.927416 | 63.202283 | -0.58R |

## Last 12 signals (2206 ever logged)

| time | symbol | skill | score | entry | stop | target | size | outcome |
|---|---|---|---|---|---|---|---|---|
| 12-29 11:36 | AVAX/USD | S21-pivot-S1-short | 4/5 | 5.612582 | 5.782 | 5.287 | $50.00 | paper-graded (spot cannot short) |
| 12-29 11:36 | AVAX/USD | S18-rsi2-short | 4/5 | 5.585 | 5.6380162 | 5.5187298 | $50.00 | paper-graded (spot cannot short) |
| 12-29 11:36 | BCH/USD | C-M15-tweezer-top | 3/5 | 180.91792 | 182.02021 | 179.26447 | $50.00 | paper-graded (spot cannot short) |
| 12-29 11:36 | BCH/USD | C-M15-bear-engulfing | 3/5 | 180.91792 | 182.02021 | 179.26447 | $50.00 | paper-graded (spot cannot short) |
| 12-29 11:36 | BCH/USD | C-H1-three-outside-down | 4/5 | 182.53792 | 185.37021 | 178.28947 | $50.00 | paper-graded (spot cannot short) |
| 12-29 11:36 | BCH/USD | C-H1-marubozu | 4/5 | 182.53792 | 185.37021 | 178.28947 | $50.00 | paper-graded (spot cannot short) |
| 12-29 11:36 | BCH/USD | S18-rsi2-short | 4/5 | 181.99 | 184.05501 | 179.40874 | $50.00 | paper-graded (spot cannot short) |
| 12-29 11:36 | LTC/USD | C-M15-homing-pigeon | 3/5 | 39.648397 | 39.414007 | 39.999983 | $50.00 | order placed |
| 12-29 11:36 | LTC/USD | S18-rsi2-short | 4/5 | 39.78 | 40.240767 | 39.204042 | $50.00 | paper-graded (spot cannot short) |
| 12-29 11:36 | LINK/USD | C-H1-bear-harami | 4/5 | 7.5749351 | 7.6631622 | 7.4425946 | $50.00 | paper-graded (spot cannot short) |
| 12-29 11:36 | ADA/USD | C-H1-bear-harami | 3/5 | 0.12318193 | 0.12429519 | 0.12151203 | $50.00 | paper-graded (spot cannot short) |
| 12-29 11:36 | ADA/USD | S18-rsi2-short | 4/5 | 0.1234 | 0.12481689 | 0.12162888 | $50.00 | paper-graded (spot cannot short) |

## Accuracy so far

40 graded outcomes (19 win / 19 loss / 2 scratch) · win rate 50% · avg +0.49R · sizing today: score 3 -> $50.00 · score 4 -> $50.00 · score 5 -> $62.00

_Risk per trade is this bot's own decision: it scales with the accuracy it has demonstrated on its own fills, bounded by `min_risk`/`max_risk`, then by `live_max_risk` on a live venue._

## This cycle: 1 new order(s), 10 symbols scanned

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
