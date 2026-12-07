# Sentry — live status

_Written by the bot at the end of every cycle. Never edited by hand — if it disagrees with `journal.md`, the journal is right._

**2026-12-07 23:24 UTC** · venue `shadow-ledger(okx-no-key)` → shadow book (paper) · cash $-135,096.13 · equity $64,538.19

_Venue cost: 0.02 % maker / 0.05 % taker per side · **$558.38 paid on this book to date** · every graded R is net of it · live orders refused when the fee costs more than 0.25R of the trade's own risk_

## Orders resting on the book now (2)

| symbol | order | trigger | size | notional | risk | tape | to trigger | age |
|---|---|---|---|---|---|---|---|---|
| LINK/USD | buy_stop | 7.5058316 | 867.95 | $6,515 | $75.00 | 7.461 | +0.60% | 0 min |
| LTC/USD | buy_stop | 35.33 | 95.2498 | $3,365 | $75.00 | 35.28 | +0.14% | 0 min |

_Entries expire after 6 h (`pending_ttl_h`): a breakout trigger from 6 hours ago is not the same trade, it is just an old order._

## Positions (4)

| symbol | qty | entry | mark | P&L | stop | target | R held |
|---|---|---|---|---|---|---|---|
| ADA/USD | 31030.6 | 0.12197628 | 0.12991 | $246.19 | 0.11955931 | 0.12560172 | +3.28R |
| BTC/USD | 0.0544657 | 44523.44 | 47954.86 | $186.89 | 43432.588 | 50228.672 | +2.49R |
| DOGE/USD | 86264.9 | 0.04476 | 0.04898 | $364.04 | 0.04360078 | 0.04600305 | +3.64R |
| ETH/USD | 0.752377 | 1412.2012 | 1458.76 | $35.03 | 1312.5171 | 1561.7273 | +0.47R |

## Last 12 signals (1227 ever logged)

| time | symbol | skill | score | entry | stop | target | size | outcome |
|---|---|---|---|---|---|---|---|---|
| 12-07 23:24 | AVAX/USD | C-M15-three-inside-down | 5/5 | 5.6155268 | 5.666183 | 5.5395426 | $125.00 | paper-graded (spot cannot short) |
| 12-07 23:24 | AVAX/USD | C-M15-tweezer-top | 5/5 | 5.6155268 | 5.666183 | 5.5395426 | $125.00 | paper-graded (spot cannot short) |
| 12-07 23:24 | AVAX/USD | S22-rsi-bear-div | 4/5 | 5.6155268 | 5.670183 | 5.5335425 | $100.00 | paper-graded (spot cannot short) |
| 12-07 23:24 | BCH/USD | S22-rsi-bear-div | 4/5 | 185.84523 | 189.73692 | 180.00769 | $100.00 | paper-graded (spot cannot short) |
| 12-07 23:24 | LTC/USD | C-H1-morning-star | 3/5 | 35.120961 | 34.542597 | 35.988507 | $75.00 | order placed |
| 12-07 23:24 | LINK/USD | C-M15-three-outside-down | 5/5 | 7.4361684 | 7.5145789 | 7.3185528 | $125.00 | paper-graded (spot cannot short) |
| 12-07 23:24 | LINK/USD | C-M15-bear-engulfing | 5/5 | 7.4361684 | 7.5145789 | 7.3185528 | $125.00 | paper-graded (spot cannot short) |
| 12-07 23:24 | LINK/USD | C-H1-tweezer-bottom | 3/5 | 7.5058316 | 7.4194211 | 7.6354473 | $75.00 | order placed |
| 12-07 23:24 | ADA/USD | C-M15-tweezer-top | 5/5 | 0.12963809 | 0.13090476 | 0.12773809 | $125.00 | not fired (guard/duplicate) |
| 12-07 23:24 | ADA/USD | C-M15-bear-engulfing | 5/5 | 0.12963809 | 0.13090476 | 0.12773809 | $125.00 | not fired (guard/duplicate) |
| 12-07 23:24 | DOGE/USD | C-H1-tweezer-bottom | 3/5 | 0.04930778 | 0.04869055 | 0.05023361 | $75.00 | not fired (guard/duplicate) |
| 12-07 23:24 | SOL/USD | C-M15-tweezer-top | 4/5 | 59.018056 | 59.72986 | 57.95035 | $100.00 | paper-graded (spot cannot short) |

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
