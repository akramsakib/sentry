# Sentry — live status

_Written by the bot at the end of every cycle. Never edited by hand — if it disagrees with `journal.md`, the journal is right._

**2026-12-06 02:48 UTC** · venue `shadow-ledger(okx-no-key)` → shadow book (paper) · cash $-124,321.11 · equity $51,544.87

_Venue cost: 0.02 % maker / 0.05 % taker per side · **$553.00 paid on this book to date** · every graded R is net of it · live orders refused when the fee costs more than 0.25R of the trade's own risk_

## Orders resting on the book now (0)

_None. Every symbol is scanned each cycle; a resting entry above is a trigger waiting to be hit, not a position._

## Positions (4)

| symbol | qty | entry | mark | P&L | stop | target | R held |
|---|---|---|---|---|---|---|---|
| ADA/USD | 31030.6 | 0.12197628 | 0.12278 | $24.94 | 0.11955931 | 0.12560172 | +0.33R |
| BTC/USD | 0.0544657 | 44523.44 | 43747.25 | $-42.28 | 43432.588 | 50228.672 | -0.56R |
| DOGE/USD | 86264.9 | 0.04476 | 0.04513 | $31.92 | 0.04360078 | 0.04600305 | +0.32R |
| ETH/USD | 0.752377 | 1412.2012 | 1367.05 | $-33.97 | 1312.5171 | 1561.7273 | -0.45R |

## Last 12 signals (1154 ever logged)

| time | symbol | skill | score | entry | stop | target | size | outcome |
|---|---|---|---|---|---|---|---|---|
| 12-06 02:48 | BCH/USD | C-M15-bear-harami | 3/5 | 159.57869 | 162.34328 | 155.43181 | $75.00 | paper-graded (spot cannot short) |
| 12-06 02:48 | BCH/USD | C-M15-tweezer-top | 3/5 | 159.57869 | 162.34328 | 155.43181 | $75.00 | paper-graded (spot cannot short) |
| 12-06 02:48 | LTC/USD | C-H1-bear-harami | 3/5 | 32.104347 | 32.824131 | 31.024672 | $75.00 | paper-graded (spot cannot short) |
| 12-06 02:48 | LTC/USD | C-H1-gravestone | 3/5 | 32.104347 | 32.824131 | 31.024672 | $75.00 | paper-graded (spot cannot short) |
| 12-06 02:48 | LTC/USD | C-H1-shooting-star | 3/5 | 32.104347 | 32.824131 | 31.024672 | $75.00 | paper-graded (spot cannot short) |
| 12-06 02:48 | LTC/USD | S13-ichimoku-short | 4/5 | 32.501521 | 33.136958 | 30.745644 | $100.00 | paper-graded (spot cannot short) |
| 12-06 02:48 | ADA/USD | C-M15-tweezer-bottom | 4/5 | 0.12321965 | 0.12100089 | 0.12654778 | $100.00 | not fired (guard/duplicate) |
| 12-06 02:48 | XRP/USD | C-H1-shooting-star | 4/5 | 0.73348802 | 0.74682995 | 0.71347513 | $100.00 | paper-graded (spot cannot short) |
| 12-06 02:48 | BTC/USD | C-M15-bear-harami | 4/5 | 43366.413 | 44034.416 | 42364.409 | $100.00 | not fired (guard/duplicate) |
| 12-06 02:48 | BTC/USD | S18-rsi2-short | 4/5 | 43720.4 | 45219.038 | 41847.102 | $100.00 | not fired (guard/duplicate) |
| 12-05 21:42 | ADA/USD | C-M15-tweezer-bottom | 3/5 | 0.12197628 | 0.11955931 | 0.12560172 | $75.00 | order placed |
| 12-05 21:42 | DOGE/USD | C-M15-three-inside-up | 4/5 | 0.04456169 | 0.04360078 | 0.04600305 | $100.00 | order placed |

## Accuracy so far

20 graded outcomes (6 win / 13 loss / 1 scratch) · win rate 32% · avg -1.32R · sizing today: score 3 -> $75.00 · score 4 -> $100.00 · score 5 -> $125.00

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
