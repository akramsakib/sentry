# Sentry — live status

_Written by the bot at the end of every cycle. Never edited by hand — if it disagrees with `journal.md`, the journal is right._

**2026-12-30 00:28 UTC** · venue `shadow-ledger(okx-no-key)` → shadow book (paper) · cash $-142,891.32 · equity $68,269.09

_Venue cost: 0.02 % maker / 0.05 % taker per side · **$1,035.40 paid on this book to date** · every graded R is net of it · live orders refused when the fee costs more than 0.25R of the trade's own risk_

## Orders resting on the book now (3)

| symbol | order | trigger | size | notional | risk | tape | to trigger | age |
|---|---|---|---|---|---|---|---|---|
| ADA/USD | buy_stop | 0.123 | 50744.4 | $6,242 | $50.00 | 0.1226 | +0.33% | 0 min |
| ADA/USD | buy_stop | 0.123 | 50744.4 | $6,242 | $50.00 | 0.1226 | +0.33% | 0 min |
| LTC/USD | buy_stop | 39.430226 | 199.37 | $7,861 | $50.00 | 39.37 | +0.15% | 0 min |

_Entries expire after 6 h (`pending_ttl_h`): a breakout trigger from 6 hours ago is not the same trade, it is just an old order._

## Positions (3)

| symbol | qty | entry | mark | P&L | stop | target | R held |
|---|---|---|---|---|---|---|---|
| BTC/USD | 0.0148865 | 48624 | 48056.52 | $-8.45 | 45265.244 | 49965.24 | -0.17R |
| DOGE/USD | 149786 | 0.0460368 | 0.04627 | $34.93 | 0.04570299 | 0.04653753 | +0.70R |
| SOL/USD | 13.6935 | 61.578792 | 59.38 | $-30.11 | 57.927416 | 63.202283 | -0.60R |

## Last 12 signals (2240 ever logged)

| time | symbol | skill | score | entry | stop | target | size | outcome |
|---|---|---|---|---|---|---|---|---|
| 12-30 00:28 | AVAX/USD | C-H1-bear-harami | 4/5 | 5.4807886 | 5.5475286 | 5.3806786 | $50.00 | paper-graded (spot cannot short) |
| 12-30 00:28 | AVAX/USD | S13-ichimoku-short | 4/5 | 5.4896829 | 5.5916343 | 5.4033487 | $50.00 | paper-graded (spot cannot short) |
| 12-30 00:28 | BCH/USD | C-H1-bear-harami | 3/5 | 178.43141 | 180.24147 | 175.71631 | $50.00 | paper-graded (spot cannot short) |
| 12-30 00:28 | BCH/USD | C-H1-tweezer-top | 3/5 | 178.43141 | 180.24147 | 175.71631 | $50.00 | paper-graded (spot cannot short) |
| 12-30 00:28 | BCH/USD | S13-ichimoku-short | 3/5 | 178.92712 | 182.99577 | 175.88102 | $50.00 | paper-graded (spot cannot short) |
| 12-30 00:28 | LTC/USD | C-M15-bull-engulfing | 4/5 | 39.430226 | 39.179436 | 39.80641 | $50.00 | order placed |
| 12-30 00:28 | LTC/USD | C-H1-bear-harami | 4/5 | 39.459774 | 40.020564 | 38.61859 | $50.00 | paper-graded (spot cannot short) |
| 12-30 00:28 | LINK/USD | S13-ichimoku-short | 4/5 | 7.3964596 | 7.5700808 | 7.2524074 | $50.00 | paper-graded (spot cannot short) |
| 12-30 00:28 | ADA/USD | C-M15-bull-harami | 3/5 | 0.12271413 | 0.12201467 | 0.12376332 | $50.00 | order placed |
| 12-30 00:28 | ADA/USD | C-M15-tweezer-bottom | 3/5 | 0.12271413 | 0.12201467 | 0.12376332 | $50.00 | order placed |
| 12-30 00:28 | DOGE/USD | C-M15-tweezer-bottom | 3/5 | 0.04630049 | 0.04610876 | 0.04658809 | $50.00 | not fired (guard/duplicate) |
| 12-30 00:28 | DOGE/USD | S1-pullback-short | 4/5 | 0.04643229 | 0.04653124 | 0.04628386 | $50.00 | not fired (guard/duplicate) |

## Accuracy so far

40 graded outcomes (19 win / 19 loss / 2 scratch) · win rate 50% · avg +0.49R · sizing today: score 3 -> $75.00 · score 4 -> $100.00 · score 5 -> $125.00

_Risk per trade is this bot's own decision: it scales with the accuracy it has demonstrated on its own fills, bounded by `min_risk`/`max_risk`, then by `live_max_risk` on a live venue._

## This cycle: 3 new order(s), 10 symbols scanned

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
