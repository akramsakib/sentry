# Sentry — live status

_Written by the bot at the end of every cycle. Never edited by hand — if it disagrees with `journal.md`, the journal is right._

**2026-11-29 02:33 UTC** · venue `shadow-ledger(okx-no-key)` → shadow book (paper) · cash $-114,886.99 · equity $96,259.42

_Venue cost: 0.02 % maker / 0.05 % taker per side · **$447.09 paid on this book to date** · every graded R is net of it · live orders refused when the fee costs more than 0.25R of the trade's own risk_

## Orders resting on the book now (2)

| symbol | order | trigger | size | notional | risk | tape | to trigger | age |
|---|---|---|---|---|---|---|---|---|
| ADA/USD | buy_stop | 0.14481194 | 56067 | $8,119 | $50.00 | 0.1443 | +0.35% | 304 min |
| ETH/USD | buy_stop | 1648.3412 | 5.45095 | $8,985 | $75.00 | 1643.09 | +0.32% | 0 min |

_Entries expire after 6 h (`pending_ttl_h`): a breakout trigger from 6 hours ago is not the same trade, it is just an old order._

## Positions (4)

| symbol | qty | entry | mark | P&L | stop | target | R held |
|---|---|---|---|---|---|---|---|
| DOGE/USD | 292204 | 0.05629 | 0.05636 | $20.45 | 0.05612059 | 0.056744 | +0.27R |
| LTC/USD | 203.958 | 44.260085 | 43.746 | $-104.85 | 43.769787 | 44.995532 | -1.05R |
| SOL/USD | 89.9789 | 70.29 | 70.33 | $3.60 | 69.188628 | 71.689215 | +0.04R |
| XRP/USD | 5578.33 | 0.9326 | 0.9364 | $21.20 | 0.92035512 | 0.95060611 | +0.28R |

## Last 12 signals (938 ever logged)

| time | symbol | skill | score | entry | stop | target | size | outcome |
|---|---|---|---|---|---|---|---|---|
| 11-29 02:33 | AVAX/USD | S3-momentum-short | 4/5 | 6.4198477 | 6.4713046 | 6.3210862 | $100.00 | paper-graded (spot cannot short) |
| 11-29 02:33 | AVAX/USD | S13-ichimoku-short | 4/5 | 6.4257716 | 6.5414569 | 6.3406495 | $100.00 | paper-graded (spot cannot short) |
| 11-29 02:33 | LINK/USD | C-M15-bear-engulfing | 3/5 | 9.018894 | 9.0722649 | 8.9388377 | $75.00 | paper-graded (spot cannot short) |
| 11-29 02:33 | LINK/USD | C-M15-shooting-star | 3/5 | 9.018894 | 9.0722649 | 8.9388377 | $75.00 | paper-graded (spot cannot short) |
| 11-29 02:33 | LINK/USD | S13-ichimoku-short | 3/5 | 9.0258411 | 9.2198179 | 8.9006688 | $75.00 | paper-graded (spot cannot short) |
| 11-29 02:33 | DOGE/USD | C-M15-shooting-star | 4/5 | 0.05642255 | 0.05676363 | 0.05591093 | $100.00 | not fired (guard/duplicate) |
| 11-29 02:33 | DOGE/USD | C-H1-evening-star | 5/5 | 0.05622255 | 0.05683363 | 0.05530593 | $125.00 | not fired (guard/duplicate) |
| 11-29 02:33 | DOGE/USD | S13-ichimoku-short | 4/5 | 0.05635382 | 0.05722735 | 0.05558607 | $100.00 | not fired (guard/duplicate) |
| 11-29 02:33 | SOL/USD | C-M15-shooting-star | 4/5 | 70.392065 | 70.799838 | 69.780404 | $100.00 | not fired (guard/duplicate) |
| 11-29 02:33 | SOL/USD | C-H1-evening-star | 4/5 | 70.032065 | 70.609838 | 69.165404 | $100.00 | not fired (guard/duplicate) |
| 11-29 02:33 | SOL/USD | S13-ichimoku-short | 4/5 | 70.318097 | 71.278806 | 69.335422 | $100.00 | not fired (guard/duplicate) |
| 11-29 02:33 | XRP/USD | C-M15-gravestone | 4/5 | 0.93723943 | 0.94220142 | 0.92979644 | $100.00 | not fired (guard/duplicate) |

## Accuracy so far

16 graded outcomes (5 win / 10 loss / 1 scratch) · win rate 33% · avg -0.48R · sizing today: score 3 -> $75.00 · score 4 -> $100.00 · score 5 -> $125.00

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
