# Sentry — live status

_Written by the bot at the end of every cycle. Never edited by hand — if it disagrees with `journal.md`, the journal is right._

**2026-11-30 01:16 UTC** · venue `shadow-ledger(okx-no-key)` → shadow book (paper) · cash $-58,684.30 · equity $98,162.69

_Venue cost: 0.02 % maker / 0.05 % taker per side · **$476.40 paid on this book to date** · every graded R is net of it · live orders refused when the fee costs more than 0.25R of the trade's own risk_

## Orders resting on the book now (4)

| symbol | order | trigger | size | notional | risk | tape | to trigger | age |
|---|---|---|---|---|---|---|---|---|
| BTC/USD | buy_stop | 60308.946 | 0.0850447 | $5,129 | $75.00 | 60228.5 | +0.13% | 0 min |
| BTC/USD | buy_stop | 60228.5 | 0.0611405 | $3,682 | $100.00 | 60228.5 | +0.00% | 0 min |
| ETH/USD | buy_stop | 1666.3564 | 2.44146 | $4,068 | $75.00 | 1663.85 | +0.15% | 0 min |
| ETH/USD | buy_stop | 1663.85 | 1.50098 | $2,497 | $75.00 | 1663.85 | +0.00% | 0 min |

_Entries expire after 6 h (`pending_ttl_h`): a breakout trigger from 6 hours ago is not the same trade, it is just an old order._

## Positions (2)

| symbol | qty | entry | mark | P&L | stop | target | R held |
|---|---|---|---|---|---|---|---|
| SOL/USD | 89.9789 | 70.29 | 71.84 | $139.47 | 69.188628 | 71.689215 | +1.39R |
| XRP/USD | 5578.33 | 0.9326 | 0.9439 | $63.04 | 0.92035512 | 0.95060611 | +0.84R |

## Last 12 signals (1003 ever logged)

| time | symbol | skill | score | entry | stop | target | size | outcome |
|---|---|---|---|---|---|---|---|---|
| 11-30 01:16 | AVAX/USD | S21-pivot-S1-short | 4/5 | 6.4576796 | 6.6393333 | 6.1153333 | $100.00 | paper-graded (spot cannot short) |
| 11-30 01:16 | BCH/USD | S18-rsi2-short | 4/5 | 210.35 | 213.55233 | 206.34709 | $100.00 | paper-graded (spot cannot short) |
| 11-30 01:16 | LINK/USD | S13-ichimoku-short | 3/5 | 9.14118 | 9.1931399 | 8.9249739 | $75.00 | paper-graded (spot cannot short) |
| 11-30 01:16 | LINK/USD | S18-rsi2-short | 4/5 | 9.157 | 9.2835597 | 8.9988004 | $100.00 | paper-graded (spot cannot short) |
| 11-30 01:16 | ADA/USD | S21-pivot-S1-short | 4/5 | 0.14463557 | 0.1493 | 0.1358 | $100.00 | paper-graded (spot cannot short) |
| 11-30 01:16 | SOL/USD | C-H1-morning-star | 4/5 | 71.517198 | 69.507005 | 74.532487 | $100.00 | not fired (guard/duplicate) |
| 11-30 01:16 | SOL/USD | C-H1-bull-engulfing | 4/5 | 71.517198 | 69.507005 | 74.532487 | $100.00 | not fired (guard/duplicate) |
| 11-30 01:16 | SOL/USD | S13-ichimoku-long | 3/5 | 71.815797 | 70.728406 | 73.398356 | $75.00 | not fired (guard/duplicate) |
| 11-30 01:16 | XRP/USD | C-H1-morning-star | 3/5 | 0.94107312 | 0.91851721 | 0.97490698 | $75.00 | not fired (guard/duplicate) |
| 11-30 01:16 | XRP/USD | S13-ichimoku-long | 3/5 | 0.94360968 | 0.93173065 | 0.96150859 | $75.00 | not fired (guard/duplicate) |
| 11-30 01:16 | ETH/USD | S23-spring-long | 3/5 | 1658.661 | 1613.8826 | 1728.6354 | $75.00 | order placed |
| 11-30 01:16 | ETH/USD | S13-ichimoku-long | 3/5 | 1666.3564 | 1635.6371 | 1700.6112 | $75.00 | order placed |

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
