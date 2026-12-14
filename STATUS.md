# Sentry — live status

_Written by the bot at the end of every cycle. Never edited by hand — if it disagrees with `journal.md`, the journal is right._

**2026-12-14 04:48 UTC** · venue `shadow-ledger(okx-no-key)` → shadow book (paper) · cash $-161,293.43 · equity $62,476.50

_Venue cost: 0.02 % maker / 0.05 % taker per side · **$635.09 paid on this book to date** · every graded R is net of it · live orders refused when the fee costs more than 0.25R of the trade's own risk_

## Orders resting on the book now (4)

| symbol | order | trigger | size | notional | risk | tape | to trigger | age |
|---|---|---|---|---|---|---|---|---|
| SOL/USD | buy_stop | 58.053016 | 71.6561 | $4,160 | $100.00 | 57.78 | +0.47% | 0 min |
| SOL/USD | buy_stop | 58.053016 | 71.6561 | $4,160 | $100.00 | 57.78 | +0.47% | 0 min |
| XRP/USD | buy_stop | 0.79380705 | 6088.4 | $4,833 | $100.00 | 0.7838 | +1.28% | 0 min |
| XRP/USD | buy_stop | 0.79380705 | 6088.4 | $4,833 | $100.00 | 0.7838 | +1.28% | 0 min |

_Entries expire after 6 h (`pending_ttl_h`): a breakout trigger from 6 hours ago is not the same trade, it is just an old order._

## Positions (2)

| symbol | qty | entry | mark | P&L | stop | target | R held |
|---|---|---|---|---|---|---|---|
| BTC/USD | 0.0544657 | 44523.44 | 47172.98 | $144.31 | 43432.588 | 50228.672 | +1.92R |
| ETH/USD | 0.752377 | 1412.2012 | 1468.52 | $42.37 | 1312.5171 | 1561.7273 | +0.56R |

## Last 12 signals (1398 ever logged)

| time | symbol | skill | score | entry | stop | target | size | outcome |
|---|---|---|---|---|---|---|---|---|
| 12-14 04:48 | AVAX/USD | S13-ichimoku-short | 4/5 | 5.739673 | 5.798654 | 5.639537 | $100.00 | paper-graded (spot cannot short) |
| 12-14 04:48 | SOL/USD | C-H1-three-outside-up | 4/5 | 58.053016 | 56.657461 | 60.146347 | $100.00 | order placed |
| 12-14 04:48 | SOL/USD | C-H1-tweezer-bottom | 4/5 | 58.053016 | 56.657461 | 60.146347 | $100.00 | order placed |
| 12-14 04:48 | XRP/USD | C-H1-three-outside-up | 4/5 | 0.79380705 | 0.77738237 | 0.81844406 | $100.00 | order placed |
| 12-14 04:48 | XRP/USD | C-H1-tweezer-bottom | 4/5 | 0.79380705 | 0.77738237 | 0.81844406 | $100.00 | order placed |
| 12-14 04:48 | ETH/USD | C-M15-dragonfly | 3/5 | 1473.1002 | 1464.7844 | 1485.574 | $75.00 | not fired (guard/duplicate) |
| 12-14 04:48 | ETH/USD | C-H1-three-outside-up | 4/5 | 1490.2702 | 1453.1844 | 1545.899 | $100.00 | not fired (guard/duplicate) |
| 12-14 04:48 | ETH/USD | C-H1-tweezer-bottom | 4/5 | 1490.2702 | 1453.1844 | 1545.899 | $100.00 | not fired (guard/duplicate) |
| 12-14 04:48 | ETH/USD | C-H1-bull-engulfing | 4/5 | 1490.2702 | 1453.1844 | 1545.899 | $100.00 | not fired (guard/duplicate) |
| 12-14 04:48 | ETH/USD | S22-rsi-bear-div | 4/5 | 1466.6898 | 1492.1756 | 1428.461 | $100.00 | not fired (guard/duplicate) |
| 12-14 04:48 | BTC/USD | C-H1-bull-harami | 4/5 | 47919.287 | 47002.382 | 49294.645 | $100.00 | not fired (guard/duplicate) |
| 12-14 04:48 | BTC/USD | C-H1-tweezer-bottom | 4/5 | 47919.287 | 47002.382 | 49294.645 | $100.00 | not fired (guard/duplicate) |

## Accuracy so far

22 graded outcomes (8 win / 13 loss / 1 scratch) · win rate 38% · avg -0.86R · sizing today: score 3 -> $75.00 · score 4 -> $100.00 · score 5 -> $125.00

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
