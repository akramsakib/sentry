# Sentry — live status

_Written by the bot at the end of every cycle. Never edited by hand — if it disagrees with `journal.md`, the journal is right._

**2026-12-24 08:13 UTC** · venue `shadow-ledger(okx-no-key)` → shadow book (paper) · cash $-110,504.85 · equity $77,132.01

_Venue cost: 0.02 % maker / 0.05 % taker per side · **$906.11 paid on this book to date** · every graded R is net of it · live orders refused when the fee costs more than 0.25R of the trade's own risk_

## Orders resting on the book now (1)

| symbol | order | trigger | size | notional | risk | tape | to trigger | age |
|---|---|---|---|---|---|---|---|---|
| ETH/USD | buy_stop | 1562.2293 | 1.9957 | $3,118 | $100.00 | 1553.54 | +0.56% | 0 min |

_Entries expire after 6 h (`pending_ttl_h`): a breakout trigger from 6 hours ago is not the same trade, it is just an old order._

## Positions (5)

| symbol | qty | entry | mark | P&L | stop | target | R held |
|---|---|---|---|---|---|---|---|
| AVAX/USD | 2895.98 | 5.579828 | 5.946 | $1,060.43 | 5.55393 | 5.6186749 | +14.14R |
| BTC/USD | 0.0148865 | 48624 | 47906.55 | $-10.68 | 45265.244 | 49965.24 | -0.21R |
| DOGE/USD | 125471 | 0.04780057 | 0.05032 | $316.11 | 0.04700357 | 0.04899609 | +3.16R |
| SOL/USD | 13.6935 | 61.578792 | 59.93 | $-22.58 | 57.927416 | 63.202283 | -0.45R |
| XRP/USD | 10651.9 | 0.76349828 | 0.7919 | $302.53 | 0.75880429 | 0.77053928 | +6.05R |

## Last 12 signals (1963 ever logged)

| time | symbol | skill | score | entry | stop | target | size | outcome |
|---|---|---|---|---|---|---|---|---|
| 12-24 08:13 | AVAX/USD | S23-upthrust-short | 4/5 | 5.8446903 | 5.9102743 | 5.7450656 | $100.00 | not fired (guard/duplicate) |
| 12-24 08:13 | AVAX/USD | S13-ichimoku-long | 3/5 | 5.9459646 | 5.7175709 | 6.0548136 | $75.00 | not fired (guard/duplicate) |
| 12-24 08:13 | AVAX/USD | S18-ma-revert-short | 3/5 | 5.938 | 5.9910971 | 5.8005893 | $75.00 | not fired (guard/duplicate) |
| 12-24 08:13 | AVAX/USD | S4-band-fade-short | 3/5 | 5.9423636 | 5.9698582 | 5.7758 | $75.00 | not fired (guard/duplicate) |
| 12-24 08:13 | BCH/USD | C-H1-bear-harami | 4/5 | 183.03168 | 184.50579 | 180.82051 | $100.00 | paper-graded (spot cannot short) |
| 12-24 08:13 | BCH/USD | S23-upthrust-short | 4/5 | 183.03168 | 184.50579 | 180.83142 | $100.00 | paper-graded (spot cannot short) |
| 12-24 08:13 | LTC/USD | C-M15-three-outside-down | 4/5 | 42.239523 | 42.581192 | 41.727019 | $100.00 | paper-graded (spot cannot short) |
| 12-24 08:13 | LTC/USD | C-M15-tweezer-top | 4/5 | 42.239523 | 42.581192 | 41.727019 | $100.00 | paper-graded (spot cannot short) |
| 12-24 08:13 | LTC/USD | S23-upthrust-short | 3/5 | 42.179523 | 42.741192 | 41.321329 | $75.00 | paper-graded (spot cannot short) |
| 12-24 08:13 | ADA/USD | C-H1-tweezer-top | 4/5 | 0.12807553 | 0.12961117 | 0.12577208 | $100.00 | paper-graded (spot cannot short) |
| 12-24 08:13 | ADA/USD | S23-upthrust-short | 4/5 | 0.12807553 | 0.12961117 | 0.12574299 | $100.00 | paper-graded (spot cannot short) |
| 12-24 08:13 | DOGE/USD | C-H1-tweezer-top | 4/5 | 0.04984486 | 0.05046286 | 0.04891785 | $100.00 | not fired (guard/duplicate) |

## Accuracy so far

34 graded outcomes (15 win / 17 loss / 2 scratch) · win rate 47% · avg -0.10R · sizing today: score 3 -> $75.00 · score 4 -> $100.00 · score 5 -> $125.00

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
