# Sentry — live status

_Written by the bot at the end of every cycle. Never edited by hand — if it disagrees with `journal.md`, the journal is right._

**2026-11-30 23:09 UTC** · venue `shadow-ledger(okx-no-key)` → shadow book (paper) · cash $-92,496.93 · equity $97,036.54

_Venue cost: 0.02 % maker / 0.05 % taker per side · **$490.56 paid on this book to date** · every graded R is net of it · live orders refused when the fee costs more than 0.25R of the trade's own risk_

## Orders resting on the book now (4)

| symbol | order | trigger | size | notional | risk | tape | to trigger | age |
|---|---|---|---|---|---|---|---|---|
| AVAX/USD | buy_stop | 6.5660924 | 344.389 | $2,261 | $75.00 | 6.539 | +0.41% | 0 min |
| AVAX/USD | buy_stop | 6.555 | 544.997 | $3,572 | $100.00 | 6.539 | +0.24% | 0 min |
| DOGE/USD | buy_stop | 0.05908 | 102690 | $6,067 | $75.00 | 0.05894 | +0.24% | 0 min |
| ETH/USD | buy_stop | 1663.94 | 2.51378 | $4,183 | $100.00 | 1659.74 | +0.25% | 0 min |

_Entries expire after 6 h (`pending_ttl_h`): a breakout trigger from 6 hours ago is not the same trade, it is just an old order._

## Positions (2)

| symbol | qty | entry | mark | P&L | stop | target | R held |
|---|---|---|---|---|---|---|---|
| SOL/USD | 89.9789 | 70.29 | 72 | $153.86 | 69.188628 | 71.689215 | +1.54R |
| XRP/USD | 5578.33 | 0.9326 | 0.942 | $52.44 | 0.92035512 | 0.95060611 | +0.70R |

## Last 12 signals (1021 ever logged)

| time | symbol | skill | score | entry | stop | target | size | outcome |
|---|---|---|---|---|---|---|---|---|
| 11-30 23:09 | AVAX/USD | C-H1-marubozu | 4/5 | 6.4733949 | 6.3715127 | 6.6262182 | $100.00 | order placed |
| 11-30 23:09 | AVAX/USD | S13-ichimoku-long | 3/5 | 6.5660924 | 6.3483153 | 6.7176881 | $75.00 | order placed |
| 11-30 23:09 | AVAX/USD | S4-band-fade-short | 3/5 | 6.499809 | 6.5993695 | 6.4088 | $75.00 | paper-graded (spot cannot short) |
| 11-30 23:09 | LINK/USD | C-M15-evening-star | 4/5 | 9.1269755 | 9.2070612 | 9.006847 | $100.00 | paper-graded (spot cannot short) |
| 11-30 23:09 | DOGE/USD | C-M15-bull-engulfing | 3/5 | 0.05889814 | 0.05834965 | 0.05972088 | $75.00 | order placed |
| 11-30 23:09 | SOL/USD | C-H1-marubozu | 4/5 | 71.526741 | 70.438148 | 73.15963 | $100.00 | not fired (guard/duplicate) |
| 11-30 23:09 | ETH/USD | C-H1-marubozu | 4/5 | 1648.9163 | 1624.1593 | 1686.0518 | $100.00 | order placed |
| 11-30 09:57 | AVAX/USD | C-H1-three-outside-down | 4/5 | 6.3782755 | 6.4638114 | 6.2499716 | $100.00 | paper-graded (spot cannot short) |
| 11-30 09:57 | AVAX/USD | C-H1-tweezer-top | 4/5 | 6.3782755 | 6.4638114 | 6.2499716 | $100.00 | paper-graded (spot cannot short) |
| 11-30 09:57 | AVAX/USD | C-H1-bear-engulfing | 4/5 | 6.3782755 | 6.4638114 | 6.2499716 | $100.00 | paper-graded (spot cannot short) |
| 11-30 09:57 | LINK/USD | S4-band-fade-long | 3/5 | 9.02387 | 8.9420282 | 9.17505 | $75.00 | order placed |
| 11-30 09:57 | ADA/USD | C-M15-piercing | 4/5 | 0.14405372 | 0.1429157 | 0.14576075 | $100.00 | order placed |

## Accuracy so far

18 graded outcomes (5 win / 12 loss / 1 scratch) · win rate 29% · avg -0.66R · sizing today: score 3 -> $75.00 · score 4 -> $100.00 · score 5 -> $125.00

_Risk per trade is this bot's own decision: it scales with the accuracy it has demonstrated on its own fills, bounded by `min_risk`/`max_risk`, then by `live_max_risk` on a live venue._

## This cycle: 4 new order(s), 10 symbols scanned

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
