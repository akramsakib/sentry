# Sentry — live status

_Written by the bot at the end of every cycle. Never edited by hand — if it disagrees with `journal.md`, the journal is right._

**2026-12-27 01:40 UTC** · venue `shadow-ledger(okx-no-key)` → shadow book (paper) · cash $-86,035.24 · equity $74,954.48

_Venue cost: 0.02 % maker / 0.05 % taker per side · **$967.70 paid on this book to date** · every graded R is net of it · live orders refused when the fee costs more than 0.25R of the trade's own risk_

## Orders resting on the book now (3)

| symbol | order | trigger | size | notional | risk | tape | to trigger | age |
|---|---|---|---|---|---|---|---|---|
| ADA/USD | buy_stop | 0.12800946 | 92327.6 | $11,819 | $100.00 | 0.1265 | +1.19% | 203 min |
| DOGE/USD | buy_stop | 0.04926474 | 342947 | $16,895 | $100.00 | 0.04866 | +1.24% | 203 min |
| LINK/USD | buy_stop | 7.8263367 | 2142.32 | $16,767 | $100.00 | 7.793 | +0.43% | 0 min |

_Entries expire after 6 h (`pending_ttl_h`): a breakout trigger from 6 hours ago is not the same trade, it is just an old order._

## Positions (3)

| symbol | qty | entry | mark | P&L | stop | target | R held |
|---|---|---|---|---|---|---|---|
| BTC/USD | 0.0148865 | 48624 | 49230.37 | $9.03 | 45265.244 | 49965.24 | +0.18R |
| ETH/USD | 5.49877 | 1546.7664 | 1578.76 | $175.93 | 1524.034 | 1580.8649 | +1.41R |
| SOL/USD | 13.6935 | 61.578792 | 59.79 | $-24.49 | 57.927416 | 63.202283 | -0.49R |

## Last 12 signals (2081 ever logged)

| time | symbol | skill | score | entry | stop | target | size | outcome |
|---|---|---|---|---|---|---|---|---|
| 12-27 01:40 | AVAX/USD | C-M15-marubozu | 4/5 | 5.7031636 | 5.7345909 | 5.6560226 | $100.00 | paper-graded (spot cannot short) |
| 12-27 01:40 | LINK/USD | C-H1-morning-star | 4/5 | 7.8263367 | 7.7796583 | 7.8963542 | $100.00 | order placed |
| 12-27 01:40 | SOL/USD | S13-ichimoku-short | 3/5 | 59.731114 | 60.787773 | 58.926332 | $75.00 | not fired (guard/duplicate) |
| 12-27 01:40 | ETH/USD | C-H1-morning-star | 4/5 | 1580.2613 | 1570.9618 | 1594.2105 | $100.00 | not fired (guard/duplicate) |
| 12-27 01:40 | BTC/USD | C-H1-morning-star | 4/5 | 49382.045 | 49140.888 | 49743.781 | $100.00 | not fired (guard/duplicate) |
| 12-26 22:16 | ADA/USD | C-H1-tweezer-bottom | 4/5 | 0.12800946 | 0.12692636 | 0.12963411 | $100.00 | order placed |
| 12-26 22:16 | DOGE/USD | C-H1-tweezer-bottom | 4/5 | 0.04926474 | 0.04897315 | 0.04970212 | $100.00 | order placed |
| 12-26 22:16 | SOL/USD | C-H1-homing-pigeon | 4/5 | 60.340517 | 59.978709 | 60.883229 | $100.00 | not fired (guard/duplicate) |
| 12-26 22:16 | XRP/USD | C-M15-morning-star | 5/5 | 0.804037 | 0.8003575 | 0.80955626 | $125.00 | not fired (guard/duplicate) |
| 12-26 22:16 | XRP/USD | C-H1-homing-pigeon | 4/5 | 0.807937 | 0.8033575 | 0.81480626 | $100.00 | not fired (guard/duplicate) |
| 12-26 18:27 | BCH/USD | C-H1-tweezer-top | 3/5 | 184.94263 | 186.57343 | 182.49641 | $75.00 | paper-graded (spot cannot short) |
| 12-26 18:27 | SOL/USD | C-M15-homing-pigeon | 3/5 | 60.100573 | 59.878567 | 60.433583 | $75.00 | not fired (guard/duplicate) |

## Accuracy so far

37 graded outcomes (18 win / 17 loss / 2 scratch) · win rate 51% · avg +0.59R · sizing today: score 3 -> $75.00 · score 4 -> $100.00 · score 5 -> $125.00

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
