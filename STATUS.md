# Sentry — live status

_Written by the bot at the end of every cycle. Never edited by hand — if it disagrees with `journal.md`, the journal is right._

**2026-12-08 20:42 UTC** · venue `shadow-ledger(okx-no-key)` → shadow book (paper) · cash $-144,742.90 · equity $63,761.72

_Venue cost: 0.02 % maker / 0.05 % taker per side · **$563.20 paid on this book to date** · every graded R is net of it · live orders refused when the fee costs more than 0.25R of the trade's own risk_

## Orders resting on the book now (2)

| symbol | order | trigger | size | notional | risk | tape | to trigger | age |
|---|---|---|---|---|---|---|---|---|
| SOL/USD | buy_stop | 60.37074 | 114.927 | $6,938 | $75.00 | 60 | +0.62% | 0 min |
| XRP/USD | buy_stop | 0.7949986 | 17258 | $13,720 | $75.00 | 0.793 | +0.25% | 0 min |

_Entries expire after 6 h (`pending_ttl_h`): a breakout trigger from 6 hours ago is not the same trade, it is just an old order._

## Positions (4)

| symbol | qty | entry | mark | P&L | stop | target | R held |
|---|---|---|---|---|---|---|---|
| ADA/USD | 31030.6 | 0.12197628 | 0.12931 | $227.57 | 0.11955931 | 0.12560172 | +3.03R |
| BTC/USD | 0.0544657 | 44523.44 | 47697.16 | $172.86 | 43432.588 | 50228.672 | +2.30R |
| DOGE/USD | 86264.9 | 0.04476 | 0.04907 | $371.80 | 0.04360078 | 0.04600305 | +3.72R |
| ETH/USD | 0.752377 | 1412.2012 | 1437.47 | $19.01 | 1312.5171 | 1561.7273 | +0.25R |

## Last 12 signals (1242 ever logged)

| time | symbol | skill | score | entry | stop | target | size | outcome |
|---|---|---|---|---|---|---|---|---|
| 12-08 20:42 | ADA/USD | C-M15-tweezer-bottom | 4/5 | 0.12994299 | 0.12844253 | 0.13219367 | $100.00 | not fired (guard/duplicate) |
| 12-08 20:42 | ADA/USD | S23-upthrust-short | 4/5 | 0.12885701 | 0.13195747 | 0.12403927 | $100.00 | not fired (guard/duplicate) |
| 12-08 20:42 | SOL/USD | C-M15-tweezer-bottom | 3/5 | 60.37074 | 59.71815 | 61.349625 | $75.00 | order placed |
| 12-08 20:42 | XRP/USD | C-H1-shooting-star | 4/5 | 0.7933676 | 0.807631 | 0.77197251 | $100.00 | paper-graded (spot cannot short) |
| 12-08 20:42 | XRP/USD | S13-ichimoku-long | 3/5 | 0.7949986 | 0.7906528 | 0.81411277 | $75.00 | order placed |
| 12-08 20:42 | ETH/USD | C-M15-three-outside-up | 4/5 | 1442.0135 | 1429.1662 | 1461.2845 | $100.00 | not fired (guard/duplicate) |
| 12-08 20:42 | ETH/USD | C-M15-tweezer-bottom | 4/5 | 1442.0135 | 1429.1662 | 1461.2845 | $100.00 | not fired (guard/duplicate) |
| 12-08 08:25 | LTC/USD | S13-ichimoku-long | 3/5 | 35.600337 | 35.134327 | 36.561605 | $75.00 | order placed |
| 12-08 08:25 | LTC/USD | S18-rsi2-long | 4/5 | 35.53 | 34.967306 | 36.233367 | $100.00 | order placed |
| 12-08 08:25 | ADA/USD | C-H1-tweezer-top | 4/5 | 0.12906091 | 0.13034772 | 0.1271307 | $100.00 | not fired (guard/duplicate) |
| 12-08 08:25 | ADA/USD | C-H1-shooting-star | 4/5 | 0.12906091 | 0.13034772 | 0.1271307 | $100.00 | not fired (guard/duplicate) |
| 12-08 08:25 | DOGE/USD | C-M15-shooting-star | 4/5 | 0.04861343 | 0.04898142 | 0.04806144 | $100.00 | not fired (guard/duplicate) |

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
