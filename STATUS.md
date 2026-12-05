# Sentry — live status

_Written by the bot at the end of every cycle. Never edited by hand — if it disagrees with `journal.md`, the journal is right._

**2026-12-05 21:42 UTC** · venue `shadow-ledger(okx-no-key)` → shadow book (paper) · cash $-112,807.92 · equity $49,886.08

_Venue cost: 0.02 % maker / 0.05 % taker per side · **$553.00 paid on this book to date** · every graded R is net of it · live orders refused when the fee costs more than 0.25R of the trade's own risk_

## Orders resting on the book now (3)

| symbol | order | trigger | size | notional | risk | tape | to trigger | age |
|---|---|---|---|---|---|---|---|---|
| ADA/USD | buy_stop | 0.12197628 | 31030.6 | $3,785 | $75.00 | 0.1216 | +0.31% | 0 min |
| DOGE/USD | buy_stop | 0.04476 | 86264.9 | $3,861 | $100.00 | 0.04464 | +0.27% | 0 min |
| DOGE/USD | buy_stop | 0.04476 | 86264.9 | $3,861 | $100.00 | 0.04464 | +0.27% | 0 min |

_Entries expire after 6 h (`pending_ttl_h`): a breakout trigger from 6 hours ago is not the same trade, it is just an old order._

## Positions (2)

| symbol | qty | entry | mark | P&L | stop | target | R held |
|---|---|---|---|---|---|---|---|
| BTC/USD | 0.0544657 | 44523.44 | 43649.8 | $-47.58 | 43432.588 | 50228.672 | -0.63R |
| ETH/USD | 0.752377 | 1412.2012 | 1338.25 | $-55.64 | 1312.5171 | 1561.7273 | -0.74R |

## Last 12 signals (1144 ever logged)

| time | symbol | skill | score | entry | stop | target | size | outcome |
|---|---|---|---|---|---|---|---|---|
| 12-05 21:42 | ADA/USD | C-M15-tweezer-bottom | 3/5 | 0.12197628 | 0.11955931 | 0.12560172 | $75.00 | order placed |
| 12-05 21:42 | DOGE/USD | C-M15-three-inside-up | 4/5 | 0.04456169 | 0.04360078 | 0.04600305 | $100.00 | order placed |
| 12-05 21:42 | DOGE/USD | C-M15-morning-star | 4/5 | 0.04456169 | 0.04360078 | 0.04600305 | $100.00 | order placed |
| 12-05 21:42 | DOGE/USD | S18-rsi2-short | 4/5 | 0.04476 | 0.04658027 | 0.04248467 | $100.00 | paper-graded (spot cannot short) |
| 12-05 13:50 | BCH/USD | C-H1-homing-pigeon | 3/5 | 165.07676 | 158.13309 | 175.49227 | $75.00 | order placed |
| 12-05 13:50 | BCH/USD | S18-rsi2-short | 3/5 | 154.2 | 160.76116 | 145.99855 | $75.00 | paper-graded (spot cannot short) |
| 12-05 13:50 | LTC/USD | S18-ma-revert-long | 3/5 | 32.1 | 31.099228 | 34.735636 | $75.00 | order placed |
| 12-05 13:50 | LINK/USD | S18-rsi2-short | 4/5 | 7.124 | 7.3914048 | 6.7897441 | $100.00 | paper-graded (spot cannot short) |
| 12-05 13:50 | XRP/USD | S13-ichimoku-short | 4/5 | 0.71638434 | 0.74673133 | 0.66970361 | $100.00 | paper-graded (spot cannot short) |
| 12-05 13:50 | ETH/USD | C-H1-three-outside-down | 3/5 | 1355.6056 | 1419.7259 | 1259.4252 | $75.00 | not fired (guard/duplicate) |
| 12-05 13:50 | ETH/USD | C-H1-bear-engulfing | 3/5 | 1355.6056 | 1419.7259 | 1259.4252 | $75.00 | not fired (guard/duplicate) |
| 12-05 13:50 | ETH/USD | S18-ma-revert-long | 3/5 | 1289.15 | 1245.2064 | 1420.6489 | $75.00 | not fired (guard/duplicate) |

## Accuracy so far

20 graded outcomes (6 win / 13 loss / 1 scratch) · win rate 32% · avg -1.32R · sizing today: score 3 -> $75.00 · score 4 -> $100.00 · score 5 -> $125.00

_Risk per trade is this bot's own decision: it scales with the accuracy it has demonstrated on its own fills, bounded by `min_risk`/`max_risk`, then by `live_max_risk` on a live venue._

## This cycle: 3 new order(s), 10 symbols scanned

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
