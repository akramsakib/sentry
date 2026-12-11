# Sentry — live status

_Written by the bot at the end of every cycle. Never edited by hand — if it disagrees with `journal.md`, the journal is right._

**2026-12-11 16:58 UTC** · venue `shadow-ledger(okx-no-key)` → shadow book (paper) · cash $-111,316.45 · equity $59,575.42

_Venue cost: 0.02 % maker / 0.05 % taker per side · **$614.54 paid on this book to date** · every graded R is net of it · live orders refused when the fee costs more than 0.25R of the trade's own risk_

## Orders resting on the book now (2)

| symbol | order | trigger | size | notional | risk | tape | to trigger | age |
|---|---|---|---|---|---|---|---|---|
| BCH/USD | buy_stop | 184.90792 | 43.146 | $7,978 | $100.00 | 183.77 | +0.62% | 0 min |
| BCH/USD | buy_stop | 184.90792 | 43.146 | $7,978 | $100.00 | 183.77 | +0.62% | 0 min |

_Entries expire after 6 h (`pending_ttl_h`): a breakout trigger from 6 hours ago is not the same trade, it is just an old order._

## Positions (2)

| symbol | qty | entry | mark | P&L | stop | target | R held |
|---|---|---|---|---|---|---|---|
| BTC/USD | 0.0544657 | 44523.44 | 46749.28 | $121.23 | 43432.588 | 50228.672 | +1.62R |
| ETH/USD | 0.752377 | 1412.2012 | 1441.33 | $21.92 | 1312.5171 | 1561.7273 | +0.29R |

## Last 12 signals (1347 ever logged)

| time | symbol | skill | score | entry | stop | target | size | outcome |
|---|---|---|---|---|---|---|---|---|
| 12-11 16:58 | AVAX/USD | C-M15-evening-star | 4/5 | 5.6074284 | 5.664429 | 5.5219274 | $100.00 | paper-graded (spot cannot short) |
| 12-11 16:58 | AVAX/USD | C-H1-marubozu | 5/5 | 5.5184284 | 5.636429 | 5.3414274 | $125.00 | paper-graded (spot cannot short) |
| 12-11 16:58 | AVAX/USD | S22-rsi-bear-div | 4/5 | 5.6074284 | 5.682429 | 5.4949274 | $100.00 | paper-graded (spot cannot short) |
| 12-11 16:58 | AVAX/USD | S21-pivot-S1-short | 4/5 | 5.6607617 | 5.8056667 | 5.3906667 | $100.00 | paper-graded (spot cannot short) |
| 12-11 16:58 | BCH/USD | C-M15-tweezer-bottom | 4/5 | 184.90792 | 182.5902 | 188.38449 | $100.00 | order placed |
| 12-11 16:58 | BCH/USD | C-M15-bull-engulfing | 4/5 | 184.90792 | 182.5902 | 188.38449 | $100.00 | order placed |
| 12-11 16:58 | BCH/USD | S21-pivot-S1-short | 4/5 | 183.37875 | 188.45333 | 173.85333 | $100.00 | paper-graded (spot cannot short) |
| 12-11 16:58 | LTC/USD | S18-ma-revert-short | 3/5 | 38.71 | 39.348094 | 36.653673 | $75.00 | paper-graded (spot cannot short) |
| 12-11 16:58 | LINK/USD | C-H1-marubozu | 5/5 | 6.9041579 | 7.0671052 | 6.659737 | $125.00 | paper-graded (spot cannot short) |
| 12-11 16:58 | LINK/USD | S11-dc55-short | 4/5 | 6.9541579 | 7.0160525 | 6.7684743 | $100.00 | paper-graded (spot cannot short) |
| 12-11 16:58 | ADA/USD | S11-dc55-short | 4/5 | 0.12294816 | 0.12401106 | 0.11975943 | $100.00 | paper-graded (spot cannot short) |
| 12-11 16:58 | ADA/USD | S11-dc20-short | 4/5 | 0.12294816 | 0.12401106 | 0.11975943 | $100.00 | paper-graded (spot cannot short) |

## Accuracy so far

22 graded outcomes (8 win / 13 loss / 1 scratch) · win rate 38% · avg -0.86R · sizing today: score 3 -> $75.00 · score 4 -> $100.00 · score 5 -> $125.00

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
