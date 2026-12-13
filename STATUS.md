# Sentry — live status

_Written by the bot at the end of every cycle. Never edited by hand — if it disagrees with `journal.md`, the journal is right._

**2026-12-13 00:32 UTC** · venue `shadow-ledger(okx-no-key)` → shadow book (paper) · cash $-140,464.72 · equity $62,656.12

_Venue cost: 0.02 % maker / 0.05 % taker per side · **$621.13 paid on this book to date** · every graded R is net of it · live orders refused when the fee costs more than 0.25R of the trade's own risk_

## Orders resting on the book now (4)

| symbol | order | trigger | size | notional | risk | tape | to trigger | age |
|---|---|---|---|---|---|---|---|---|
| LTC/USD | buy_stop | 40.265216 | 105.215 | $4,237 | $100.00 | 40.04 | +0.56% | 0 min |
| LTC/USD | buy_stop | 40.12113 | 55.8289 | $2,240 | $75.00 | 40.04 | +0.20% | 0 min |
| LTC/USD | buy_stop | 40.214086 | 178.794 | $7,190 | $100.00 | 40.04 | +0.43% | 0 min |
| SOL/USD | buy_stop | 57.744006 | 218.01 | $12,589 | $75.00 | 57.36 | +0.67% | 0 min |

_Entries expire after 6 h (`pending_ttl_h`): a breakout trigger from 6 hours ago is not the same trade, it is just an old order._

## Positions (2)

| symbol | qty | entry | mark | P&L | stop | target | R held |
|---|---|---|---|---|---|---|---|
| BTC/USD | 0.0544657 | 44523.44 | 47702.09 | $173.13 | 43432.588 | 50228.672 | +2.31R |
| ETH/USD | 0.752377 | 1412.2012 | 1462.44 | $37.80 | 1312.5171 | 1561.7273 | +0.50R |

## Last 12 signals (1371 ever logged)

| time | symbol | skill | score | entry | stop | target | size | outcome |
|---|---|---|---|---|---|---|---|---|
| 12-13 00:32 | AVAX/USD | S13-ichimoku-short | 4/5 | 5.7278059 | 5.8228882 | 5.6294865 | $100.00 | paper-graded (spot cannot short) |
| 12-13 00:32 | LTC/USD | C-M15-marubozu | 4/5 | 40.214086 | 39.654784 | 41.05304 | $100.00 | order placed |
| 12-13 00:32 | LTC/USD | S13-ichimoku-long | 3/5 | 40.12113 | 38.777741 | 41.229902 | $75.00 | order placed |
| 12-13 00:32 | LTC/USD | S2-breakout-long | 4/5 | 40.265216 | 39.314784 | 41.690865 | $100.00 | order placed |
| 12-13 00:32 | ADA/USD | C-H1-bear-engulfing | 4/5 | 0.12390102 | 0.12474745 | 0.12263137 | $100.00 | paper-graded (spot cannot short) |
| 12-13 00:32 | ADA/USD | S13-ichimoku-short | 4/5 | 0.12365153 | 0.12524694 | 0.12162242 | $100.00 | paper-graded (spot cannot short) |
| 12-13 00:32 | SOL/USD | C-H1-morning-star | 3/5 | 57.744006 | 57.399985 | 58.260038 | $75.00 | order placed |
| 12-13 00:32 | SOL/USD | S21-pivot-S1-short | 4/5 | 57.635994 | 60.25 | 52.54 | $100.00 | paper-graded (spot cannot short) |
| 12-13 00:32 | XRP/USD | S21-pivot-S1-short | 4/5 | 0.78308316 | 0.80473333 | 0.74123333 | $100.00 | paper-graded (spot cannot short) |
| 12-13 00:32 | ETH/USD | S13-ichimoku-long | 3/5 | 1463.343 | 1452.914 | 1482.3809 | $75.00 | not fired (guard/duplicate) |
| 12-13 00:32 | BTC/USD | S13-ichimoku-long | 3/5 | 47741.348 | 47223.854 | 48413.038 | $75.00 | not fired (guard/duplicate) |
| 12-12 08:38 | LTC/USD | C-M15-tweezer-top | 4/5 | 38.10484 | 38.5529 | 37.432751 | $100.00 | paper-graded (spot cannot short) |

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
