# Sentry — live status

_Written by the bot at the end of every cycle. Never edited by hand — if it disagrees with `journal.md`, the journal is right._

**2027-01-01 18:30 UTC** · venue `shadow-ledger(okx-no-key)` → shadow book (paper) · cash $-220,236.13 · equity $75,476.56

_Venue cost: 0.02 % maker / 0.05 % taker per side · **$1,106.82 paid on this book to date** · every graded R is net of it · live orders refused when the fee costs more than 0.25R of the trade's own risk_

## Orders resting on the book now (2)

| symbol | order | trigger | size | notional | risk | tape | to trigger | age |
|---|---|---|---|---|---|---|---|---|
| ADA/USD | buy_stop | 0.12873202 | 35781.2 | $4,606 | $75.00 | 0.1285 | +0.18% | 0 min |
| ADA/USD | buy_stop | 0.1285 | 17307.7 | $2,224 | $75.00 | 0.1285 | +0.00% | 0 min |

_Entries expire after 6 h (`pending_ttl_h`): a breakout trigger from 6 hours ago is not the same trade, it is just an old order._

## Positions (4)

| symbol | qty | entry | mark | P&L | stop | target | R held |
|---|---|---|---|---|---|---|---|
| BTC/USD | 0.0148865 | 48624 | 49047.79 | $6.31 | 45265.244 | 49965.24 | +0.13R |
| DOGE/USD | 96239 | 0.04600266 | 0.04614 | $13.22 | 0.04522335 | 0.04717162 | +0.18R |
| ETH/USD | 3.22096 | 1585.48 | 1614.11 | $92.22 | 1554.4333 | 1623.6833 | +0.92R |
| SOL/USD | 13.6935 | 61.578792 | 60.73 | $-11.62 | 57.927416 | 63.202283 | -0.23R |

## Last 12 signals (2438 ever logged)

| time | symbol | skill | score | entry | stop | target | size | outcome |
|---|---|---|---|---|---|---|---|---|
| 01-01 18:30 | AVAX/USD | S22-rsi-bear-div | 4/5 | 5.6304333 | 5.7154169 | 5.5029578 | $100.00 | paper-graded (spot cannot short) |
| 01-01 18:30 | BCH/USD | C-M15-evening-star | 3/5 | 185.21624 | 186.59439 | 183.14903 | $75.00 | paper-graded (spot cannot short) |
| 01-01 18:30 | LTC/USD | C-M15-marubozu | 4/5 | 40.455921 | 40.805199 | 39.932004 | $100.00 | paper-graded (spot cannot short) |
| 01-01 18:30 | ADA/USD | C-M15-marubozu | 5/5 | 0.12764532 | 0.12918671 | 0.12533323 | $125.00 | paper-graded (spot cannot short) |
| 01-01 18:30 | ADA/USD | S21-pivot-R1-long | 3/5 | 0.12778802 | 0.12416667 | 0.13456667 | $75.00 | order placed |
| 01-01 18:30 | ADA/USD | S13-ichimoku-long | 3/5 | 0.12873202 | 0.12663595 | 0.13190302 | $75.00 | order placed |
| 01-01 18:30 | SOL/USD | C-M15-marubozu | 3/5 | 60.655357 | 61.086607 | 60.008482 | $75.00 | not fired (guard/duplicate) |
| 01-01 18:30 | SOL/USD | S13-ichimoku-long | 4/5 | 60.851964 | 60.111071 | 61.972145 | $100.00 | not fired (guard/duplicate) |
| 01-01 18:30 | ETH/USD | S21-pivot-R1-long | 4/5 | 1610.5854 | 1566.32 | 1695.29 | $100.00 | not fired (guard/duplicate) |
| 01-01 18:30 | ETH/USD | S13-ichimoku-long | 4/5 | 1617.5331 | 1603.6288 | 1643.6786 | $100.00 | not fired (guard/duplicate) |
| 01-01 18:30 | ETH/USD | S1-pullback-long | 3/5 | 1609.0825 | 1593.1315 | 1633.0091 | $75.00 | not fired (guard/duplicate) |
| 01-01 18:30 | BTC/USD | C-M15-marubozu | 4/5 | 49006.989 | 49271.027 | 48610.932 | $100.00 | not fired (guard/duplicate) |

## Accuracy so far

42 graded outcomes (20 win / 20 loss / 2 scratch) · win rate 50% · avg +0.51R · sizing today: score 3 -> $75.00 · score 4 -> $100.00 · score 5 -> $125.00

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
