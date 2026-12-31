# Sentry — live status

_Written by the bot at the end of every cycle. Never edited by hand — if it disagrees with `journal.md`, the journal is right._

**2026-12-31 08:39 UTC** · venue `shadow-ledger(okx-no-key)` → shadow book (paper) · cash $-202,174.19 · equity $79,915.70

_Venue cost: 0.02 % maker / 0.05 % taker per side · **$1,076.40 paid on this book to date** · every graded R is net of it · live orders refused when the fee costs more than 0.25R of the trade's own risk_

## Orders resting on the book now (2)

| symbol | order | trigger | size | notional | risk | tape | to trigger | age |
|---|---|---|---|---|---|---|---|---|
| LINK/USD | buy_stop | 7.7433979 | 740.772 | $5,736 | $112.00 | 7.736 | +0.10% | 0 min |
| LTC/USD | buy_stop | 41.689597 | 76.2532 | $3,179 | $112.00 | 41.6 | +0.22% | 0 min |

_Entries expire after 6 h (`pending_ttl_h`): a breakout trigger from 6 hours ago is not the same trade, it is just an old order._

## Positions (4)

| symbol | qty | entry | mark | P&L | stop | target | R held |
|---|---|---|---|---|---|---|---|
| BTC/USD | 0.0148865 | 48624 | 51037.59 | $35.93 | 45265.244 | 49965.24 | +0.72R |
| DOGE/USD | 96239 | 0.04600266 | 0.04808 | $199.92 | 0.04522335 | 0.04717162 | +2.67R |
| SOL/USD | 13.6935 | 61.578792 | 60.85 | $-9.98 | 57.927416 | 63.202283 | -0.20R |
| XRP/USD | 8860.89 | 0.74586119 | 0.7631 | $152.75 | 0.73739703 | 0.75855742 | +2.04R |

## Last 12 signals (2347 ever logged)

| time | symbol | skill | score | entry | stop | target | size | outcome |
|---|---|---|---|---|---|---|---|---|
| 12-31 08:39 | AVAX/USD | C-H1-evening-star | 4/5 | 5.7252621 | 5.7733449 | 5.6531379 | $150.00 | paper-graded (spot cannot short) |
| 12-31 08:39 | BCH/USD | C-M15-evening-star | 4/5 | 191.17761 | 193.38599 | 187.86503 | $150.00 | paper-graded (spot cannot short) |
| 12-31 08:39 | BCH/USD | C-H1-bear-harami | 3/5 | 190.85761 | 192.76599 | 187.99503 | $112.00 | paper-graded (spot cannot short) |
| 12-31 08:39 | BCH/USD | C-H1-shooting-star | 3/5 | 190.85761 | 192.76599 | 187.99503 | $112.00 | paper-graded (spot cannot short) |
| 12-31 08:39 | LTC/USD | C-M15-evening-star | 3/5 | 41.370269 | 41.689328 | 40.89168 | $112.00 | paper-graded (spot cannot short) |
| 12-31 08:39 | LTC/USD | S23-upthrust-short | 4/5 | 41.230269 | 41.769328 | 40.407505 | $150.00 | paper-graded (spot cannot short) |
| 12-31 08:39 | LTC/USD | S22-rsi-bear-div | 4/5 | 41.370269 | 41.769328 | 40.77168 | $150.00 | paper-graded (spot cannot short) |
| 12-31 08:39 | LTC/USD | S13-ichimoku-long | 3/5 | 41.689597 | 40.220806 | 42.504086 | $112.00 | order placed |
| 12-31 08:39 | LINK/USD | C-H1-three-outside-down | 4/5 | 7.7560681 | 7.8603298 | 7.5996755 | $150.00 | paper-graded (spot cannot short) |
| 12-31 08:39 | LINK/USD | C-H1-tweezer-top | 4/5 | 7.7560681 | 7.8603298 | 7.5996755 | $150.00 | paper-graded (spot cannot short) |
| 12-31 08:39 | LINK/USD | S13-ichimoku-long | 3/5 | 7.7433979 | 7.5922042 | 7.9265022 | $112.00 | order placed |
| 12-31 08:39 | ADA/USD | S22-rsi-bear-div | 4/5 | 0.12904675 | 0.13068313 | 0.12659217 | $150.00 | paper-graded (spot cannot short) |

## Accuracy so far

41 graded outcomes (20 win / 19 loss / 2 scratch) · win rate 51% · avg +0.54R · sizing today: score 3 -> $75.00 · score 4 -> $100.00 · score 5 -> $125.00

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
