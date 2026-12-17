# Sentry — live status

_Written by the bot at the end of every cycle. Never edited by hand — if it disagrees with `journal.md`, the journal is right._

**2026-12-17 00:28 UTC** · venue `shadow-ledger(okx-no-key)` → shadow book (paper) · cash $-155,015.98 · equity $53,273.95

_Venue cost: 0.02 % maker / 0.05 % taker per side · **$704.04 paid on this book to date** · every graded R is net of it · live orders refused when the fee costs more than 0.25R of the trade's own risk_

## Orders resting on the book now (5)

| symbol | order | trigger | size | notional | risk | tape | to trigger | age |
|---|---|---|---|---|---|---|---|---|
| BTC/USD | buy_stop | 44109.151 | 0.301944 | $13,318 | $96.36 | 44008.9 | +0.23% | 0 min |
| BTC/USD | buy_stop | 44109.151 | 0.301944 | $13,318 | $96.36 | 44008.9 | +0.23% | 0 min |
| DOGE/USD | buy_stop | 0.04411089 | 181657 | $8,013 | $125.00 | 0.04402 | +0.21% | 0 min |
| DOGE/USD | buy_stop | 0.04411089 | 181657 | $8,013 | $125.00 | 0.04402 | +0.21% | 0 min |
| XRP/USD | buy_stop | 0.73732926 | 11208.3 | $8,264 | $125.00 | 0.7318 | +0.76% | 0 min |

_Entries expire after 6 h (`pending_ttl_h`): a breakout trigger from 6 hours ago is not the same trade, it is just an old order._

## Positions (1)

| symbol | qty | entry | mark | P&L | stop | target | R held |
|---|---|---|---|---|---|---|---|
| ETH/USD | 0.752377 | 1412.2012 | 1359 | $-40.03 | 1312.5171 | 1561.7273 | -0.53R |

## Last 12 signals (1483 ever logged)

| time | symbol | skill | score | entry | stop | target | size | outcome |
|---|---|---|---|---|---|---|---|---|
| 12-17 00:28 | BCH/USD | S13-ichimoku-short | 3/5 | 175.66565 | 178.64369 | 171.50624 | $75.00 | paper-graded (spot cannot short) |
| 12-17 00:28 | LTC/USD | S13-ichimoku-short | 3/5 | 39.843965 | 41.462071 | 38.53148 | $75.00 | paper-graded (spot cannot short) |
| 12-17 00:28 | DOGE/USD | C-H1-three-outside-up | 5/5 | 0.04411089 | 0.04342278 | 0.04514304 | $125.00 | order placed |
| 12-17 00:28 | DOGE/USD | C-H1-bull-engulfing | 5/5 | 0.04411089 | 0.04342278 | 0.04514304 | $125.00 | order placed |
| 12-17 00:28 | XRP/USD | C-M15-shooting-star | 3/5 | 0.73207074 | 0.73632314 | 0.72569215 | $75.00 | paper-graded (spot cannot short) |
| 12-17 00:28 | XRP/USD | C-H1-bull-engulfing | 5/5 | 0.73732926 | 0.72617686 | 0.75405785 | $125.00 | order placed |
| 12-17 00:28 | ETH/USD | C-M15-three-outside-up | 5/5 | 1361.8887 | 1350.9383 | 1378.3142 | $125.00 | not fired (guard/duplicate) |
| 12-17 00:28 | ETH/USD | C-H1-three-outside-up | 3/5 | 1363.6587 | 1345.1083 | 1391.4842 | $75.00 | not fired (guard/duplicate) |
| 12-17 00:28 | BTC/USD | C-M15-three-outside-up | 5/5 | 44109.151 | 43790.022 | 44587.844 | $96.36 | order placed |
| 12-17 00:28 | BTC/USD | C-M15-bull-engulfing | 5/5 | 44109.151 | 43790.022 | 44587.844 | $96.36 | order placed |
| 12-17 00:28 | BTC/USD | S23-upthrust-short | 3/5 | 43676.449 | 44411.378 | 42554.714 | $75.00 | paper-graded (spot cannot short) |
| 12-16 18:21 | BCH/USD | S13-ichimoku-short | 3/5 | 173.97857 | 180.31286 | 169.85906 | $75.00 | paper-graded (spot cannot short) |

## Accuracy so far

23 graded outcomes (8 win / 14 loss / 1 scratch) · win rate 36% · avg -0.84R · sizing today: score 3 -> $75.00 · score 4 -> $100.00 · score 5 -> $125.00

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
