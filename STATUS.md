# Sentry — live status

_Written by the bot at the end of every cycle. Never edited by hand — if it disagrees with `journal.md`, the journal is right._

**2026-12-25 07:37 UTC** · venue `shadow-ledger(okx-no-key)` → shadow book (paper) · cash $-130,277.30 · equity $79,742.45

_Venue cost: 0.02 % maker / 0.05 % taker per side · **$927.58 paid on this book to date** · every graded R is net of it · live orders refused when the fee costs more than 0.25R of the trade's own risk_

## Orders resting on the book now (1)

| symbol | order | trigger | size | notional | risk | tape | to trigger | age |
|---|---|---|---|---|---|---|---|---|
| DOGE/USD | buy_stop | 0.05024601 | 264529 | $13,292 | $100.00 | 0.05016 | +0.17% | 0 min |

_Entries expire after 6 h (`pending_ttl_h`): a breakout trigger from 6 hours ago is not the same trade, it is just an old order._

## Positions (5)

| symbol | qty | entry | mark | P&L | stop | target | R held |
|---|---|---|---|---|---|---|---|
| AVAX/USD | 2895.98 | 5.579828 | 5.965 | $1,115.45 | 5.55393 | 5.6186749 | +14.87R |
| BTC/USD | 0.0148865 | 48624 | 49603.25 | $14.58 | 45265.244 | 49965.24 | +0.29R |
| ETH/USD | 5.49877 | 1546.7664 | 1569.64 | $125.78 | 1524.034 | 1580.8649 | +1.01R |
| SOL/USD | 13.6935 | 61.578792 | 61.52 | $-0.81 | 57.927416 | 63.202283 | -0.02R |
| XRP/USD | 10651.9 | 0.76349828 | 0.8149 | $547.53 | 0.75880429 | 0.77053928 | +10.95R |

## Last 12 signals (2005 ever logged)

| time | symbol | skill | score | entry | stop | target | size | outcome |
|---|---|---|---|---|---|---|---|---|
| 12-25 07:37 | AVAX/USD | C-M15-tweezer-top | 5/5 | 5.9623394 | 5.9906514 | 5.9198715 | $125.00 | not fired (guard/duplicate) |
| 12-25 07:37 | AVAX/USD | C-M15-marubozu | 5/5 | 5.9623394 | 5.9906514 | 5.9198715 | $125.00 | not fired (guard/duplicate) |
| 12-25 07:37 | AVAX/USD | C-H1-three-outside-up | 4/5 | 5.9986606 | 5.9373486 | 6.0906285 | $100.00 | not fired (guard/duplicate) |
| 12-25 07:37 | AVAX/USD | C-H1-tweezer-bottom | 4/5 | 5.9986606 | 5.9373486 | 6.0906285 | $100.00 | not fired (guard/duplicate) |
| 12-25 07:37 | LINK/USD | S23-upthrust-short | 3/5 | 7.8911895 | 7.9940263 | 7.7334611 | $75.00 | paper-graded (spot cannot short) |
| 12-25 07:37 | DOGE/USD | S25-session-break-long | 4/5 | 0.05024601 | 0.04986798 | 0.05088046 | $100.00 | order placed |
| 12-25 07:37 | SOL/USD | C-M15-bull-engulfing | 5/5 | 61.8861 | 61.46975 | 62.510626 | $125.00 | not fired (guard/duplicate) |
| 12-25 07:37 | SOL/USD | C-H1-three-outside-up | 5/5 | 61.8761 | 61.08975 | 63.055626 | $125.00 | not fired (guard/duplicate) |
| 12-25 07:37 | SOL/USD | C-H1-tweezer-bottom | 5/5 | 61.8761 | 61.08975 | 63.055626 | $125.00 | not fired (guard/duplicate) |
| 12-25 07:37 | XRP/USD | C-H1-three-inside-up | 3/5 | 0.81938654 | 0.80763366 | 0.83701586 | $75.00 | not fired (guard/duplicate) |
| 12-25 07:37 | XRP/USD | C-H1-morning-star | 3/5 | 0.81938654 | 0.80763366 | 0.83701586 | $75.00 | not fired (guard/duplicate) |
| 12-25 07:37 | ETH/USD | C-H1-three-outside-up | 5/5 | 1580.972 | 1557.9801 | 1615.4598 | $125.00 | not fired (guard/duplicate) |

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
