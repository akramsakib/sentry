# Sentry — live status

_Written by the bot at the end of every cycle. Never edited by hand — if it disagrees with `journal.md`, the journal is right._

**2026-12-14 21:44 UTC** · venue `shadow-ledger(okx-no-key)` → shadow book (paper) · cash $-113,356.26 · equity $57,157.67

_Venue cost: 0.02 % maker / 0.05 % taker per side · **$662.81 paid on this book to date** · every graded R is net of it · live orders refused when the fee costs more than 0.25R of the trade's own risk_

## Orders resting on the book now (4)

| symbol | order | trigger | size | notional | risk | tape | to trigger | age |
|---|---|---|---|---|---|---|---|---|
| ADA/USD | buy_limit | 0.1192 | 104716 | $12,482 | $75.00 | 0.1194 | -0.17% | 0 min |
| ADA/USD | buy_limit | 0.1192 | 62829.3 | $7,489 | $75.00 | 0.1194 | -0.17% | 0 min |
| DOGE/USD | buy_limit | 0.04646 | 292090 | $13,571 | $75.00 | 0.0465 | -0.09% | 0 min |
| LINK/USD | buy_limit | 6.995 | 1690.2 | $11,823 | $75.00 | 6.998 | -0.04% | 0 min |

_Entries expire after 6 h (`pending_ttl_h`): a breakout trigger from 6 hours ago is not the same trade, it is just an old order._

## Positions (2)

| symbol | qty | entry | mark | P&L | stop | target | R held |
|---|---|---|---|---|---|---|---|
| BTC/USD | 0.0544657 | 44523.44 | 46319.2 | $97.81 | 43432.588 | 50228.672 | +1.30R |
| ETH/USD | 0.752377 | 1412.2012 | 1422.37 | $7.65 | 1312.5171 | 1561.7273 | +0.10R |

## Last 12 signals (1416 ever logged)

| time | symbol | skill | score | entry | stop | target | size | outcome |
|---|---|---|---|---|---|---|---|---|
| 12-14 21:44 | AVAX/USD | C-H1-tweezer-top | 4/5 | 5.6458337 | 5.7109158 | 5.5482105 | $100.00 | paper-graded (spot cannot short) |
| 12-14 21:44 | BCH/USD | S13-ichimoku-short | 4/5 | 182.09279 | 186.09443 | 179.12418 | $100.00 | paper-graded (spot cannot short) |
| 12-14 21:44 | LINK/USD | S13-ichimoku-short | 4/5 | 6.9839066 | 7.2211867 | 6.8322973 | $100.00 | paper-graded (spot cannot short) |
| 12-14 21:44 | LINK/USD | S4-band-fade-long | 3/5 | 7.0410636 | 6.9506265 | 7.19275 | $75.00 | order placed |
| 12-14 21:44 | ADA/USD | S13-ichimoku-short | 4/5 | 0.11902094 | 0.12350811 | 0.11657384 | $100.00 | paper-graded (spot cannot short) |
| 12-14 21:44 | ADA/USD | S18-ma-revert-long | 3/5 | 0.1192 | 0.11800629 | 0.12256118 | $75.00 | order placed |
| 12-14 21:44 | ADA/USD | S4-band-fade-long | 3/5 | 0.11965082 | 0.11848378 | 0.12333 | $75.00 | order placed |
| 12-14 21:44 | DOGE/USD | C-H1-tweezer-top | 4/5 | 0.04681721 | 0.04724699 | 0.04617254 | $100.00 | paper-graded (spot cannot short) |
| 12-14 21:44 | DOGE/USD | S21-pivot-S1-short | 4/5 | 0.04669387 | 0.04743333 | 0.04534333 | $100.00 | paper-graded (spot cannot short) |
| 12-14 21:44 | DOGE/USD | S13-ichimoku-short | 4/5 | 0.04639581 | 0.04765838 | 0.04551852 | $100.00 | paper-graded (spot cannot short) |
| 12-14 21:44 | DOGE/USD | S4-band-fade-long | 3/5 | 0.0465138 | 0.04620323 | 0.047491 | $75.00 | order placed |
| 12-14 21:44 | SOL/USD | S13-ichimoku-short | 4/5 | 56.354032 | 57.586937 | 55.179131 | $100.00 | paper-graded (spot cannot short) |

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
