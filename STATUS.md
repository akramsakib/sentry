# Sentry — live status

_Written by the bot at the end of every cycle. Never edited by hand — if it disagrees with `journal.md`, the journal is right._

**2026-12-17 13:37 UTC** · venue `shadow-ledger(okx-no-key)` → shadow book (paper) · cash $-216,598.44 · equity $65,992.11

_Venue cost: 0.02 % maker / 0.05 % taker per side · **$741.00 paid on this book to date** · every graded R is net of it · live orders refused when the fee costs more than 0.25R of the trade's own risk_

## Orders resting on the book now (2)

| symbol | order | trigger | size | notional | risk | tape | to trigger | age |
|---|---|---|---|---|---|---|---|---|
| ADA/USD | buy_stop | 0.12814794 | 96562.4 | $12,374 | $100.00 | 0.1287 | -0.43% | 0 min |
| LTC/USD | buy_limit | 40.69 | 143.03 | $5,820 | $100.00 | 40.86 | -0.42% | 0 min |

_Entries expire after 6 h (`pending_ttl_h`): a breakout trigger from 6 hours ago is not the same trade, it is just an old order._

## Positions (4)

| symbol | qty | entry | mark | P&L | stop | target | R held |
|---|---|---|---|---|---|---|---|
| BTC/USD | 0.301944 | 44109.151 | 45469.46 | $410.74 | 43790.022 | 44587.844 | +4.26R |
| DOGE/USD | 181657 | 0.04411089 | 0.04579 | $305.02 | 0.04342278 | 0.04514304 | +2.44R |
| ETH/USD | 0.752377 | 1412.2012 | 1436.15 | $18.02 | 1312.5171 | 1561.7273 | +0.24R |
| XRP/USD | 11208.3 | 0.73732926 | 0.7631 | $288.85 | 0.72617686 | 0.75405785 | +2.31R |

## Last 12 signals (1515 ever logged)

| time | symbol | skill | score | entry | stop | target | size | outcome |
|---|---|---|---|---|---|---|---|---|
| 12-17 13:37 | LTC/USD | C-M15-tweezer-top | 4/5 | 41.241737 | 41.945657 | 40.185857 | $100.00 | paper-graded (spot cannot short) |
| 12-17 13:37 | LTC/USD | S18-rsi2-long | 4/5 | 40.69 | 39.990845 | 41.563943 | $100.00 | order placed |
| 12-17 13:37 | ADA/USD | S11-dc55-long | 4/5 | 0.12814794 | 0.12711234 | 0.13125475 | $100.00 | order placed |
| 12-17 13:37 | DOGE/USD | C-H1-marubozu | 4/5 | 0.04614464 | 0.0455584 | 0.04702399 | $100.00 | not fired (guard/duplicate) |
| 12-17 13:37 | DOGE/USD | S18-rsi2-long | 4/5 | 0.04578 | 0.04524434 | 0.04644957 | $100.00 | not fired (guard/duplicate) |
| 12-17 13:37 | XRP/USD | C-M15-three-inside-up | 4/5 | 0.77006722 | 0.76333196 | 0.78017011 | $100.00 | not fired (guard/duplicate) |
| 12-17 13:37 | XRP/USD | C-M15-tweezer-bottom | 4/5 | 0.77006722 | 0.76333196 | 0.78017011 | $100.00 | not fired (guard/duplicate) |
| 12-17 13:37 | XRP/USD | C-M15-marubozu | 4/5 | 0.77006722 | 0.76333196 | 0.78017011 | $100.00 | not fired (guard/duplicate) |
| 12-17 13:37 | XRP/USD | S11-dc55-long | 4/5 | 0.76796722 | 0.7632967 | 0.78197878 | $100.00 | not fired (guard/duplicate) |
| 12-17 13:37 | XRP/USD | S11-dc20-long | 4/5 | 0.76796722 | 0.7632967 | 0.78197878 | $100.00 | not fired (guard/duplicate) |
| 12-17 13:37 | ETH/USD | S11-dc55-long | 4/5 | 1429.5084 | 1418.6695 | 1462.0253 | $100.00 | not fired (guard/duplicate) |
| 12-17 13:37 | ETH/USD | S11-dc20-long | 4/5 | 1429.5084 | 1418.6695 | 1462.0253 | $100.00 | not fired (guard/duplicate) |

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
