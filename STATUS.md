# Sentry — live status

_Written by the bot at the end of every cycle. Never edited by hand — if it disagrees with `journal.md`, the journal is right._

**2026-12-25 15:10 UTC** · venue `shadow-ledger(okx-no-key)` → shadow book (paper) · cash $-130,277.30 · equity $77,717.65

_Venue cost: 0.02 % maker / 0.05 % taker per side · **$927.58 paid on this book to date** · every graded R is net of it · live orders refused when the fee costs more than 0.25R of the trade's own risk_

## Orders resting on the book now (1)

| symbol | order | trigger | size | notional | risk | tape | to trigger | age |
|---|---|---|---|---|---|---|---|---|
| LTC/USD | buy_stop | 42.508024 | 184.133 | $7,827 | $100.00 | 42.28 | +0.54% | 0 min |

_Entries expire after 6 h (`pending_ttl_h`): a breakout trigger from 6 hours ago is not the same trade, it is just an old order._

## Positions (5)

| symbol | qty | entry | mark | P&L | stop | target | R held |
|---|---|---|---|---|---|---|---|
| AVAX/USD | 2895.98 | 5.579828 | 5.906 | $944.59 | 5.55393 | 5.6186749 | +12.59R |
| BTC/USD | 0.0148865 | 48624 | 49293.15 | $9.96 | 45265.244 | 49965.24 | +0.20R |
| ETH/USD | 5.49877 | 1546.7664 | 1569.92 | $127.32 | 1524.034 | 1580.8649 | +1.02R |
| SOL/USD | 13.6935 | 61.578792 | 60.86 | $-9.84 | 57.927416 | 63.202283 | -0.20R |
| XRP/USD | 10651.9 | 0.76349828 | 0.8109 | $504.92 | 0.75880429 | 0.77053928 | +10.10R |

## Last 12 signals (2009 ever logged)

| time | symbol | skill | score | entry | stop | target | size | outcome |
|---|---|---|---|---|---|---|---|---|
| 12-25 15:10 | BCH/USD | C-M15-evening-star | 5/5 | 185.71007 | 188.04482 | 182.20794 | $125.00 | paper-graded (spot cannot short) |
| 12-25 15:10 | LTC/USD | S23-spring-long | 4/5 | 42.508024 | 41.96494 | 43.338935 | $100.00 | order placed |
| 12-25 15:10 | XRP/USD | C-M15-evening-star | 5/5 | 0.81347026 | 0.82457434 | 0.79681414 | $125.00 | not fired (guard/duplicate) |
| 12-25 15:10 | XRP/USD | C-H1-evening-star | 5/5 | 0.81247026 | 0.82987434 | 0.78636414 | $125.00 | not fired (guard/duplicate) |
| 12-25 07:37 | AVAX/USD | C-M15-tweezer-top | 5/5 | 5.9623394 | 5.9906514 | 5.9198715 | $125.00 | not fired (guard/duplicate) |
| 12-25 07:37 | AVAX/USD | C-M15-marubozu | 5/5 | 5.9623394 | 5.9906514 | 5.9198715 | $125.00 | not fired (guard/duplicate) |
| 12-25 07:37 | AVAX/USD | C-H1-three-outside-up | 4/5 | 5.9986606 | 5.9373486 | 6.0906285 | $100.00 | not fired (guard/duplicate) |
| 12-25 07:37 | AVAX/USD | C-H1-tweezer-bottom | 4/5 | 5.9986606 | 5.9373486 | 6.0906285 | $100.00 | not fired (guard/duplicate) |
| 12-25 07:37 | LINK/USD | S23-upthrust-short | 3/5 | 7.8911895 | 7.9940263 | 7.7334611 | $75.00 | paper-graded (spot cannot short) |
| 12-25 07:37 | DOGE/USD | S25-session-break-long | 4/5 | 0.05024601 | 0.04986798 | 0.05088046 | $100.00 | order placed |
| 12-25 07:37 | SOL/USD | C-M15-bull-engulfing | 5/5 | 61.8861 | 61.46975 | 62.510626 | $125.00 | not fired (guard/duplicate) |
| 12-25 07:37 | SOL/USD | C-H1-three-outside-up | 5/5 | 61.8761 | 61.08975 | 63.055626 | $125.00 | not fired (guard/duplicate) |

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
