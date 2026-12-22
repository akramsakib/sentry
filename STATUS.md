# Sentry — live status

_Written by the bot at the end of every cycle. Never edited by hand — if it disagrees with `journal.md`, the journal is right._

**2026-12-22 22:30 UTC** · venue `shadow-ledger(okx-no-key)` → shadow book (paper) · cash $-96,300.27 · equity $79,560.70

_Venue cost: 0.02 % maker / 0.05 % taker per side · **$897.30 paid on this book to date** · every graded R is net of it · live orders refused when the fee costs more than 0.25R of the trade's own risk_

## Orders resting on the book now (3)

| symbol | order | trigger | size | notional | risk | tape | to trigger | age |
|---|---|---|---|---|---|---|---|---|
| BTC/USD | buy_stop | 48708.514 | 0.0160175 | $780 | $50.00 | 48624 | +0.17% | 0 min |
| BTC/USD | buy_stop | 48624 | 0.0148865 | $724 | $50.00 | 48624 | +0.00% | 0 min |
| SOL/USD | buy_stop | 61.578792 | 13.6935 | $843 | $50.00 | 61.46 | +0.19% | 0 min |

_Entries expire after 6 h (`pending_ttl_h`): a breakout trigger from 6 hours ago is not the same trade, it is just an old order._

## Positions (3)

| symbol | qty | entry | mark | P&L | stop | target | R held |
|---|---|---|---|---|---|---|---|
| AVAX/USD | 2895.98 | 5.579828 | 5.928 | $1,008.30 | 5.55393 | 5.6186749 | +13.44R |
| DOGE/USD | 125471 | 0.04780057 | 0.05165 | $482.99 | 0.04700357 | 0.04899609 | +4.83R |
| ETH/USD | 0.752377 | 1412.2012 | 1568.79 | $117.81 | 1312.5171 | 1561.7273 | +1.57R |

## Last 12 signals (1875 ever logged)

| time | symbol | skill | score | entry | stop | target | size | outcome |
|---|---|---|---|---|---|---|---|---|
| 12-22 22:30 | AVAX/USD | C-M15-three-soldiers | 4/5 | 5.9222243 | 5.8214393 | 6.0734019 | $50.00 | not fired (guard/duplicate) |
| 12-22 22:30 | AVAX/USD | C-H1-marubozu | 5/5 | 5.7522243 | 5.5694393 | 6.0264019 | $62.00 | not fired (guard/duplicate) |
| 12-22 22:30 | AVAX/USD | S18-ma-revert-short | 3/5 | 5.909 | 5.971243 | 5.6763089 | $50.00 | not fired (guard/duplicate) |
| 12-22 22:30 | AVAX/USD | S4-band-fade-short | 4/5 | 5.806455 | 5.9463458 | 5.66305 | $50.00 | not fired (guard/duplicate) |
| 12-22 22:30 | LINK/USD | S18-ma-revert-short | 3/5 | 7.99 | 8.0843953 | 7.6509687 | $50.00 | paper-graded (spot cannot short) |
| 12-22 22:30 | LINK/USD | S4-band-fade-short | 4/5 | 7.838988 | 8.0466372 | 7.6207 | $50.00 | paper-graded (spot cannot short) |
| 12-22 22:30 | ADA/USD | S18-ma-revert-short | 3/5 | 0.1315 | 0.13318727 | 0.12507276 | $50.00 | paper-graded (spot cannot short) |
| 12-22 22:30 | ADA/USD | S4-band-fade-short | 4/5 | 0.12841503 | 0.13251236 | 0.124585 | $50.00 | paper-graded (spot cannot short) |
| 12-22 22:30 | DOGE/USD | C-H1-three-soldiers | 4/5 | 0.05038846 | 0.04807886 | 0.05385285 | $50.00 | not fired (guard/duplicate) |
| 12-22 22:30 | DOGE/USD | C-H1-marubozu | 4/5 | 0.05038846 | 0.04807886 | 0.05385285 | $50.00 | not fired (guard/duplicate) |
| 12-22 22:30 | DOGE/USD | S22-rsi-bull-div | 4/5 | 0.05217846 | 0.04689886 | 0.06009785 | $50.00 | not fired (guard/duplicate) |
| 12-22 22:30 | DOGE/USD | S13-ichimoku-long | 4/5 | 0.05172268 | 0.04827463 | 0.05312603 | $50.00 | not fired (guard/duplicate) |

## Accuracy so far

33 graded outcomes (14 win / 17 loss / 2 scratch) · win rate 45% · avg -0.15R · sizing today: score 3 -> $50.00 · score 4 -> $50.00 · score 5 -> $62.00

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
