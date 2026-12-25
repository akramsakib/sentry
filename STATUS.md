# Sentry — live status

_Written by the bot at the end of every cycle. Never edited by hand — if it disagrees with `journal.md`, the journal is right._

**2026-12-25 20:36 UTC** · venue `shadow-ledger(okx-no-key)` → shadow book (paper) · cash $-130,277.30 · equity $77,573.64

_Venue cost: 0.02 % maker / 0.05 % taker per side · **$927.58 paid on this book to date** · every graded R is net of it · live orders refused when the fee costs more than 0.25R of the trade's own risk_

## Orders resting on the book now (1)

| symbol | order | trigger | size | notional | risk | tape | to trigger | age |
|---|---|---|---|---|---|---|---|---|
| LTC/USD | buy_stop | 42.508024 | 184.133 | $7,827 | $100.00 | 41.53 | +2.35% | 326 min |

_Entries expire after 6 h (`pending_ttl_h`): a breakout trigger from 6 hours ago is not the same trade, it is just an old order._

## Positions (5)

| symbol | qty | entry | mark | P&L | stop | target | R held |
|---|---|---|---|---|---|---|---|
| AVAX/USD | 2895.98 | 5.579828 | 5.892 | $904.04 | 5.55393 | 5.6186749 | +12.05R |
| BTC/USD | 0.0148865 | 48624 | 49292.24 | $9.95 | 45265.244 | 49965.24 | +0.20R |
| ETH/USD | 5.49877 | 1546.7664 | 1573.2 | $145.35 | 1524.034 | 1580.8649 | +1.16R |
| SOL/USD | 13.6935 | 61.578792 | 60.82 | $-10.39 | 57.927416 | 63.202283 | -0.21R |
| XRP/USD | 10651.9 | 0.76349828 | 0.8123 | $519.83 | 0.75880429 | 0.77053928 | +10.40R |

## Last 12 signals (2019 ever logged)

| time | symbol | skill | score | entry | stop | target | size | outcome |
|---|---|---|---|---|---|---|---|---|
| 12-25 20:36 | BCH/USD | C-M15-bear-harami | 3/5 | 185.93648 | 187.0088 | 184.32799 | $75.00 | paper-graded (spot cannot short) |
| 12-25 20:36 | LINK/USD | C-M15-three-outside-down | 3/5 | 7.8062044 | 7.859989 | 7.7255275 | $75.00 | paper-graded (spot cannot short) |
| 12-25 20:36 | DOGE/USD | C-M15-three-inside-down | 4/5 | 0.04974434 | 0.05011415 | 0.04918962 | $100.00 | paper-graded (spot cannot short) |
| 12-25 20:36 | SOL/USD | C-M15-evening-star | 4/5 | 60.747079 | 61.132303 | 60.169242 | $100.00 | not fired (guard/duplicate) |
| 12-25 20:36 | XRP/USD | C-H1-three-outside-up | 5/5 | 0.81545422 | 0.80691445 | 0.82826388 | $125.00 | not fired (guard/duplicate) |
| 12-25 20:36 | ETH/USD | C-M15-three-inside-down | 4/5 | 1571.8389 | 1580.9078 | 1558.2356 | $100.00 | not fired (guard/duplicate) |
| 12-25 20:36 | ETH/USD | C-M15-evening-star | 4/5 | 1571.8389 | 1580.9078 | 1558.2356 | $100.00 | not fired (guard/duplicate) |
| 12-25 20:36 | ETH/USD | S21-pivot-R1-long | 4/5 | 1572.9278 | 1513.5033 | 1687.4233 | $100.00 | not fired (guard/duplicate) |
| 12-25 20:36 | BTC/USD | C-M15-evening-star | 4/5 | 49279.871 | 49582.823 | 48825.443 | $100.00 | not fired (guard/duplicate) |
| 12-25 20:36 | BTC/USD | S21-pivot-R1-long | 4/5 | 49223.396 | 47054.533 | 53434.133 | $100.00 | not fired (guard/duplicate) |
| 12-25 15:10 | BCH/USD | C-M15-evening-star | 5/5 | 185.71007 | 188.04482 | 182.20794 | $125.00 | paper-graded (spot cannot short) |
| 12-25 15:10 | LTC/USD | S23-spring-long | 4/5 | 42.508024 | 41.96494 | 43.338935 | $100.00 | order placed |

## Accuracy so far

35 graded outcomes (16 win / 17 loss / 2 scratch) · win rate 48% · avg +0.01R · sizing today: score 3 -> $75.00 · score 4 -> $100.00 · score 5 -> $125.00

_Risk per trade is this bot's own decision: it scales with the accuracy it has demonstrated on its own fills, bounded by `min_risk`/`max_risk`, then by `live_max_risk` on a live venue._

## This cycle: 0 new order(s), 10 symbols scanned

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
