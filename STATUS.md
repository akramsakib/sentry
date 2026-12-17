# Sentry — live status

_Written by the bot at the end of every cycle. Never edited by hand — if it disagrees with `journal.md`, the journal is right._

**2026-12-17 18:38 UTC** · venue `shadow-ledger(okx-no-key)` → shadow book (paper) · cash $-228,978.89 · equity $72,095.68

_Venue cost: 0.02 % maker / 0.05 % taker per side · **$741.00 paid on this book to date** · every graded R is net of it · live orders refused when the fee costs more than 0.25R of the trade's own risk_

## Orders resting on the book now (1)

| symbol | order | trigger | size | notional | risk | tape | to trigger | age |
|---|---|---|---|---|---|---|---|---|
| LTC/USD | buy_limit | 40.69 | 143.03 | $5,820 | $100.00 | 41.72 | -2.47% | 301 min |

_Entries expire after 6 h (`pending_ttl_h`): a breakout trigger from 6 hours ago is not the same trade, it is just an old order._

## Positions (5)

| symbol | qty | entry | mark | P&L | stop | target | R held |
|---|---|---|---|---|---|---|---|
| ADA/USD | 96562.4 | 0.12814794 | 0.12962 | $142.15 | 0.12711234 | 0.13125475 | +1.42R |
| BTC/USD | 0.301944 | 44109.151 | 46131.93 | $610.77 | 43790.022 | 44587.844 | +6.34R |
| DOGE/USD | 181657 | 0.04411089 | 0.04738 | $593.86 | 0.04342278 | 0.04514304 | +4.75R |
| ETH/USD | 0.752377 | 1412.2012 | 1488.08 | $57.09 | 1312.5171 | 1561.7273 | +0.76R |
| XRP/USD | 11208.3 | 0.73732926 | 0.7762 | $435.68 | 0.72617686 | 0.75405785 | +3.49R |

## Last 12 signals (1523 ever logged)

| time | symbol | skill | score | entry | stop | target | size | outcome |
|---|---|---|---|---|---|---|---|---|
| 12-17 18:38 | ADA/USD | C-H1-tweezer-bottom | 3/5 | 0.1301721 | 0.12786974 | 0.13362564 | $75.00 | not fired (guard/duplicate) |
| 12-17 18:38 | DOGE/USD | C-M15-three-outside-down | 3/5 | 0.04740193 | 0.04788516 | 0.04667709 | $75.00 | not fired (guard/duplicate) |
| 12-17 18:38 | DOGE/USD | S18-ma-revert-short | 3/5 | 0.04742 | 0.04800066 | 0.04574555 | $75.00 | not fired (guard/duplicate) |
| 12-17 18:38 | XRP/USD | S22-rsi-bear-div | 4/5 | 0.77577099 | 0.78257253 | 0.76556868 | $100.00 | not fired (guard/duplicate) |
| 12-17 18:38 | ETH/USD | C-M15-tweezer-top | 4/5 | 1485.094 | 1499.55 | 1463.4099 | $100.00 | not fired (guard/duplicate) |
| 12-17 18:38 | ETH/USD | S22-rsi-bear-div | 4/5 | 1485.094 | 1513.89 | 1441.8999 | $100.00 | not fired (guard/duplicate) |
| 12-17 18:38 | ETH/USD | S18-ma-revert-short | 3/5 | 1491.51 | 1512.2701 | 1427.6541 | $75.00 | not fired (guard/duplicate) |
| 12-17 18:38 | BTC/USD | S22-rsi-bull-div | 3/5 | 46513.677 | 44899.356 | 48935.159 | $75.00 | not fired (guard/duplicate) |
| 12-17 13:37 | LTC/USD | C-M15-tweezer-top | 4/5 | 41.241737 | 41.945657 | 40.185857 | $100.00 | paper-graded (spot cannot short) |
| 12-17 13:37 | LTC/USD | S18-rsi2-long | 4/5 | 40.69 | 39.990845 | 41.563943 | $100.00 | order placed |
| 12-17 13:37 | ADA/USD | S11-dc55-long | 4/5 | 0.12814794 | 0.12711234 | 0.13125475 | $100.00 | order placed |
| 12-17 13:37 | DOGE/USD | C-H1-marubozu | 4/5 | 0.04614464 | 0.0455584 | 0.04702399 | $100.00 | not fired (guard/duplicate) |

## Accuracy so far

23 graded outcomes (8 win / 14 loss / 1 scratch) · win rate 36% · avg -0.84R · sizing today: score 3 -> $75.00 · score 4 -> $100.00 · score 5 -> $125.00

_Risk per trade is this bot's own decision: it scales with the accuracy it has demonstrated on its own fills, bounded by `min_risk`/`max_risk`, then by `live_max_risk` on a live venue._

## This cycle: 0 new order(s), 10 symbols scanned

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
