# Sentry — live status

_Written by the bot at the end of every cycle. Never edited by hand — if it disagrees with `journal.md`, the journal is right._

**2026-12-03 12:00 UTC** · venue `shadow-ledger(okx-no-key)` → shadow book (paper) · cash $-89,635.85 · equity $77,567.17

_Venue cost: 0.02 % maker / 0.05 % taker per side · **$523.70 paid on this book to date** · every graded R is net of it · live orders refused when the fee costs more than 0.25R of the trade's own risk_

## Orders resting on the book now (5)

| symbol | order | trigger | size | notional | risk | tape | to trigger | age |
|---|---|---|---|---|---|---|---|---|
| ADA/USD | buy_stop | 0.13663161 | 35534.4 | $4,855 | $75.00 | 0.1364 | +0.17% | 0 min |
| DOGE/USD | buy_stop | 0.05431613 | 109258 | $5,934 | $75.00 | 0.05395 | +0.68% | 0 min |
| SOL/USD | buy_limit | 64.15 | 157.074 | $10,076 | $100.00 | 64.15 | +0.00% | 0 min |
| SOL/USD | buy_limit | 64.15 | 70.6832 | $4,534 | $75.00 | 64.15 | +0.00% | 0 min |
| SOL/USD | buy_stop | 66.096107 | 39.8645 | $2,635 | $75.00 | 64.15 | +3.03% | 0 min |

_Entries expire after 6 h (`pending_ttl_h`): a breakout trigger from 6 hours ago is not the same trade, it is just an old order._

## Positions (1)

| symbol | qty | entry | mark | P&L | stop | target | R held |
|---|---|---|---|---|---|---|---|
| XRP/USD | 5578.33 | 0.9326 | 0.8687 | $-356.46 | 0.92035512 | 0.95060611 | -4.75R |

## Last 12 signals (1060 ever logged)

| time | symbol | skill | score | entry | stop | target | size | outcome |
|---|---|---|---|---|---|---|---|---|
| 12-03 12:00 | AVAX/USD | S13-ichimoku-short | 3/5 | 5.965529 | 6.248942 | 5.7677587 | $75.00 | paper-graded (spot cannot short) |
| 12-03 12:00 | BCH/USD | S13-ichimoku-short | 3/5 | 195.37805 | 206.8389 | 189.47476 | $75.00 | paper-graded (spot cannot short) |
| 12-03 12:00 | LTC/USD | S13-ichimoku-short | 3/5 | 39.305201 | 41.064598 | 38.282946 | $75.00 | paper-graded (spot cannot short) |
| 12-03 12:00 | LINK/USD | S13-ichimoku-short | 3/5 | 8.3273009 | 8.6368982 | 8.0854131 | $75.00 | paper-graded (spot cannot short) |
| 12-03 12:00 | ADA/USD | C-M15-hammer/takuri | 3/5 | 0.13663161 | 0.13452098 | 0.13979755 | $75.00 | order placed |
| 12-03 12:00 | ADA/USD | S13-ichimoku-short | 3/5 | 0.13605259 | 0.14244482 | 0.13130462 | $75.00 | paper-graded (spot cannot short) |
| 12-03 12:00 | DOGE/USD | C-M15-hammer/takuri | 3/5 | 0.05431613 | 0.05362968 | 0.05534581 | $75.00 | order placed |
| 12-03 12:00 | DOGE/USD | S13-ichimoku-short | 3/5 | 0.05383581 | 0.05678339 | 0.05227515 | $75.00 | paper-graded (spot cannot short) |
| 12-03 12:00 | SOL/USD | C-H1-homing-pigeon | 3/5 | 66.096107 | 64.214732 | 68.91817 | $75.00 | order placed |
| 12-03 12:00 | SOL/USD | S13-ichimoku-short | 3/5 | 63.990839 | 68.853322 | 61.815642 | $75.00 | paper-graded (spot cannot short) |
| 12-03 12:00 | SOL/USD | S18-ma-revert-long | 3/5 | 64.15 | 63.088928 | 68.776724 | $75.00 | order placed |
| 12-03 12:00 | SOL/USD | S4-band-fade-long | 4/5 | 64.195257 | 63.513357 | 69.6755 | $100.00 | order placed |

## Accuracy so far

19 graded outcomes (6 win / 12 loss / 1 scratch) · win rate 33% · avg -0.53R · sizing today: score 3 -> $75.00 · score 4 -> $100.00 · score 5 -> $125.00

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
