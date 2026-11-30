# Sentry — live status

_Written by the bot at the end of every cycle. Never edited by hand — if it disagrees with `journal.md`, the journal is right._

**2026-11-30 09:57 UTC** · venue `shadow-ledger(okx-no-key)` → shadow book (paper) · cash $-69,998.71 · equity $95,486.43

_Venue cost: 0.02 % maker / 0.05 % taker per side · **$476.40 paid on this book to date** · every graded R is net of it · live orders refused when the fee costs more than 0.25R of the trade's own risk_

## Orders resting on the book now (4)

| symbol | order | trigger | size | notional | risk | tape | to trigger | age |
|---|---|---|---|---|---|---|---|---|
| ADA/USD | buy_stop | 0.14405372 | 87871.9 | $12,658 | $100.00 | 0.1435 | +0.39% | 0 min |
| BTC/USD | buy_limit | 59261.1 | 0.235575 | $13,960 | $75.00 | 59258.6 | +0.00% | 0 min |
| ETH/USD | buy_stop | 1658.4815 | 5.92633 | $9,829 | $75.00 | 1651 | +0.45% | 0 min |
| LINK/USD | buy_limit | 9.001 | 1271.79 | $11,447 | $75.00 | 9.01 | -0.10% | 0 min |

_Entries expire after 6 h (`pending_ttl_h`): a breakout trigger from 6 hours ago is not the same trade, it is just an old order._

## Positions (2)

| symbol | qty | entry | mark | P&L | stop | target | R held |
|---|---|---|---|---|---|---|---|
| SOL/USD | 89.9789 | 70.29 | 71.18 | $80.08 | 69.188628 | 71.689215 | +0.80R |
| XRP/USD | 5578.33 | 0.9326 | 0.9338 | $6.69 | 0.92035512 | 0.95060611 | +0.09R |

## Last 12 signals (1014 ever logged)

| time | symbol | skill | score | entry | stop | target | size | outcome |
|---|---|---|---|---|---|---|---|---|
| 11-30 09:57 | AVAX/USD | C-H1-three-outside-down | 4/5 | 6.3782755 | 6.4638114 | 6.2499716 | $100.00 | paper-graded (spot cannot short) |
| 11-30 09:57 | AVAX/USD | C-H1-tweezer-top | 4/5 | 6.3782755 | 6.4638114 | 6.2499716 | $100.00 | paper-graded (spot cannot short) |
| 11-30 09:57 | AVAX/USD | C-H1-bear-engulfing | 4/5 | 6.3782755 | 6.4638114 | 6.2499716 | $100.00 | paper-graded (spot cannot short) |
| 11-30 09:57 | LINK/USD | S4-band-fade-long | 3/5 | 9.02387 | 8.9420282 | 9.17505 | $75.00 | order placed |
| 11-30 09:57 | ADA/USD | C-M15-piercing | 4/5 | 0.14405372 | 0.1429157 | 0.14576075 | $100.00 | order placed |
| 11-30 09:57 | ADA/USD | C-H1-tweezer-top | 4/5 | 0.14354628 | 0.1453843 | 0.14078925 | $100.00 | paper-graded (spot cannot short) |
| 11-30 09:57 | SOL/USD | C-H1-three-outside-down | 4/5 | 71.396734 | 72.263166 | 70.097086 | $100.00 | not fired (guard/duplicate) |
| 11-30 09:57 | SOL/USD | C-H1-tweezer-top | 4/5 | 71.396734 | 72.263166 | 70.097086 | $100.00 | not fired (guard/duplicate) |
| 11-30 09:57 | XRP/USD | C-H1-tweezer-top | 4/5 | 0.93820968 | 0.95022581 | 0.92018548 | $100.00 | not fired (guard/duplicate) |
| 11-30 09:57 | ETH/USD | C-M15-bull-harami | 3/5 | 1658.4815 | 1645.8261 | 1677.4646 | $75.00 | order placed |
| 11-30 09:57 | BTC/USD | S4-band-fade-long | 3/5 | 59346.41 | 58942.73 | 60009.47 | $75.00 | order placed |
| 11-30 01:16 | AVAX/USD | S21-pivot-S1-short | 4/5 | 6.4576796 | 6.6393333 | 6.1153333 | $100.00 | paper-graded (spot cannot short) |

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
