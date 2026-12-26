# Sentry — live status

_Written by the bot at the end of every cycle. Never edited by hand — if it disagrees with `journal.md`, the journal is right._

**2026-12-26 13:41 UTC** · venue `shadow-ledger(okx-no-key)` → shadow book (paper) · cash $-94,582.48 · equity $75,716.86

_Venue cost: 0.02 % maker / 0.05 % taker per side · **$963.42 paid on this book to date** · every graded R is net of it · live orders refused when the fee costs more than 0.25R of the trade's own risk_

## Orders resting on the book now (2)

| symbol | order | trigger | size | notional | risk | tape | to trigger | age |
|---|---|---|---|---|---|---|---|---|
| DOGE/USD | buy_stop | 0.04939036 | 249215 | $12,309 | $100.00 | 0.04921 | +0.37% | 0 min |
| DOGE/USD | buy_stop | 0.04939036 | 249215 | $12,309 | $100.00 | 0.04921 | +0.37% | 0 min |

_Entries expire after 6 h (`pending_ttl_h`): a breakout trigger from 6 hours ago is not the same trade, it is just an old order._

## Positions (4)

| symbol | qty | entry | mark | P&L | stop | target | R held |
|---|---|---|---|---|---|---|---|
| BTC/USD | 0.0148865 | 48624 | 49334.97 | $10.58 | 45265.244 | 49965.24 | +0.21R |
| ETH/USD | 5.49877 | 1546.7664 | 1576.04 | $160.97 | 1524.034 | 1580.8649 | +1.29R |
| SOL/USD | 13.6935 | 61.578792 | 60.18 | $-19.15 | 57.927416 | 63.202283 | -0.38R |
| XRP/USD | 10651.9 | 0.76349828 | 0.8051 | $443.14 | 0.75880429 | 0.77053928 | +8.86R |

## Last 12 signals (2066 ever logged)

| time | symbol | skill | score | entry | stop | target | size | outcome |
|---|---|---|---|---|---|---|---|---|
| 12-26 13:41 | DOGE/USD | C-M15-three-inside-up | 4/5 | 0.04939036 | 0.0489891 | 0.04999224 | $100.00 | order placed |
| 12-26 13:41 | DOGE/USD | C-M15-morning-star | 4/5 | 0.04939036 | 0.0489891 | 0.04999224 | $100.00 | order placed |
| 12-26 13:41 | DOGE/USD | C-H1-tweezer-top | 3/5 | 0.04914964 | 0.0495609 | 0.04853276 | $75.00 | paper-graded (spot cannot short) |
| 12-26 13:41 | XRP/USD | C-H1-tweezer-top | 3/5 | 0.80227824 | 0.80815439 | 0.79346402 | $75.00 | not fired (guard/duplicate) |
| 12-26 13:41 | XRP/USD | S13-ichimoku-short | 3/5 | 0.80436736 | 0.81701527 | 0.79162134 | $75.00 | not fired (guard/duplicate) |
| 12-26 13:41 | ETH/USD | C-H1-tweezer-top | 3/5 | 1569.0073 | 1581.3068 | 1550.5581 | $75.00 | not fired (guard/duplicate) |
| 12-26 13:41 | BTC/USD | C-M15-morning-star | 5/5 | 49475.521 | 49129.096 | 49995.159 | $125.00 | not fired (guard/duplicate) |
| 12-26 13:41 | BTC/USD | S21-pivot-R1-long | 4/5 | 49221.588 | 47054.533 | 53434.133 | $100.00 | not fired (guard/duplicate) |
| 12-26 06:35 | BCH/USD | S13-ichimoku-short | 3/5 | 183.70289 | 187.83422 | 180.32575 | $75.00 | paper-graded (spot cannot short) |
| 12-26 06:35 | LTC/USD | S13-ichimoku-short | 3/5 | 41.596092 | 42.212816 | 40.859348 | $75.00 | paper-graded (spot cannot short) |
| 12-26 06:35 | LINK/USD | S13-ichimoku-short | 3/5 | 7.7687693 | 7.9359614 | 7.6289495 | $75.00 | paper-graded (spot cannot short) |
| 12-26 06:35 | ADA/USD | C-M15-shooting-star | 3/5 | 0.12756434 | 0.12833916 | 0.1264021 | $75.00 | paper-graded (spot cannot short) |

## Accuracy so far

36 graded outcomes (17 win / 17 loss / 2 scratch) · win rate 50% · avg +0.37R · sizing today: score 3 -> $75.00 · score 4 -> $100.00 · score 5 -> $125.00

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
