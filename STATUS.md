# Sentry — live status

_Written by the bot at the end of every cycle. Never edited by hand — if it disagrees with `journal.md`, the journal is right._

**2026-11-28 21:30 UTC** · venue `shadow-ledger(okx-no-key)` → shadow book (paper) · cash $-150,022.65 · equity $96,190.00

_Venue cost: 0.02 % maker / 0.05 % taker per side · **$442.63 paid on this book to date** · every graded R is net of it · live orders refused when the fee costs more than 0.25R of the trade's own risk_

## Orders resting on the book now (1)

| symbol | order | trigger | size | notional | risk | tape | to trigger | age |
|---|---|---|---|---|---|---|---|---|
| ADA/USD | buy_stop | 0.14481194 | 56067 | $8,119 | $50.00 | 0.1445 | +0.22% | 0 min |

_Entries expire after 6 h (`pending_ttl_h`): a breakout trigger from 6 hours ago is not the same trade, it is just an old order._

## Positions (5)

| symbol | qty | entry | mark | P&L | stop | target | R held |
|---|---|---|---|---|---|---|---|
| DOGE/USD | 292204 | 0.05629 | 0.05637 | $23.38 | 0.05612059 | 0.056744 | +0.31R |
| ETH/USD | 9.00073 | 1689.5815 | 1643.46 | $-415.13 | 1678.4713 | 1706.2468 | -4.15R |
| LTC/USD | 203.958 | 44.260085 | 43.708 | $-112.60 | 43.769787 | 44.995532 | -1.13R |
| SOL/USD | 89.9789 | 70.29 | 70.23 | $-5.40 | 69.188628 | 71.689215 | -0.05R |
| XRP/USD | 5578.33 | 0.9326 | 0.9347 | $11.71 | 0.92035512 | 0.95060611 | +0.16R |

## Last 12 signals (917 ever logged)

| time | symbol | skill | score | entry | stop | target | size | outcome |
|---|---|---|---|---|---|---|---|---|
| 11-28 21:30 | AVAX/USD | S2-breakdown-short | 4/5 | 6.4027038 | 6.6632962 | 6.0118153 | $50.00 | paper-graded (spot cannot short) |
| 11-28 21:30 | BCH/USD | C-M15-bear-engulfing | 5/5 | 209.0251 | 211.78225 | 204.88937 | $62.00 | paper-graded (spot cannot short) |
| 11-28 21:30 | BCH/USD | C-H1-shooting-star | 4/5 | 207.8351 | 210.88225 | 203.26437 | $50.00 | paper-graded (spot cannot short) |
| 11-28 21:30 | LTC/USD | C-M15-marubozu | 5/5 | 43.636763 | 43.893091 | 43.252272 | $62.00 | not fired (guard/duplicate) |
| 11-28 21:30 | LTC/USD | C-H1-morning-star | 3/5 | 43.813237 | 43.506909 | 44.272728 | $50.00 | not fired (guard/duplicate) |
| 11-28 21:30 | LTC/USD | S13-ichimoku-short | 4/5 | 43.650145 | 44.67971 | 42.968797 | $50.00 | not fired (guard/duplicate) |
| 11-28 21:30 | ADA/USD | C-M15-tweezer-bottom | 4/5 | 0.14481194 | 0.14392015 | 0.14614962 | $50.00 | order placed |
| 11-28 21:30 | ADA/USD | S11-dc55-short | 4/5 | 0.14438806 | 0.14517163 | 0.14203735 | $50.00 | paper-graded (spot cannot short) |
| 11-28 21:30 | ADA/USD | S11-dc20-short | 4/5 | 0.14438806 | 0.14517163 | 0.14203735 | $50.00 | paper-graded (spot cannot short) |
| 11-28 21:30 | DOGE/USD | C-M15-three-outside-up | 4/5 | 0.05653057 | 0.05620858 | 0.05701356 | $50.00 | not fired (guard/duplicate) |
| 11-28 21:30 | DOGE/USD | C-M15-tweezer-bottom | 4/5 | 0.05653057 | 0.05620858 | 0.05701356 | $50.00 | not fired (guard/duplicate) |
| 11-28 21:30 | DOGE/USD | C-M15-marubozu | 4/5 | 0.05653057 | 0.05620858 | 0.05701356 | $50.00 | not fired (guard/duplicate) |

## Accuracy so far

15 graded outcomes (5 win / 9 loss / 1 scratch) · win rate 36% · avg -0.23R · sizing today: score 3 -> $75.00 · score 4 -> $100.00 · score 5 -> $125.00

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
