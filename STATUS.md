# Sentry — live status

_Written by the bot at the end of every cycle. Never edited by hand — if it disagrees with `journal.md`, the journal is right._

**2026-11-29 19:01 UTC** · venue `shadow-ledger(okx-no-key)` → shadow book (paper) · cash $-58,684.30 · equity $99,021.74

_Venue cost: 0.02 % maker / 0.05 % taker per side · **$470.75 paid on this book to date** · every graded R is net of it · live orders refused when the fee costs more than 0.25R of the trade's own risk_

## Orders resting on the book now (4)

| symbol | order | trigger | size | notional | risk | tape | to trigger | age |
|---|---|---|---|---|---|---|---|---|
| DOGE/USD | buy_stop | 0.05832559 | 43183.6 | $2,519 | $75.00 | 0.05824 | +0.15% | 0 min |
| LINK/USD | buy_stop | 9.3156565 | 765.724 | $7,133 | $100.00 | 9.297 | +0.20% | 0 min |
| LINK/USD | buy_stop | 9.3109924 | 617.371 | $5,748 | $100.00 | 9.297 | +0.15% | 0 min |
| LTC/USD | buy_stop | 44.31567 | 188.791 | $8,366 | $100.00 | 44.24 | +0.17% | 0 min |

_Entries expire after 6 h (`pending_ttl_h`): a breakout trigger from 6 hours ago is not the same trade, it is just an old order._

## Positions (2)

| symbol | qty | entry | mark | P&L | stop | target | R held |
|---|---|---|---|---|---|---|---|
| SOL/USD | 89.9789 | 70.29 | 72.5 | $198.85 | 69.188628 | 71.689215 | +1.99R |
| XRP/USD | 5578.33 | 0.9326 | 0.949 | $91.48 | 0.92035512 | 0.95060611 | +1.22R |

## Last 12 signals (989 ever logged)

| time | symbol | skill | score | entry | stop | target | size | outcome |
|---|---|---|---|---|---|---|---|---|
| 11-29 19:01 | AVAX/USD | C-M15-bear-harami | 4/5 | 6.4980581 | 6.5608547 | 6.4038632 | $100.00 | paper-graded (spot cannot short) |
| 11-29 19:01 | AVAX/USD | C-H1-tweezer-top | 4/5 | 6.4420581 | 6.5258547 | 6.3163632 | $100.00 | paper-graded (spot cannot short) |
| 11-29 19:01 | AVAX/USD | C-H1-bear-engulfing | 4/5 | 6.4420581 | 6.5258547 | 6.3163632 | $100.00 | paper-graded (spot cannot short) |
| 11-29 19:01 | BCH/USD | C-M15-bear-harami | 5/5 | 212.11012 | 214.55469 | 208.44327 | $125.00 | paper-graded (spot cannot short) |
| 11-29 19:01 | BCH/USD | C-H1-bear-harami | 3/5 | 210.07012 | 212.77469 | 206.01327 | $75.00 | paper-graded (spot cannot short) |
| 11-29 19:01 | BCH/USD | C-H1-tweezer-top | 3/5 | 210.07012 | 212.77469 | 206.01327 | $75.00 | paper-graded (spot cannot short) |
| 11-29 19:01 | LTC/USD | C-M15-bear-harami | 4/5 | 44.182165 | 44.604587 | 43.548533 | $100.00 | paper-graded (spot cannot short) |
| 11-29 19:01 | LTC/USD | S10-ma-cross-long | 4/5 | 44.31567 | 43.785983 | 45.148035 | $100.00 | order placed |
| 11-29 19:01 | LINK/USD | C-M15-bear-harami | 4/5 | 9.2576718 | 9.3613206 | 9.1021985 | $100.00 | paper-graded (spot cannot short) |
| 11-29 19:01 | LINK/USD | S13-ichimoku-long | 4/5 | 9.3109924 | 9.1490153 | 9.5022214 | $100.00 | order placed |
| 11-29 19:01 | LINK/USD | S10-ma-cross-long | 4/5 | 9.3156565 | 9.1850611 | 9.5208779 | $100.00 | order placed |
| 11-29 19:01 | ADA/USD | C-M15-bear-harami | 5/5 | 0.14595628 | 0.1475593 | 0.14355175 | $125.00 | paper-graded (spot cannot short) |

## Accuracy so far

18 graded outcomes (5 win / 12 loss / 1 scratch) · win rate 29% · avg -0.66R · sizing today: score 3 -> $75.00 · score 4 -> $100.00 · score 5 -> $125.00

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
