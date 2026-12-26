# Sentry — live status

_Written by the bot at the end of every cycle. Never edited by hand — if it disagrees with `journal.md`, the journal is right._

**2026-12-26 06:35 UTC** · venue `shadow-ledger(okx-no-key)` → shadow book (paper) · cash $-94,582.48 · equity $74,882.84

_Venue cost: 0.02 % maker / 0.05 % taker per side · **$963.42 paid on this book to date** · every graded R is net of it · live orders refused when the fee costs more than 0.25R of the trade's own risk_

## Orders resting on the book now (2)

| symbol | order | trigger | size | notional | risk | tape | to trigger | age |
|---|---|---|---|---|---|---|---|---|
| DOGE/USD | buy_stop | 0.04935683 | 155299 | $7,665 | $100.00 | 0.04921 | +0.30% | 0 min |
| DOGE/USD | buy_stop | 0.04935683 | 116474 | $5,749 | $75.00 | 0.04921 | +0.30% | 0 min |

_Entries expire after 6 h (`pending_ttl_h`): a breakout trigger from 6 hours ago is not the same trade, it is just an old order._

## Positions (4)

| symbol | qty | entry | mark | P&L | stop | target | R held |
|---|---|---|---|---|---|---|---|
| BTC/USD | 0.0148865 | 48624 | 48927.29 | $4.51 | 45265.244 | 49965.24 | +0.09R |
| ETH/USD | 5.49877 | 1546.7664 | 1556.88 | $55.61 | 1524.034 | 1580.8649 | +0.44R |
| SOL/USD | 13.6935 | 61.578792 | 59.87 | $-23.40 | 57.927416 | 63.202283 | -0.47R |
| XRP/USD | 10651.9 | 0.76349828 | 0.8031 | $421.83 | 0.75880429 | 0.77053928 | +8.44R |

## Last 12 signals (2058 ever logged)

| time | symbol | skill | score | entry | stop | target | size | outcome |
|---|---|---|---|---|---|---|---|---|
| 12-26 06:35 | BCH/USD | S13-ichimoku-short | 3/5 | 183.70289 | 187.83422 | 180.32575 | $75.00 | paper-graded (spot cannot short) |
| 12-26 06:35 | LTC/USD | S13-ichimoku-short | 3/5 | 41.596092 | 42.212816 | 40.859348 | $75.00 | paper-graded (spot cannot short) |
| 12-26 06:35 | LINK/USD | S13-ichimoku-short | 3/5 | 7.7687693 | 7.9359614 | 7.6289495 | $75.00 | paper-graded (spot cannot short) |
| 12-26 06:35 | ADA/USD | C-M15-shooting-star | 3/5 | 0.12756434 | 0.12833916 | 0.1264021 | $75.00 | paper-graded (spot cannot short) |
| 12-26 06:35 | DOGE/USD | C-H1-hammer/takuri | 3/5 | 0.04935683 | 0.04871291 | 0.05032272 | $75.00 | order placed |
| 12-26 06:35 | DOGE/USD | S23-spring-long | 4/5 | 0.04935683 | 0.04871291 | 0.05034028 | $100.00 | order placed |
| 12-26 06:35 | DOGE/USD | S13-ichimoku-short | 3/5 | 0.04910975 | 0.0502455 | 0.04814963 | $75.00 | paper-graded (spot cannot short) |
| 12-26 06:35 | SOL/USD | C-H1-hammer/takuri | 3/5 | 59.982804 | 59.377991 | 60.890022 | $75.00 | not fired (guard/duplicate) |
| 12-26 06:35 | SOL/USD | S23-spring-long | 4/5 | 59.982804 | 59.377991 | 60.8977 | $100.00 | not fired (guard/duplicate) |
| 12-26 06:35 | SOL/USD | S13-ichimoku-short | 3/5 | 59.790795 | 61.238411 | 58.708321 | $75.00 | not fired (guard/duplicate) |
| 12-26 06:35 | XRP/USD | C-H1-hammer/takuri | 3/5 | 0.80450732 | 0.7963317 | 0.81677076 | $75.00 | not fired (guard/duplicate) |
| 12-26 06:35 | XRP/USD | S23-spring-long | 4/5 | 0.80450732 | 0.7963317 | 0.816881 | $100.00 | not fired (guard/duplicate) |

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
