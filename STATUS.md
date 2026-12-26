# Sentry — live status

_Written by the bot at the end of every cycle. Never edited by hand — if it disagrees with `journal.md`, the journal is right._

**2026-12-26 00:32 UTC** · venue `shadow-ledger(okx-no-key)` → shadow book (paper) · cash $-130,277.30 · equity $79,512.21

_Venue cost: 0.02 % maker / 0.05 % taker per side · **$936.57 paid on this book to date** · every graded R is net of it · live orders refused when the fee costs more than 0.25R of the trade's own risk_

## Orders resting on the book now (1)

| symbol | order | trigger | size | notional | risk | tape | to trigger | age |
|---|---|---|---|---|---|---|---|---|
| LTC/USD | buy_stop | 42.36847 | 424.238 | $17,974 | $125.00 | 42.28 | +0.21% | 0 min |

_Entries expire after 6 h (`pending_ttl_h`): a breakout trigger from 6 hours ago is not the same trade, it is just an old order._

## Positions (5)

| symbol | qty | entry | mark | P&L | stop | target | R held |
|---|---|---|---|---|---|---|---|
| AVAX/USD | 2895.98 | 5.579828 | 5.919 | $982.24 | 5.55393 | 5.6186749 | +13.10R |
| BTC/USD | 0.0148865 | 48624 | 49902.08 | $19.03 | 45265.244 | 49965.24 | +0.38R |
| ETH/USD | 5.49877 | 1546.7664 | 1587.48 | $223.87 | 1524.034 | 1580.8649 | +1.79R |
| SOL/USD | 13.6935 | 61.578792 | 61.3 | $-3.82 | 57.927416 | 63.202283 | -0.08R |
| XRP/USD | 10651.9 | 0.76349828 | 0.8176 | $576.29 | 0.75880429 | 0.77053928 | +11.53R |

## Last 12 signals (2038 ever logged)

| time | symbol | skill | score | entry | stop | target | size | outcome |
|---|---|---|---|---|---|---|---|---|
| 12-26 00:32 | AVAX/USD | C-M15-evening-star | 4/5 | 5.9034903 | 5.9422743 | 5.8453143 | $100.00 | not fired (guard/duplicate) |
| 12-26 00:32 | AVAX/USD | C-M15-marubozu | 4/5 | 5.9034903 | 5.9422743 | 5.8453143 | $100.00 | not fired (guard/duplicate) |
| 12-26 00:32 | AVAX/USD | S13-ichimoku-short | 3/5 | 5.8932354 | 5.9900291 | 5.8007864 | $75.00 | not fired (guard/duplicate) |
| 12-26 00:32 | BCH/USD | S23-upthrust-short | 3/5 | 186.28943 | 189.02141 | 182.07883 | $75.00 | paper-graded (spot cannot short) |
| 12-26 00:32 | LTC/USD | C-M15-morning-star | 5/5 | 42.36847 | 42.073824 | 42.810439 | $125.00 | order placed |
| 12-26 00:32 | LINK/USD | C-M15-evening-star | 3/5 | 7.911317 | 7.9637075 | 7.8327311 | $75.00 | paper-graded (spot cannot short) |
| 12-26 00:32 | ADA/USD | C-M15-evening-star | 4/5 | 0.12967482 | 0.13091294 | 0.12781766 | $100.00 | paper-graded (spot cannot short) |
| 12-26 00:32 | ADA/USD | C-M15-marubozu | 4/5 | 0.12967482 | 0.13091294 | 0.12781766 | $100.00 | paper-graded (spot cannot short) |
| 12-26 00:32 | ADA/USD | C-H1-bear-harami | 3/5 | 0.12907482 | 0.13111294 | 0.12601766 | $75.00 | paper-graded (spot cannot short) |
| 12-26 00:32 | ADA/USD | S13-ichimoku-short | 3/5 | 0.12991224 | 0.13167553 | 0.12734615 | $75.00 | paper-graded (spot cannot short) |
| 12-26 00:32 | DOGE/USD | C-M15-marubozu | 4/5 | 0.04997395 | 0.05041513 | 0.04931218 | $100.00 | paper-graded (spot cannot short) |
| 12-26 00:32 | SOL/USD | C-M15-marubozu | 4/5 | 61.067948 | 61.480131 | 60.449672 | $100.00 | not fired (guard/duplicate) |

## Accuracy so far

35 graded outcomes (16 win / 17 loss / 2 scratch) · win rate 48% · avg +0.01R · sizing today: score 3 -> $75.00 · score 4 -> $100.00 · score 5 -> $125.00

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
