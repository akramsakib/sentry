# Sentry — live status

_Written by the bot at the end of every cycle. Never edited by hand — if it disagrees with `journal.md`, the journal is right._

**2026-12-06 19:07 UTC** · venue `shadow-ledger(okx-no-key)` → shadow book (paper) · cash $-130,470.43 · equity $61,399.42

_Venue cost: 0.02 % maker / 0.05 % taker per side · **$556.07 paid on this book to date** · every graded R is net of it · live orders refused when the fee costs more than 0.25R of the trade's own risk_

## Orders resting on the book now (2)

| symbol | order | trigger | size | notional | risk | tape | to trigger | age |
|---|---|---|---|---|---|---|---|---|
| XRP/USD | buy_limit | 0.7579937 | 3066.45 | $2,324 | $75.00 | 0.7693 | -1.47% | 0 min |
| XRP/USD | buy_stop | 0.77233875 | 2421.99 | $1,871 | $75.00 | 0.7693 | +0.40% | 0 min |

_Entries expire after 6 h (`pending_ttl_h`): a breakout trigger from 6 hours ago is not the same trade, it is just an old order._

## Positions (4)

| symbol | qty | entry | mark | P&L | stop | target | R held |
|---|---|---|---|---|---|---|---|
| ADA/USD | 31030.6 | 0.12197628 | 0.12836 | $198.09 | 0.11955931 | 0.12560172 | +2.64R |
| BTC/USD | 0.0544657 | 44523.44 | 46116.35 | $86.76 | 43432.588 | 50228.672 | +1.16R |
| DOGE/USD | 86264.9 | 0.04476 | 0.04928 | $389.92 | 0.04360078 | 0.04600305 | +3.90R |
| ETH/USD | 0.752377 | 1412.2012 | 1444.51 | $24.31 | 1312.5171 | 1561.7273 | +0.32R |

## Last 12 signals (1183 ever logged)

| time | symbol | skill | score | entry | stop | target | size | outcome |
|---|---|---|---|---|---|---|---|---|
| 12-06 19:07 | LINK/USD | C-H1-evening-star | 3/5 | 7.5376061 | 7.6584848 | 7.3562881 | $75.00 | paper-graded (spot cannot short) |
| 12-06 19:07 | ADA/USD | S13-ichimoku-long | 3/5 | 0.12877043 | 0.12270914 | 0.13383296 | $75.00 | not fired (guard/duplicate) |
| 12-06 19:07 | ADA/USD | S18-rsi2-long | 4/5 | 0.1284 | 0.12543656 | 0.13210429 | $100.00 | not fired (guard/duplicate) |
| 12-06 19:07 | DOGE/USD | S13-ichimoku-long | 3/5 | 0.0494273 | 0.04546539 | 0.05157713 | $75.00 | not fired (guard/duplicate) |
| 12-06 19:07 | SOL/USD | C-H1-bear-harami | 5/5 | 61.490718 | 62.768205 | 59.574488 | $125.00 | paper-graded (spot cannot short) |
| 12-06 19:07 | SOL/USD | S21-pivot-S1-short | 4/5 | 61.757385 | 66.373333 | 52.883333 | $100.00 | paper-graded (spot cannot short) |
| 12-06 19:07 | XRP/USD | C-H1-evening-star | 4/5 | 0.76947417 | 0.78696458 | 0.74323856 | $100.00 | paper-graded (spot cannot short) |
| 12-06 19:07 | XRP/USD | S21-pivot-S1-short | 4/5 | 0.76874084 | 0.83273333 | 0.64503333 | $100.00 | paper-graded (spot cannot short) |
| 12-06 19:07 | XRP/USD | S13-ichimoku-long | 3/5 | 0.77233875 | 0.74137251 | 0.80156827 | $75.00 | order placed |
| 12-06 19:07 | XRP/USD | S1-pullback-long | 3/5 | 0.7579937 | 0.73353542 | 0.79468112 | $75.00 | order placed |
| 12-06 19:07 | ETH/USD | C-M15-marubozu | 4/5 | 1447.2448 | 1430.518 | 1472.3351 | $100.00 | not fired (guard/duplicate) |
| 12-06 19:07 | ETH/USD | S13-ichimoku-long | 3/5 | 1448.9672 | 1359.2056 | 1506.4658 | $75.00 | not fired (guard/duplicate) |

## Accuracy so far

20 graded outcomes (6 win / 13 loss / 1 scratch) · win rate 32% · avg -1.32R · sizing today: score 3 -> $75.00 · score 4 -> $100.00 · score 5 -> $125.00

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
