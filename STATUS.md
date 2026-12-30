# Sentry — live status

_Written by the bot at the end of every cycle. Never edited by hand — if it disagrees with `journal.md`, the journal is right._

**2026-12-30 21:15 UTC** · venue `shadow-ledger(okx-no-key)` → shadow book (paper) · cash $-171,891.42 · equity $67,632.15

_Venue cost: 0.02 % maker / 0.05 % taker per side · **$1,061.26 paid on this book to date** · every graded R is net of it · live orders refused when the fee costs more than 0.25R of the trade's own risk_

## Orders resting on the book now (4)

| symbol | order | trigger | size | notional | risk | tape | to trigger | age |
|---|---|---|---|---|---|---|---|---|
| DOGE/USD | buy_stop | 0.04600266 | 96239 | $4,427 | $75.00 | 0.04567 | +0.73% | 0 min |
| DOGE/USD | buy_stop | 0.04600266 | 96239 | $4,427 | $75.00 | 0.04567 | +0.73% | 0 min |
| XRP/USD | buy_stop | 0.74586119 | 8860.89 | $6,609 | $75.00 | 0.7417 | +0.56% | 0 min |
| XRP/USD | buy_stop | 0.74586119 | 8860.89 | $6,609 | $75.00 | 0.7417 | +0.56% | 0 min |

_Entries expire after 6 h (`pending_ttl_h`): a breakout trigger from 6 hours ago is not the same trade, it is just an old order._

## Positions (2)

| symbol | qty | entry | mark | P&L | stop | target | R held |
|---|---|---|---|---|---|---|---|
| BTC/USD | 0.0148865 | 48624 | 48364.91 | $-3.86 | 45265.244 | 49965.24 | -0.08R |
| SOL/USD | 13.6935 | 61.578792 | 58.85 | $-37.37 | 57.927416 | 63.202283 | -0.75R |

## Last 12 signals (2297 ever logged)

| time | symbol | skill | score | entry | stop | target | size | outcome |
|---|---|---|---|---|---|---|---|---|
| 12-30 21:15 | AVAX/USD | C-M15-three-inside-down | 5/5 | 5.4763146 | 5.5187135 | 5.4127164 | $125.00 | paper-graded (spot cannot short) |
| 12-30 21:15 | BCH/USD | C-M15-tweezer-top | 3/5 | 179.3431 | 180.78724 | 177.1769 | $75.00 | paper-graded (spot cannot short) |
| 12-30 21:15 | LINK/USD | C-M15-tweezer-top | 4/5 | 7.3574863 | 7.4277842 | 7.2520394 | $100.00 | paper-graded (spot cannot short) |
| 12-30 21:15 | LINK/USD | C-M15-bear-engulfing | 4/5 | 7.3574863 | 7.4277842 | 7.2520394 | $100.00 | paper-graded (spot cannot short) |
| 12-30 21:15 | ADA/USD | C-M15-tweezer-top | 5/5 | 0.12207798 | 0.12320505 | 0.12038737 | $125.00 | paper-graded (spot cannot short) |
| 12-30 21:15 | ADA/USD | S10-ma-cross-short | 4/5 | 0.12245596 | 0.12416425 | 0.1197715 | $100.00 | paper-graded (spot cannot short) |
| 12-30 21:15 | DOGE/USD | C-M15-three-inside-down | 5/5 | 0.04553734 | 0.04591665 | 0.04496838 | $125.00 | paper-graded (spot cannot short) |
| 12-30 21:15 | DOGE/USD | C-M15-evening-star | 5/5 | 0.04553734 | 0.04591665 | 0.04496838 | $125.00 | paper-graded (spot cannot short) |
| 12-30 21:15 | DOGE/USD | C-M15-marubozu | 5/5 | 0.04553734 | 0.04591665 | 0.04496838 | $125.00 | paper-graded (spot cannot short) |
| 12-30 21:15 | DOGE/USD | C-H1-bull-harami | 3/5 | 0.04600266 | 0.04522335 | 0.04717162 | $75.00 | order placed |
| 12-30 21:15 | DOGE/USD | S23-spring-long | 3/5 | 0.04600266 | 0.04522335 | 0.04720689 | $75.00 | order placed |
| 12-30 21:15 | DOGE/USD | S21-pivot-S1-short | 4/5 | 0.04598067 | 0.04764667 | 0.04277667 | $100.00 | paper-graded (spot cannot short) |

## Accuracy so far

41 graded outcomes (20 win / 19 loss / 2 scratch) · win rate 51% · avg +0.54R · sizing today: score 3 -> $112.00 · score 4 -> $150.00 · score 5 -> $188.00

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
