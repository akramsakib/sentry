# Sentry — live status

_Written by the bot at the end of every cycle. Never edited by hand — if it disagrees with `journal.md`, the journal is right._

**2026-12-29 03:34 UTC** · venue `shadow-ledger(okx-no-key)` → shadow book (paper) · cash $-122,872.36 · equity $73,021.25

_Venue cost: 0.02 % maker / 0.05 % taker per side · **$1,029.71 paid on this book to date** · every graded R is net of it · live orders refused when the fee costs more than 0.25R of the trade's own risk_

## Orders resting on the book now (4)

| symbol | order | trigger | size | notional | risk | tape | to trigger | age |
|---|---|---|---|---|---|---|---|---|
| ETH/USD | buy_stop | 1580.3111 | 1.58211 | $2,500 | $50.00 | 1578.24 | +0.13% | 0 min |
| ETH/USD | buy_stop | 1578.6307 | 5.46889 | $8,633 | $50.00 | 1578.24 | +0.02% | 0 min |
| XRP/USD | buy_stop | 0.77450895 | 5191.4 | $4,021 | $50.00 | 0.7704 | +0.53% | 0 min |
| XRP/USD | buy_stop | 0.7704 | 13129 | $10,115 | $62.00 | 0.7704 | +0.00% | 0 min |

_Entries expire after 6 h (`pending_ttl_h`): a breakout trigger from 6 hours ago is not the same trade, it is just an old order._

## Positions (2)

| symbol | qty | entry | mark | P&L | stop | target | R held |
|---|---|---|---|---|---|---|---|
| BTC/USD | 0.0148865 | 48624 | 48959.36 | $4.99 | 45265.244 | 49965.24 | +0.10R |
| SOL/USD | 13.6935 | 61.578792 | 60.09 | $-20.39 | 57.927416 | 63.202283 | -0.41R |

## Last 12 signals (2190 ever logged)

| time | symbol | skill | score | entry | stop | target | size | outcome |
|---|---|---|---|---|---|---|---|---|
| 12-29 03:34 | BCH/USD | S4-band-fade-short | 3/5 | 185.54445 | 187.64739 | 181.9045 | $50.00 | paper-graded (spot cannot short) |
| 12-29 03:34 | LTC/USD | S1-pullback-short | 4/5 | 40.110731 | 40.13127 | 40.079923 | $50.00 | paper-graded (spot cannot short) |
| 12-29 03:34 | ADA/USD | S21-pivot-S1-short | 4/5 | 0.12494479 | 0.12813333 | 0.11893333 | $50.00 | paper-graded (spot cannot short) |
| 12-29 03:34 | SOL/USD | C-M15-bull-engulfing | 3/5 | 60.132666 | 59.838334 | 60.574164 | $50.00 | not fired (guard/duplicate) |
| 12-29 03:34 | SOL/USD | C-H1-bull-harami | 3/5 | 60.222666 | 59.458334 | 61.369164 | $50.00 | not fired (guard/duplicate) |
| 12-29 03:34 | SOL/USD | C-H1-tweezer-bottom | 3/5 | 60.222666 | 59.458334 | 61.369164 | $50.00 | not fired (guard/duplicate) |
| 12-29 03:34 | SOL/USD | S13-ichimoku-long | 4/5 | 60.168999 | 58.937001 | 61.248659 | $50.00 | not fired (guard/duplicate) |
| 12-29 03:34 | XRP/USD | C-M15-marubozu | 5/5 | 0.77000895 | 0.76567763 | 0.77650593 | $62.00 | order placed |
| 12-29 03:34 | XRP/USD | C-H1-tweezer-bottom | 3/5 | 0.77450895 | 0.76487763 | 0.78895593 | $50.00 | order placed |
| 12-29 03:34 | ETH/USD | C-M15-marubozu | 4/5 | 1578.6307 | 1569.4881 | 1592.3447 | $50.00 | order placed |
| 12-29 03:34 | ETH/USD | S23-upthrust-short | 3/5 | 1564.6793 | 1588.4519 | 1528.0238 | $50.00 | paper-graded (spot cannot short) |
| 12-29 03:34 | ETH/USD | S13-ichimoku-long | 4/5 | 1580.3111 | 1548.7078 | 1608.6165 | $50.00 | order placed |

## Accuracy so far

40 graded outcomes (19 win / 19 loss / 2 scratch) · win rate 50% · avg +0.49R · sizing today: score 3 -> $50.00 · score 4 -> $50.00 · score 5 -> $62.00

_Risk per trade is this bot's own decision: it scales with the accuracy it has demonstrated on its own fills, bounded by `min_risk`/`max_risk`, then by `live_max_risk` on a live venue._

## This cycle: 4 new order(s), 10 symbols scanned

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
