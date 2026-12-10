# Sentry — live status

_Written by the bot at the end of every cycle. Never edited by hand — if it disagrees with `journal.md`, the journal is right._

**2026-12-10 08:02 UTC** · venue `shadow-ledger(okx-no-key)` → shadow book (paper) · cash $-160,999.21 · equity $66,958.45

_Venue cost: 0.02 % maker / 0.05 % taker per side · **$581.70 paid on this book to date** · every graded R is net of it · live orders refused when the fee costs more than 0.25R of the trade's own risk_

## Orders resting on the book now (2)

| symbol | order | trigger | size | notional | risk | tape | to trigger | age |
|---|---|---|---|---|---|---|---|---|
| XRP/USD | buy_stop | 0.81425739 | 8406.04 | $6,845 | $75.00 | 0.8128 | +0.18% | 0 min |
| XRP/USD | buy_stop | 0.81817159 | 10416 | $8,522 | $100.00 | 0.8128 | +0.66% | 0 min |

_Entries expire after 6 h (`pending_ttl_h`): a breakout trigger from 6 hours ago is not the same trade, it is just an old order._

## Positions (4)

| symbol | qty | entry | mark | P&L | stop | target | R held |
|---|---|---|---|---|---|---|---|
| ADA/USD | 31030.6 | 0.12197628 | 0.13126 | $288.08 | 0.11955931 | 0.12560172 | +3.84R |
| BTC/USD | 0.0544657 | 44523.44 | 48457.65 | $214.28 | 43432.588 | 50228.672 | +2.86R |
| DOGE/USD | 86264.9 | 0.04476 | 0.04896 | $362.31 | 0.04360078 | 0.04600305 | +3.62R |
| ETH/USD | 0.752377 | 1412.2012 | 1480.76 | $51.58 | 1312.5171 | 1561.7273 | +0.69R |

## Last 12 signals (1296 ever logged)

| time | symbol | skill | score | entry | stop | target | size | outcome |
|---|---|---|---|---|---|---|---|---|
| 12-10 08:02 | ADA/USD | C-M15-morning-star | 3/5 | 0.13115709 | 0.13010727 | 0.13273181 | $75.00 | not fired (guard/duplicate) |
| 12-10 08:02 | ADA/USD | C-H1-three-outside-up | 4/5 | 0.13125709 | 0.12920727 | 0.13433181 | $100.00 | not fired (guard/duplicate) |
| 12-10 08:02 | ADA/USD | C-H1-tweezer-bottom | 4/5 | 0.13125709 | 0.12920727 | 0.13433181 | $100.00 | not fired (guard/duplicate) |
| 12-10 08:02 | ADA/USD | C-H1-marubozu | 4/5 | 0.13125709 | 0.12920727 | 0.13433181 | $100.00 | not fired (guard/duplicate) |
| 12-10 08:02 | DOGE/USD | C-M15-tweezer-bottom | 3/5 | 0.049029 | 0.0486625 | 0.04957875 | $75.00 | not fired (guard/duplicate) |
| 12-10 08:02 | DOGE/USD | C-H1-three-outside-up | 4/5 | 0.049109 | 0.0483825 | 0.05019875 | $100.00 | not fired (guard/duplicate) |
| 12-10 08:02 | DOGE/USD | C-H1-tweezer-bottom | 4/5 | 0.049109 | 0.0483825 | 0.05019875 | $100.00 | not fired (guard/duplicate) |
| 12-10 08:02 | DOGE/USD | C-H1-marubozu | 4/5 | 0.049109 | 0.0483825 | 0.05019875 | $100.00 | not fired (guard/duplicate) |
| 12-10 08:02 | XRP/USD | C-H1-three-outside-up | 4/5 | 0.81817159 | 0.80857102 | 0.83257244 | $100.00 | order placed |
| 12-10 08:02 | XRP/USD | S13-ichimoku-long | 3/5 | 0.81425739 | 0.80533523 | 0.83417499 | $75.00 | order placed |
| 12-10 08:02 | ETH/USD | C-H1-three-inside-up | 4/5 | 1490.0647 | 1471.9932 | 1517.172 | $100.00 | not fired (guard/duplicate) |
| 12-10 08:02 | ETH/USD | C-H1-marubozu | 4/5 | 1490.0647 | 1471.9932 | 1517.172 | $100.00 | not fired (guard/duplicate) |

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
