# Sentry — live status

_Written by the bot at the end of every cycle. Never edited by hand — if it disagrees with `journal.md`, the journal is right._

**2026-12-13 13:50 UTC** · venue `shadow-ledger(okx-no-key)` → shadow book (paper) · cash $-140,464.72 · equity $63,464.99

_Venue cost: 0.02 % maker / 0.05 % taker per side · **$633.31 paid on this book to date** · every graded R is net of it · live orders refused when the fee costs more than 0.25R of the trade's own risk_

## Orders resting on the book now (4)

| symbol | order | trigger | size | notional | risk | tape | to trigger | age |
|---|---|---|---|---|---|---|---|---|
| ADA/USD | buy_stop | 0.124 | 65842.6 | $8,164 | $75.00 | 0.1239 | +0.08% | 0 min |
| ADA/USD | buy_stop | 0.124 | 65842.6 | $8,164 | $75.00 | 0.1239 | +0.08% | 0 min |
| AVAX/USD | buy_stop | 5.834 | 1378.22 | $8,041 | $75.00 | 5.821 | +0.22% | 0 min |
| XRP/USD | buy_stop | 0.785 | 15975 | $12,540 | $75.00 | 0.7851 | -0.01% | 0 min |

_Entries expire after 6 h (`pending_ttl_h`): a breakout trigger from 6 hours ago is not the same trade, it is just an old order._

## Positions (2)

| symbol | qty | entry | mark | P&L | stop | target | R held |
|---|---|---|---|---|---|---|---|
| BTC/USD | 0.0544657 | 44523.44 | 47953.93 | $186.84 | 43432.588 | 50228.672 | +2.49R |
| ETH/USD | 0.752377 | 1412.2012 | 1481.68 | $52.27 | 1312.5171 | 1561.7273 | +0.70R |

## Last 12 signals (1386 ever logged)

| time | symbol | skill | score | entry | stop | target | size | outcome |
|---|---|---|---|---|---|---|---|---|
| 12-13 13:50 | AVAX/USD | C-M15-three-inside-up | 3/5 | 5.8235672 | 5.779582 | 5.8895449 | $75.00 | order placed |
| 12-13 13:50 | AVAX/USD | C-H1-gravestone | 4/5 | 5.8164328 | 5.893418 | 5.7009551 | $100.00 | paper-graded (spot cannot short) |
| 12-13 13:50 | AVAX/USD | C-H1-shooting-star | 4/5 | 5.8164328 | 5.893418 | 5.7009551 | $100.00 | paper-graded (spot cannot short) |
| 12-13 13:50 | AVAX/USD | S23-upthrust-short | 4/5 | 5.8164328 | 5.893418 | 5.6978237 | $100.00 | paper-graded (spot cannot short) |
| 12-13 13:50 | BCH/USD | S18-rsi2-short | 4/5 | 185.15 | 186.93313 | 182.92109 | $100.00 | paper-graded (spot cannot short) |
| 12-13 13:50 | ADA/USD | C-M15-morning-star | 3/5 | 0.12369563 | 0.12286092 | 0.12494771 | $75.00 | order placed |
| 12-13 13:50 | ADA/USD | C-M15-tweezer-bottom | 3/5 | 0.12369563 | 0.12286092 | 0.12494771 | $75.00 | order placed |
| 12-13 13:50 | ADA/USD | C-H1-shooting-star | 4/5 | 0.12340437 | 0.12453908 | 0.12170229 | $100.00 | paper-graded (spot cannot short) |
| 12-13 13:50 | ADA/USD | S18-rsi2-short | 4/5 | 0.124 | 0.1251476 | 0.1225655 | $100.00 | paper-graded (spot cannot short) |
| 12-13 13:50 | DOGE/USD | S18-rsi2-short | 4/5 | 0.04805 | 0.04849651 | 0.04749187 | $100.00 | paper-graded (spot cannot short) |
| 12-13 13:50 | XRP/USD | C-M15-tweezer-bottom | 3/5 | 0.78367794 | 0.78030515 | 0.78873712 | $75.00 | order placed |
| 12-13 13:50 | XRP/USD | C-H1-shooting-star | 4/5 | 0.77972206 | 0.78499485 | 0.77181288 | $100.00 | paper-graded (spot cannot short) |

## Accuracy so far

22 graded outcomes (8 win / 13 loss / 1 scratch) · win rate 38% · avg -0.86R · sizing today: score 3 -> $75.00 · score 4 -> $100.00 · score 5 -> $125.00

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
