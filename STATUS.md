# Sentry — live status

_Written by the bot at the end of every cycle. Never edited by hand — if it disagrees with `journal.md`, the journal is right._

**2026-12-31 16:45 UTC** · venue `shadow-ledger(okx-no-key)` → shadow book (paper) · cash $-193,853.72 · equity $69,714.66

_Venue cost: 0.02 % maker / 0.05 % taker per side · **$1,083.81 paid on this book to date** · every graded R is net of it · live orders refused when the fee costs more than 0.25R of the trade's own risk_

## Orders resting on the book now (2)

| symbol | order | trigger | size | notional | risk | tape | to trigger | age |
|---|---|---|---|---|---|---|---|---|
| ETH/USD | buy_stop | 1585.48 | 3.22096 | $5,107 | $100.00 | 1585.48 | +0.00% | 0 min |
| LINK/USD | buy_limit | 7.388 | 1717.62 | $12,690 | $100.00 | 7.388 | +0.00% | 0 min |

_Entries expire after 6 h (`pending_ttl_h`): a breakout trigger from 6 hours ago is not the same trade, it is just an old order._

## Positions (4)

| symbol | qty | entry | mark | P&L | stop | target | R held |
|---|---|---|---|---|---|---|---|
| BTC/USD | 0.0148865 | 48624 | 49093.34 | $6.99 | 45265.244 | 49965.24 | +0.14R |
| DOGE/USD | 96239 | 0.04600266 | 0.04608 | $7.44 | 0.04522335 | 0.04717162 | +0.10R |
| SOL/USD | 13.6935 | 61.578792 | 59.24 | $-32.03 | 57.927416 | 63.202283 | -0.64R |
| XRP/USD | 8860.89 | 0.74586119 | 0.7343 | $-102.44 | 0.73739703 | 0.75855742 | -1.37R |

## Last 12 signals (2371 ever logged)

| time | symbol | skill | score | entry | stop | target | size | outcome |
|---|---|---|---|---|---|---|---|---|
| 12-31 16:45 | AVAX/USD | C-H1-three-inside-down | 5/5 | 5.5655323 | 5.7421692 | 5.3005769 | $125.00 | paper-graded (spot cannot short) |
| 12-31 16:45 | AVAX/USD | C-H1-tweezer-top | 5/5 | 5.5655323 | 5.7421692 | 5.3005769 | $125.00 | paper-graded (spot cannot short) |
| 12-31 16:45 | AVAX/USD | S21-pivot-S1-short | 4/5 | 5.485199 | 5.5853333 | 5.3043333 | $100.00 | paper-graded (spot cannot short) |
| 12-31 16:45 | LTC/USD | C-H1-three-inside-down | 5/5 | 40.827034 | 41.817415 | 39.341463 | $125.00 | paper-graded (spot cannot short) |
| 12-31 16:45 | LTC/USD | C-H1-tweezer-top | 5/5 | 40.827034 | 41.817415 | 39.341463 | $125.00 | paper-graded (spot cannot short) |
| 12-31 16:45 | LTC/USD | C-H1-bear-engulfing | 5/5 | 40.827034 | 41.817415 | 39.341463 | $125.00 | paper-graded (spot cannot short) |
| 12-31 16:45 | LTC/USD | S16-inside-short | 4/5 | 40.107034 | 40.557415 | 39.505512 | $100.00 | paper-graded (spot cannot short) |
| 12-31 16:45 | LINK/USD | C-M15-three-crows | 4/5 | 7.3462967 | 7.4622583 | 7.1723541 | $100.00 | paper-graded (spot cannot short) |
| 12-31 16:45 | LINK/USD | C-H1-evening-star | 5/5 | 7.6032967 | 7.8192584 | 7.2793541 | $125.00 | paper-graded (spot cannot short) |
| 12-31 16:45 | LINK/USD | S4-band-fade-long | 4/5 | 7.4165598 | 7.32978 | 7.6994 | $100.00 | order placed |
| 12-31 16:45 | ADA/USD | C-M15-three-crows | 4/5 | 0.12433396 | 0.1258151 | 0.12211225 | $100.00 | paper-graded (spot cannot short) |
| 12-31 16:45 | ADA/USD | C-H1-three-inside-down | 5/5 | 0.12783396 | 0.1316151 | 0.12216225 | $125.00 | paper-graded (spot cannot short) |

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
