# Sentry — live status

_Written by the bot at the end of every cycle. Never edited by hand — if it disagrees with `journal.md`, the journal is right._

**2026-12-16 07:30 UTC** · venue `shadow-ledger(okx-no-key)` → shadow book (paper) · cash $-134,928.61 · equity $55,299.56

_Venue cost: 0.02 % maker / 0.05 % taker per side · **$692.80 paid on this book to date** · every graded R is net of it · live orders refused when the fee costs more than 0.25R of the trade's own risk_

## Orders resting on the book now (1)

| symbol | order | trigger | size | notional | risk | tape | to trigger | age |
|---|---|---|---|---|---|---|---|---|
| LTC/USD | buy_stop | 41.97971 | 64.1383 | $2,693 | $100.00 | 41.87 | +0.26% | 0 min |

_Entries expire after 6 h (`pending_ttl_h`): a breakout trigger from 6 hours ago is not the same trade, it is just an old order._

## Positions (2)

| symbol | qty | entry | mark | P&L | stop | target | R held |
|---|---|---|---|---|---|---|---|
| BTC/USD | 0.0544657 | 44523.44 | 44119.91 | $-21.98 | 43432.588 | 50228.672 | -0.29R |
| ETH/USD | 0.752377 | 1412.2012 | 1390.1 | $-16.63 | 1312.5171 | 1561.7273 | -0.22R |

## Last 12 signals (1458 ever logged)

| time | symbol | skill | score | entry | stop | target | size | outcome |
|---|---|---|---|---|---|---|---|---|
| 12-16 07:30 | AVAX/USD | C-M15-three-outside-down | 5/5 | 5.5282754 | 5.5873115 | 5.4397211 | $125.00 | paper-graded (spot cannot short) |
| 12-16 07:30 | AVAX/USD | C-M15-tweezer-top | 5/5 | 5.5282754 | 5.5873115 | 5.4397211 | $125.00 | paper-graded (spot cannot short) |
| 12-16 07:30 | AVAX/USD | S23-upthrust-short | 4/5 | 5.5922754 | 5.6453115 | 5.5131421 | $100.00 | paper-graded (spot cannot short) |
| 12-16 07:30 | BCH/USD | C-M15-three-outside-down | 5/5 | 179.20879 | 181.17302 | 176.26245 | $125.00 | paper-graded (spot cannot short) |
| 12-16 07:30 | BCH/USD | C-M15-tweezer-top | 5/5 | 179.20879 | 181.17302 | 176.26245 | $125.00 | paper-graded (spot cannot short) |
| 12-16 07:30 | BCH/USD | C-H1-bear-harami | 4/5 | 180.72879 | 183.43302 | 176.67245 | $100.00 | paper-graded (spot cannot short) |
| 12-16 07:30 | LTC/USD | S22-rsi-bear-div | 3/5 | 41.67686 | 43.092851 | 39.552873 | $75.00 | paper-graded (spot cannot short) |
| 12-16 07:30 | LTC/USD | S13-ichimoku-long | 4/5 | 41.97971 | 40.420579 | 43.479086 | $100.00 | order placed |
| 12-16 07:30 | LINK/USD | C-M15-three-outside-down | 4/5 | 6.9158367 | 6.9904082 | 6.8039796 | $100.00 | paper-graded (spot cannot short) |
| 12-16 07:30 | LINK/USD | C-M15-tweezer-top | 4/5 | 6.9158367 | 6.9904082 | 6.8039796 | $100.00 | paper-graded (spot cannot short) |
| 12-16 07:30 | ADA/USD | C-H1-evening-star | 4/5 | 0.1205647 | 0.12253824 | 0.1176044 | $100.00 | paper-graded (spot cannot short) |
| 12-16 07:30 | ADA/USD | S25-session-break-short | 4/5 | 0.1214647 | 0.12277059 | 0.1192494 | $100.00 | paper-graded (spot cannot short) |

## Accuracy so far

22 graded outcomes (8 win / 13 loss / 1 scratch) · win rate 38% · avg -0.86R · sizing today: score 3 -> $75.00 · score 4 -> $100.00 · score 5 -> $125.00

_Risk per trade is this bot's own decision: it scales with the accuracy it has demonstrated on its own fills, bounded by `min_risk`/`max_risk`, then by `live_max_risk` on a live venue._

## This cycle: 1 new order(s), 10 symbols scanned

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
