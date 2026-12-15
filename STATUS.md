# Sentry — live status

_Written by the bot at the end of every cycle. Never edited by hand — if it disagrees with `journal.md`, the journal is right._

**2026-12-15 15:47 UTC** · venue `shadow-ledger(okx-no-key)` → shadow book (paper) · cash $-130,599.20 · equity $54,286.93

_Venue cost: 0.02 % maker / 0.05 % taker per side · **$682.67 paid on this book to date** · every graded R is net of it · live orders refused when the fee costs more than 0.25R of the trade's own risk_

## Orders resting on the book now (4)

| symbol | order | trigger | size | notional | risk | tape | to trigger | age |
|---|---|---|---|---|---|---|---|---|
| LINK/USD | buy_stop | 6.9979268 | 917.502 | $6,421 | $75.00 | 6.945 | +0.76% | 0 min |
| LINK/USD | buy_stop | 6.9689268 | 795.269 | $5,542 | $100.00 | 6.945 | +0.34% | 0 min |
| LINK/USD | buy_stop | 6.9689268 | 795.269 | $5,542 | $100.00 | 6.945 | +0.34% | 0 min |
| SOL/USD | buy_stop | 55.491851 | 81.835 | $4,541 | $75.00 | 55.33 | +0.29% | 0 min |

_Entries expire after 6 h (`pending_ttl_h`): a breakout trigger from 6 hours ago is not the same trade, it is just an old order._

## Positions (2)

| symbol | qty | entry | mark | P&L | stop | target | R held |
|---|---|---|---|---|---|---|---|
| BTC/USD | 0.0544657 | 44523.44 | 44937.01 | $22.53 | 43432.588 | 50228.672 | +0.30R |
| ETH/USD | 0.752377 | 1412.2012 | 1379.76 | $-24.41 | 1312.5171 | 1561.7273 | -0.33R |

## Last 12 signals (1428 ever logged)

| time | symbol | skill | score | entry | stop | target | size | outcome |
|---|---|---|---|---|---|---|---|---|
| 12-15 15:47 | AVAX/USD | S1-pullback-short | 3/5 | 5.5535697 | 5.6406504 | 5.4229486 | $75.00 | paper-graded (spot cannot short) |
| 12-15 15:47 | BCH/USD | S23-upthrust-short | 4/5 | 181.60198 | 183.76005 | 178.33709 | $100.00 | paper-graded (spot cannot short) |
| 12-15 15:47 | BCH/USD | S21-pivot-S1-short | 4/5 | 181.59198 | 187.07 | 171.2 | $100.00 | paper-graded (spot cannot short) |
| 12-15 15:47 | BCH/USD | S1-pullback-short | 4/5 | 181.13903 | 182.64005 | 178.88749 | $100.00 | paper-graded (spot cannot short) |
| 12-15 15:47 | LINK/USD | C-M15-bull-harami | 4/5 | 6.9689268 | 6.8431831 | 7.1575422 | $100.00 | order placed |
| 12-15 15:47 | LINK/USD | C-M15-tweezer-bottom | 4/5 | 6.9689268 | 6.8431831 | 7.1575422 | $100.00 | order placed |
| 12-15 15:47 | LINK/USD | C-H1-dragonfly | 3/5 | 6.9979268 | 6.9161831 | 7.1205422 | $75.00 | order placed |
| 12-15 15:47 | SOL/USD | C-M15-tweezer-bottom | 3/5 | 55.491851 | 54.575372 | 56.866569 | $75.00 | order placed |
| 12-15 15:47 | ETH/USD | C-M15-bull-harami | 3/5 | 1389.0534 | 1366.2715 | 1423.2261 | $75.00 | not fired (guard/duplicate) |
| 12-15 15:47 | BTC/USD | C-M15-tweezer-bottom | 4/5 | 45169.912 | 44476.119 | 46210.603 | $100.00 | not fired (guard/duplicate) |
| 12-15 15:47 | BTC/USD | S24-fib-short | 4/5 | 45478.688 | 45484.288 | 44529.375 | $100.00 | not fired (guard/duplicate) |
| 12-15 15:47 | BTC/USD | S1-pullback-short | 4/5 | 45436.815 | 46294.281 | 44150.617 | $100.00 | not fired (guard/duplicate) |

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
