# Sentry — live status

_Written by the bot at the end of every cycle. Never edited by hand — if it disagrees with `journal.md`, the journal is right._

**2026-12-23 09:30 UTC** · venue `shadow-ledger(okx-no-key)` → shadow book (paper) · cash $-95,755.71 · equity $72,557.77

_Venue cost: 0.02 % maker / 0.05 % taker per side · **$900.46 paid on this book to date** · every graded R is net of it · live orders refused when the fee costs more than 0.25R of the trade's own risk_

## Orders resting on the book now (2)

| symbol | order | trigger | size | notional | risk | tape | to trigger | age |
|---|---|---|---|---|---|---|---|---|
| ADA/USD | buy_stop | 0.12757354 | 26870.1 | $3,428 | $62.00 | 0.1281 | -0.41% | 0 min |
| XRP/USD | buy_stop | 0.77299299 | 6641.01 | $5,133 | $50.00 | 0.7726 | +0.05% | 0 min |

_Entries expire after 6 h (`pending_ttl_h`): a breakout trigger from 6 hours ago is not the same trade, it is just an old order._

## Positions (4)

| symbol | qty | entry | mark | P&L | stop | target | R held |
|---|---|---|---|---|---|---|---|
| AVAX/USD | 2895.98 | 5.579828 | 5.708 | $371.18 | 5.55393 | 5.6186749 | +4.95R |
| BTC/USD | 0.0148865 | 48624 | 47119 | $-22.40 | 45265.244 | 49965.24 | -0.45R |
| DOGE/USD | 125471 | 0.04780057 | 0.04973 | $242.09 | 0.04700357 | 0.04899609 | +2.42R |
| SOL/USD | 13.6935 | 61.578792 | 58.8 | $-38.05 | 57.927416 | 63.202283 | -0.76R |

## Last 12 signals (1897 ever logged)

| time | symbol | skill | score | entry | stop | target | size | outcome |
|---|---|---|---|---|---|---|---|---|
| 12-23 09:30 | AVAX/USD | C-H1-three-outside-up | 5/5 | 5.7322206 | 5.6634484 | 5.8353789 | $62.00 | not fired (guard/duplicate) |
| 12-23 09:30 | AVAX/USD | C-H1-tweezer-bottom | 5/5 | 5.7322206 | 5.6634484 | 5.8353789 | $62.00 | not fired (guard/duplicate) |
| 12-23 09:30 | AVAX/USD | C-H1-bull-engulfing | 5/5 | 5.7322206 | 5.6634484 | 5.8353789 | $62.00 | not fired (guard/duplicate) |
| 12-23 09:30 | BCH/USD | C-H1-tweezer-top | 3/5 | 179.6916 | 181.871 | 176.42251 | $50.00 | paper-graded (spot cannot short) |
| 12-23 09:30 | LTC/USD | S13-ichimoku-short | 3/5 | 42.009629 | 42.455741 | 40.911232 | $50.00 | paper-graded (spot cannot short) |
| 12-23 09:30 | ADA/USD | C-H1-bull-engulfing | 5/5 | 0.12757354 | 0.12526614 | 0.13103465 | $62.00 | order placed |
| 12-23 09:30 | DOGE/USD | C-H1-three-inside-up | 5/5 | 0.04971697 | 0.04894257 | 0.05087857 | $62.00 | not fired (guard/duplicate) |
| 12-23 09:30 | DOGE/USD | C-H1-morning-star | 5/5 | 0.04971697 | 0.04894257 | 0.05087857 | $62.00 | not fired (guard/duplicate) |
| 12-23 09:30 | DOGE/USD | C-H1-bull-engulfing | 5/5 | 0.04971697 | 0.04894257 | 0.05087857 | $62.00 | not fired (guard/duplicate) |
| 12-23 09:30 | SOL/USD | C-H1-marubozu | 5/5 | 59.308095 | 58.314762 | 60.798094 | $62.00 | not fired (guard/duplicate) |
| 12-23 09:30 | SOL/USD | S18-rsi2-long | 4/5 | 58.98 | 58.04286 | 60.151425 | $50.00 | not fired (guard/duplicate) |
| 12-23 09:30 | XRP/USD | C-M15-three-outside-down | 4/5 | 0.76863801 | 0.77465499 | 0.75961253 | $50.00 | paper-graded (spot cannot short) |

## Accuracy so far

34 graded outcomes (15 win / 17 loss / 2 scratch) · win rate 47% · avg -0.10R · sizing today: score 3 -> $50.00 · score 4 -> $50.00 · score 5 -> $62.00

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
