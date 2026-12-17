# Sentry — live status

_Written by the bot at the end of every cycle. Never edited by hand — if it disagrees with `journal.md`, the journal is right._

**2026-12-17 06:25 UTC** · venue `shadow-ledger(okx-no-key)` → shadow book (paper) · cash $-205,968.77 · equity $61,026.84

_Venue cost: 0.02 % maker / 0.05 % taker per side · **$729.50 paid on this book to date** · every graded R is net of it · live orders refused when the fee costs more than 0.25R of the trade's own risk_

## Orders resting on the book now (2)

| symbol | order | trigger | size | notional | risk | tape | to trigger | age |
|---|---|---|---|---|---|---|---|---|
| ADA/USD | buy_stop | 0.12456688 | 53528.6 | $6,668 | $100.00 | 0.1246 | -0.03% | 0 min |
| SOL/USD | buy_stop | 55.798436 | 70.9064 | $3,956 | $100.00 | 55.7 | +0.18% | 0 min |

_Entries expire after 6 h (`pending_ttl_h`): a breakout trigger from 6 hours ago is not the same trade, it is just an old order._

## Positions (4)

| symbol | qty | entry | mark | P&L | stop | target | R held |
|---|---|---|---|---|---|---|---|
| BTC/USD | 0.301944 | 44109.151 | 44958.45 | $256.44 | 43790.022 | 44587.844 | +2.66R |
| DOGE/USD | 181657 | 0.04411089 | 0.04513 | $185.13 | 0.04342278 | 0.04514304 | +1.48R |
| ETH/USD | 0.752377 | 1412.2012 | 1400.97 | $-8.45 | 1312.5171 | 1561.7273 | -0.11R |
| XRP/USD | 11208.3 | 0.73732926 | 0.7489 | $129.69 | 0.72617686 | 0.75405785 | +1.04R |

## Last 12 signals (1499 ever logged)

| time | symbol | skill | score | entry | stop | target | size | outcome |
|---|---|---|---|---|---|---|---|---|
| 12-17 06:25 | AVAX/USD | S18-ma-revert-short | 3/5 | 5.849 | 5.9095093 | 5.6853186 | $75.00 | paper-graded (spot cannot short) |
| 12-17 06:25 | LTC/USD | C-H1-three-outside-down | 3/5 | 39.892364 | 40.404089 | 39.124778 | $75.00 | paper-graded (spot cannot short) |
| 12-17 06:25 | LINK/USD | S23-upthrust-short | 4/5 | 7.2287683 | 7.3670792 | 7.0167025 | $100.00 | paper-graded (spot cannot short) |
| 12-17 06:25 | ADA/USD | S10-ma-cross-long | 4/5 | 0.12456688 | 0.12269872 | 0.12750256 | $100.00 | order placed |
| 12-17 06:25 | DOGE/USD | C-M15-tweezer-bottom | 4/5 | 0.04522713 | 0.04496216 | 0.04562459 | $100.00 | not fired (guard/duplicate) |
| 12-17 06:25 | DOGE/USD | S13-ichimoku-long | 4/5 | 0.0452207 | 0.0437136 | 0.04618696 | $100.00 | not fired (guard/duplicate) |
| 12-17 06:25 | SOL/USD | S23-upthrust-short | 3/5 | 55.291042 | 55.817394 | 54.507837 | $75.00 | paper-graded (spot cannot short) |
| 12-17 06:25 | SOL/USD | S13-ichimoku-long | 4/5 | 55.798436 | 54.388127 | 57.007068 | $100.00 | order placed |
| 12-17 06:25 | XRP/USD | S23-upthrust-short | 3/5 | 0.7424297 | 0.74757575 | 0.73486633 | $75.00 | not fired (guard/duplicate) |
| 12-17 06:25 | XRP/USD | S13-ichimoku-long | 4/5 | 0.75050545 | 0.7302391 | 0.76424658 | $100.00 | not fired (guard/duplicate) |
| 12-17 06:25 | XRP/USD | S4-band-fade-short | 3/5 | 0.74883554 | 0.75352179 | 0.733105 | $75.00 | not fired (guard/duplicate) |
| 12-17 06:25 | ETH/USD | C-M15-hammer/takuri | 3/5 | 1405.287 | 1396.5475 | 1418.3964 | $75.00 | not fired (guard/duplicate) |

## Accuracy so far

23 graded outcomes (8 win / 14 loss / 1 scratch) · win rate 36% · avg -0.84R · sizing today: score 3 -> $75.00 · score 4 -> $100.00 · score 5 -> $125.00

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
