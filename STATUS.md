# Sentry — live status

_Written by the bot at the end of every cycle. Never edited by hand — if it disagrees with `journal.md`, the journal is right._

**2026-12-23 02:53 UTC** · venue `shadow-ledger(okx-no-key)` → shadow book (paper) · cash $-95,755.71 · equity $71,758.43

_Venue cost: 0.02 % maker / 0.05 % taker per side · **$898.74 paid on this book to date** · every graded R is net of it · live orders refused when the fee costs more than 0.25R of the trade's own risk_

## Orders resting on the book now (2)

| symbol | order | trigger | size | notional | risk | tape | to trigger | age |
|---|---|---|---|---|---|---|---|---|
| ETH/USD | buy_stop | 1525.5384 | 2.83687 | $4,328 | $50.00 | 1513.04 | +0.83% | 0 min |
| ETH/USD | buy_stop | 1522.34 | 2.37636 | $3,618 | $50.00 | 1513.04 | +0.61% | 0 min |

_Entries expire after 6 h (`pending_ttl_h`): a breakout trigger from 6 hours ago is not the same trade, it is just an old order._

## Positions (4)

| symbol | qty | entry | mark | P&L | stop | target | R held |
|---|---|---|---|---|---|---|---|
| AVAX/USD | 2895.98 | 5.579828 | 5.698 | $342.22 | 5.55393 | 5.6186749 | +4.56R |
| BTC/USD | 0.0148865 | 48624 | 47115.03 | $-22.46 | 45265.244 | 49965.24 | -0.45R |
| DOGE/USD | 125471 | 0.04780057 | 0.04944 | $205.70 | 0.04700357 | 0.04899609 | +2.06R |
| SOL/USD | 13.6935 | 61.578792 | 58.61 | $-40.65 | 57.927416 | 63.202283 | -0.81R |

## Last 12 signals (1884 ever logged)

| time | symbol | skill | score | entry | stop | target | size | outcome |
|---|---|---|---|---|---|---|---|---|
| 12-23 02:53 | AVAX/USD | C-M15-homing-pigeon | 4/5 | 5.7232026 | 5.6499936 | 5.833016 | $50.00 | not fired (guard/duplicate) |
| 12-23 02:53 | BCH/USD | S21-pivot-S1-short | 4/5 | 179.63183 | 184.27333 | 171.14333 | $50.00 | paper-graded (spot cannot short) |
| 12-23 02:53 | LTC/USD | C-M15-evening-star | 3/5 | 41.2584 | 41.864 | 40.35 | $50.00 | paper-graded (spot cannot short) |
| 12-23 02:53 | DOGE/USD | C-H1-marubozu | 3/5 | 0.0500223 | 0.05145424 | 0.04787439 | $50.00 | not fired (guard/duplicate) |
| 12-23 02:53 | SOL/USD | C-M15-homing-pigeon | 3/5 | 58.741249 | 57.951878 | 59.925306 | $50.00 | not fired (guard/duplicate) |
| 12-23 02:53 | XRP/USD | S21-pivot-S1-short | 4/5 | 0.76740108 | 0.78483333 | 0.73543333 | $50.00 | paper-graded (spot cannot short) |
| 12-23 02:53 | ETH/USD | C-M15-homing-pigeon | 3/5 | 1519.9422 | 1501.2994 | 1547.9065 | $50.00 | order placed |
| 12-23 02:53 | ETH/USD | S13-ichimoku-long | 4/5 | 1525.5384 | 1507.9133 | 1569.2492 | $50.00 | order placed |
| 12-23 02:53 | BTC/USD | S13-ichimoku-long | 3/5 | 47328.69 | 46895.271 | 48682.915 | $50.00 | not fired (guard/duplicate) |
| 12-22 22:30 | AVAX/USD | C-M15-three-soldiers | 4/5 | 5.9222243 | 5.8214393 | 6.0734019 | $50.00 | not fired (guard/duplicate) |
| 12-22 22:30 | AVAX/USD | C-H1-marubozu | 5/5 | 5.7522243 | 5.5694393 | 6.0264019 | $62.00 | not fired (guard/duplicate) |
| 12-22 22:30 | AVAX/USD | S18-ma-revert-short | 3/5 | 5.909 | 5.971243 | 5.6763089 | $50.00 | not fired (guard/duplicate) |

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
