# Sentry — live status

_Written by the bot at the end of every cycle. Never edited by hand — if it disagrees with `journal.md`, the journal is right._

**2026-12-26 22:16 UTC** · venue `shadow-ledger(okx-no-key)` → shadow book (paper) · cash $-94,582.48 · equity $75,457.71

_Venue cost: 0.02 % maker / 0.05 % taker per side · **$963.42 paid on this book to date** · every graded R is net of it · live orders refused when the fee costs more than 0.25R of the trade's own risk_

## Orders resting on the book now (2)

| symbol | order | trigger | size | notional | risk | tape | to trigger | age |
|---|---|---|---|---|---|---|---|---|
| ADA/USD | buy_stop | 0.12800946 | 92327.6 | $11,819 | $100.00 | 0.127 | +0.79% | 0 min |
| DOGE/USD | buy_stop | 0.04926474 | 342947 | $16,895 | $100.00 | 0.04897 | +0.60% | 0 min |

_Entries expire after 6 h (`pending_ttl_h`): a breakout trigger from 6 hours ago is not the same trade, it is just an old order._

## Positions (4)

| symbol | qty | entry | mark | P&L | stop | target | R held |
|---|---|---|---|---|---|---|---|
| BTC/USD | 0.0148865 | 48624 | 49263.86 | $9.53 | 45265.244 | 49965.24 | +0.19R |
| ETH/USD | 5.49877 | 1546.7664 | 1575.05 | $155.53 | 1524.034 | 1580.8649 | +1.24R |
| SOL/USD | 13.6935 | 61.578792 | 59.97 | $-22.03 | 57.927416 | 63.202283 | -0.44R |
| XRP/USD | 10651.9 | 0.76349828 | 0.8037 | $428.23 | 0.75880429 | 0.77053928 | +8.56R |

## Last 12 signals (2076 ever logged)

| time | symbol | skill | score | entry | stop | target | size | outcome |
|---|---|---|---|---|---|---|---|---|
| 12-26 22:16 | ADA/USD | C-H1-tweezer-bottom | 4/5 | 0.12800946 | 0.12692636 | 0.12963411 | $100.00 | order placed |
| 12-26 22:16 | DOGE/USD | C-H1-tweezer-bottom | 4/5 | 0.04926474 | 0.04897315 | 0.04970212 | $100.00 | order placed |
| 12-26 22:16 | SOL/USD | C-H1-homing-pigeon | 4/5 | 60.340517 | 59.978709 | 60.883229 | $100.00 | not fired (guard/duplicate) |
| 12-26 22:16 | XRP/USD | C-M15-morning-star | 5/5 | 0.804037 | 0.8003575 | 0.80955626 | $125.00 | not fired (guard/duplicate) |
| 12-26 22:16 | XRP/USD | C-H1-homing-pigeon | 4/5 | 0.807937 | 0.8033575 | 0.81480626 | $100.00 | not fired (guard/duplicate) |
| 12-26 18:27 | BCH/USD | C-H1-tweezer-top | 3/5 | 184.94263 | 186.57343 | 182.49641 | $75.00 | paper-graded (spot cannot short) |
| 12-26 18:27 | SOL/USD | C-M15-homing-pigeon | 3/5 | 60.100573 | 59.878567 | 60.433583 | $75.00 | not fired (guard/duplicate) |
| 12-26 18:27 | SOL/USD | C-H1-bull-engulfing | 3/5 | 60.170573 | 59.768567 | 60.773583 | $75.00 | not fired (guard/duplicate) |
| 12-26 18:27 | XRP/USD | C-M15-tweezer-bottom | 4/5 | 0.8039473 | 0.80103174 | 0.80832064 | $100.00 | not fired (guard/duplicate) |
| 12-26 18:27 | ETH/USD | C-H1-tweezer-bottom | 4/5 | 1579.1602 | 1569.1995 | 1594.1013 | $100.00 | not fired (guard/duplicate) |
| 12-26 13:41 | DOGE/USD | C-M15-three-inside-up | 4/5 | 0.04939036 | 0.0489891 | 0.04999224 | $100.00 | order placed |
| 12-26 13:41 | DOGE/USD | C-M15-morning-star | 4/5 | 0.04939036 | 0.0489891 | 0.04999224 | $100.00 | order placed |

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
