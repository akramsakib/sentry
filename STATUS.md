# Sentry — live status

_Written by the bot at the end of every cycle. Never edited by hand — if it disagrees with `journal.md`, the journal is right._

**2026-12-09 05:08 UTC** · venue `shadow-ledger(okx-no-key)` → shadow book (paper) · cash $-136,316.32 · equity $61,363.89

_Venue cost: 0.02 % maker / 0.05 % taker per side · **$567.42 paid on this book to date** · every graded R is net of it · live orders refused when the fee costs more than 0.25R of the trade's own risk_

## Orders resting on the book now (2)

| symbol | order | trigger | size | notional | risk | tape | to trigger | age |
|---|---|---|---|---|---|---|---|---|
| SOL/USD | buy_stop | 59.739182 | 93.2718 | $5,572 | $100.00 | 59.56 | +0.30% | 0 min |
| SOL/USD | buy_stop | 59.639181 | 221.173 | $13,191 | $100.00 | 59.56 | +0.13% | 0 min |

_Entries expire after 6 h (`pending_ttl_h`): a breakout trigger from 6 hours ago is not the same trade, it is just an old order._

## Positions (4)

| symbol | qty | entry | mark | P&L | stop | target | R held |
|---|---|---|---|---|---|---|---|
| ADA/USD | 31030.6 | 0.12197628 | 0.12702 | $156.51 | 0.11955931 | 0.12560172 | +2.09R |
| BTC/USD | 0.0544657 | 44523.44 | 47453.44 | $159.58 | 43432.588 | 50228.672 | +2.13R |
| DOGE/USD | 86264.9 | 0.04476 | 0.04824 | $300.20 | 0.04360078 | 0.04600305 | +3.00R |
| ETH/USD | 0.752377 | 1412.2012 | 1420.13 | $5.97 | 1312.5171 | 1561.7273 | +0.08R |

## Last 12 signals (1265 ever logged)

| time | symbol | skill | score | entry | stop | target | size | outcome |
|---|---|---|---|---|---|---|---|---|
| 12-09 05:08 | AVAX/USD | S13-ichimoku-short | 4/5 | 5.6440381 | 5.7179237 | 5.5352259 | $100.00 | paper-graded (spot cannot short) |
| 12-09 05:08 | LTC/USD | S13-ichimoku-short | 4/5 | 34.466712 | 35.311576 | 33.738446 | $100.00 | paper-graded (spot cannot short) |
| 12-09 05:08 | LTC/USD | S10-ma-cross-short | 4/5 | 34.44895 | 34.946302 | 33.667396 | $100.00 | paper-graded (spot cannot short) |
| 12-09 05:08 | LINK/USD | S13-ichimoku-short | 4/5 | 7.1598144 | 7.3668712 | 7.0069444 | $100.00 | paper-graded (spot cannot short) |
| 12-09 05:08 | ADA/USD | C-M15-tweezer-bottom | 4/5 | 0.12732564 | 0.1262859 | 0.12888525 | $100.00 | not fired (guard/duplicate) |
| 12-09 05:08 | ADA/USD | C-M15-marubozu | 4/5 | 0.12732564 | 0.1262859 | 0.12888525 | $100.00 | not fired (guard/duplicate) |
| 12-09 05:08 | ADA/USD | S23-spring-long | 3/5 | 0.12702564 | 0.1252859 | 0.12968358 | $75.00 | not fired (guard/duplicate) |
| 12-09 05:08 | ADA/USD | S13-ichimoku-short | 4/5 | 0.12691154 | 0.12897692 | 0.12433593 | $100.00 | not fired (guard/duplicate) |
| 12-09 05:08 | DOGE/USD | C-M15-three-outside-up | 4/5 | 0.04837793 | 0.04805017 | 0.04886958 | $100.00 | not fired (guard/duplicate) |
| 12-09 05:08 | DOGE/USD | C-M15-tweezer-bottom | 4/5 | 0.04837793 | 0.04805017 | 0.04886958 | $100.00 | not fired (guard/duplicate) |
| 12-09 05:08 | DOGE/USD | C-M15-marubozu | 4/5 | 0.04837793 | 0.04805017 | 0.04886958 | $100.00 | not fired (guard/duplicate) |
| 12-09 05:08 | DOGE/USD | S23-spring-long | 3/5 | 0.04828793 | 0.04757017 | 0.04938843 | $75.00 | not fired (guard/duplicate) |

## Accuracy so far

20 graded outcomes (6 win / 13 loss / 1 scratch) · win rate 32% · avg -1.32R · sizing today: score 3 -> $75.00 · score 4 -> $100.00 · score 5 -> $125.00

_Risk per trade is this bot's own decision: it scales with the accuracy it has demonstrated on its own fills, bounded by `min_risk`/`max_risk`, then by `live_max_risk` on a live venue._

## This cycle: 2 new order(s), 10 symbols scanned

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
