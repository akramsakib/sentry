# Sentry — live status

_Written by the bot at the end of every cycle. Never edited by hand — if it disagrees with `journal.md`, the journal is right._

**2026-12-04 23:31 UTC** · venue `shadow-ledger(okx-no-key)` → shadow book (paper) · cash $-103,865.43 · equity $54,316.01

_Venue cost: 0.02 % maker / 0.05 % taker per side · **$537.72 paid on this book to date** · every graded R is net of it · live orders refused when the fee costs more than 0.25R of the trade's own risk_

## Orders resting on the book now (5)

| symbol | order | trigger | size | notional | risk | tape | to trigger | age |
|---|---|---|---|---|---|---|---|---|
| BTC/USD | buy_limit | 44809.6 | 0.0907763 | $4,068 | $75.00 | 44809.6 | +0.00% | 0 min |
| BTC/USD | buy_limit | 44809.6 | 0.0544658 | $2,441 | $75.00 | 44809.6 | +0.00% | 0 min |
| ETH/USD | buy_limit | 1412.43 | 3.15563 | $4,457 | $75.00 | 1412.43 | +0.00% | 0 min |
| ETH/USD | buy_limit | 1412.43 | 1.89338 | $2,674 | $75.00 | 1412.43 | +0.00% | 0 min |
| ETH/USD | buy_stop | 1412.2012 | 0.752377 | $1,063 | $75.00 | 1412.43 | -0.02% | 0 min |

_Entries expire after 6 h (`pending_ttl_h`): a breakout trigger from 6 hours ago is not the same trade, it is just an old order._

## Positions (1)

| symbol | qty | entry | mark | P&L | stop | target | R held |
|---|---|---|---|---|---|---|---|
| XRP/USD | 5578.33 | 0.9326 | 0.7141 | $-1,218.87 | 0.92035512 | 0.95060611 | -16.25R |

## Last 12 signals (1110 ever logged)

| time | symbol | skill | score | entry | stop | target | size | outcome |
|---|---|---|---|---|---|---|---|---|
| 12-04 23:31 | AVAX/USD | C-H1-three-inside-down | 5/5 | 5.7988387 | 6.0074032 | 5.4859919 | $125.00 | paper-graded (spot cannot short) |
| 12-04 23:31 | AVAX/USD | C-H1-tweezer-top | 5/5 | 5.7988387 | 6.0074032 | 5.4859919 | $125.00 | paper-graded (spot cannot short) |
| 12-04 23:31 | BCH/USD | C-H1-three-outside-down | 4/5 | 189.60531 | 196.23671 | 179.65822 | $100.00 | paper-graded (spot cannot short) |
| 12-04 23:31 | BCH/USD | C-H1-tweezer-top | 4/5 | 189.60531 | 196.23671 | 179.65822 | $100.00 | paper-graded (spot cannot short) |
| 12-04 23:31 | ADA/USD | C-H1-three-inside-down | 5/5 | 0.13161376 | 0.13636559 | 0.12448603 | $125.00 | paper-graded (spot cannot short) |
| 12-04 23:31 | ADA/USD | C-H1-tweezer-top | 5/5 | 0.13161376 | 0.13636559 | 0.12448603 | $125.00 | paper-graded (spot cannot short) |
| 12-04 23:31 | DOGE/USD | S13-ichimoku-short | 4/5 | 0.04648715 | 0.05557071 | 0.04303147 | $100.00 | paper-graded (spot cannot short) |
| 12-04 23:31 | SOL/USD | C-H1-three-outside-down | 5/5 | 60.309698 | 62.915755 | 56.400613 | $125.00 | paper-graded (spot cannot short) |
| 12-04 23:31 | SOL/USD | C-H1-tweezer-top | 5/5 | 60.309698 | 62.915755 | 56.400613 | $125.00 | paper-graded (spot cannot short) |
| 12-04 23:31 | ETH/USD | C-M15-hammer/takuri | 3/5 | 1412.2012 | 1312.5171 | 1561.7273 | $75.00 | order placed |
| 12-04 23:31 | ETH/USD | S13-ichimoku-short | 4/5 | 1406.4882 | 1590.6235 | 1325.2842 | $100.00 | paper-graded (spot cannot short) |
| 12-04 23:31 | ETH/USD | S11-dc20-short | 4/5 | 1506.0488 | 1533.777 | 1422.8642 | $100.00 | paper-graded (spot cannot short) |

## Accuracy so far

19 graded outcomes (6 win / 12 loss / 1 scratch) · win rate 33% · avg -0.53R · sizing today: score 3 -> $75.00 · score 4 -> $100.00 · score 5 -> $125.00

_Risk per trade is this bot's own decision: it scales with the accuracy it has demonstrated on its own fills, bounded by `min_risk`/`max_risk`, then by `live_max_risk` on a live venue._

## This cycle: 5 new order(s), 10 symbols scanned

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
