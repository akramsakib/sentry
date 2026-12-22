# Sentry — live status

_Written by the bot at the end of every cycle. Never edited by hand — if it disagrees with `journal.md`, the journal is right._

**2026-12-22 03:33 UTC** · venue `shadow-ledger(okx-no-key)` → shadow book (paper) · cash $-76,023.26 · equity $71,177.04

_Venue cost: 0.02 % maker / 0.05 % taker per side · **$862.49 paid on this book to date** · every graded R is net of it · live orders refused when the fee costs more than 0.25R of the trade's own risk_

## Orders resting on the book now (3)

| symbol | order | trigger | size | notional | risk | tape | to trigger | age |
|---|---|---|---|---|---|---|---|---|
| BTC/USD | buy_stop | 45809.413 | 0.205468 | $9,412 | $100.00 | 45645.4 | +0.36% | 0 min |
| SOL/USD | buy_stop | 58.11 | 58.881 | $3,422 | $100.00 | 57.98 | +0.22% | 289 min |
| XRP/USD | buy_stop | 0.7561 | 5120.49 | $3,872 | $75.00 | 0.756 | +0.01% | 289 min |

_Entries expire after 6 h (`pending_ttl_h`): a breakout trigger from 6 hours ago is not the same trade, it is just an old order._

## Positions (3)

| symbol | qty | entry | mark | P&L | stop | target | R held |
|---|---|---|---|---|---|---|---|
| ADA/USD | 10526.3 | 0.1347 | 0.12642 | $-87.16 | 0.1252 | 0.151 | -0.87R |
| ETH/USD | 0.752377 | 1412.2012 | 1504.99 | $69.81 | 1312.5171 | 1561.7273 | +0.93R |
| LTC/USD | 386.383 | 41.772517 | 41.913 | $54.28 | 41.513707 | 42.160733 | +0.54R |

## Last 12 signals (1821 ever logged)

| time | symbol | skill | score | entry | stop | target | size | outcome |
|---|---|---|---|---|---|---|---|---|
| 12-22 03:33 | AVAX/USD | S13-ichimoku-short | 3/5 | 5.7463882 | 5.8407235 | 5.6560275 | $75.00 | paper-graded (spot cannot short) |
| 12-22 03:33 | BCH/USD | S18-ma-revert-short | 3/5 | 183.4 | 185.38805 | 177.24766 | $75.00 | paper-graded (spot cannot short) |
| 12-22 03:33 | BCH/USD | S4-band-fade-short | 4/5 | 181.08467 | 184.59283 | 175.898 | $100.00 | paper-graded (spot cannot short) |
| 12-22 03:33 | LTC/USD | C-H1-three-outside-up | 5/5 | 41.950113 | 41.359718 | 42.835705 | $125.00 | not fired (guard/duplicate) |
| 12-22 03:33 | ADA/USD | C-M15-three-outside-up | 5/5 | 0.127016 | 0.12560999 | 0.12912502 | $125.00 | not fired (guard/duplicate) |
| 12-22 03:33 | ADA/USD | C-M15-tweezer-bottom | 5/5 | 0.127016 | 0.12560999 | 0.12912502 | $125.00 | not fired (guard/duplicate) |
| 12-22 03:33 | ADA/USD | C-M15-bull-engulfing | 5/5 | 0.127016 | 0.12560999 | 0.12912502 | $125.00 | not fired (guard/duplicate) |
| 12-22 03:33 | ADA/USD | C-H1-tweezer-bottom | 4/5 | 0.125916 | 0.12470999 | 0.12772502 | $100.00 | not fired (guard/duplicate) |
| 12-22 03:33 | DOGE/USD | S13-ichimoku-short | 3/5 | 0.04787519 | 0.04800962 | 0.04698947 | $75.00 | paper-graded (spot cannot short) |
| 12-22 03:33 | ETH/USD | C-M15-bull-engulfing | 4/5 | 1516.4929 | 1498.3727 | 1543.6733 | $100.00 | not fired (guard/duplicate) |
| 12-22 03:33 | ETH/USD | C-H1-three-outside-up | 4/5 | 1492.4029 | 1472.2827 | 1522.5833 | $100.00 | not fired (guard/duplicate) |
| 12-22 03:33 | BTC/USD | C-M15-tweezer-bottom | 4/5 | 45809.413 | 45322.718 | 46539.455 | $100.00 | order placed |

## Accuracy so far

31 graded outcomes (14 win / 15 loss / 2 scratch) · win rate 48% · avg -0.09R · sizing today: score 3 -> $75.00 · score 4 -> $100.00 · score 5 -> $125.00

_Risk per trade is this bot's own decision: it scales with the accuracy it has demonstrated on its own fills, bounded by `min_risk`/`max_risk`, then by `live_max_risk` on a live venue._

## This cycle: 1 new order(s), 10 symbols scanned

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
