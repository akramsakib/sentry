# Sentry — live status

_Written by the bot at the end of every cycle. Never edited by hand — if it disagrees with `journal.md`, the journal is right._

**2026-12-12 08:38 UTC** · venue `shadow-ledger(okx-no-key)` → shadow book (paper) · cash $-127,280.49 · equity $61,785.09

_Venue cost: 0.02 % maker / 0.05 % taker per side · **$614.54 paid on this book to date** · every graded R is net of it · live orders refused when the fee costs more than 0.25R of the trade's own risk_

## Orders resting on the book now (4)

| symbol | order | trigger | size | notional | risk | tape | to trigger | age |
|---|---|---|---|---|---|---|---|---|
| DOGE/USD | buy_stop | 0.04777076 | 77939.9 | $3,723 | $75.00 | 0.04778 | -0.02% | 0 min |
| DOGE/USD | buy_stop | 0.04775051 | 275969 | $13,178 | $75.00 | 0.04778 | -0.06% | 0 min |
| LINK/USD | buy_stop | 7.256856 | 413.069 | $2,998 | $75.00 | 7.26 | -0.04% | 0 min |
| LINK/USD | buy_stop | 7.2965706 | 1071.47 | $7,818 | $75.00 | 7.26 | +0.50% | 0 min |

_Entries expire after 6 h (`pending_ttl_h`): a breakout trigger from 6 hours ago is not the same trade, it is just an old order._

## Positions (2)

| symbol | qty | entry | mark | P&L | stop | target | R held |
|---|---|---|---|---|---|---|---|
| BTC/USD | 0.0544657 | 44523.44 | 47421.37 | $157.84 | 43432.588 | 50228.672 | +2.10R |
| ETH/USD | 0.752377 | 1412.2012 | 1458.32 | $34.70 | 1312.5171 | 1561.7273 | +0.46R |

## Last 12 signals (1360 ever logged)

| time | symbol | skill | score | entry | stop | target | size | outcome |
|---|---|---|---|---|---|---|---|---|
| 12-12 08:38 | LTC/USD | C-M15-tweezer-top | 4/5 | 38.10484 | 38.5529 | 37.432751 | $100.00 | paper-graded (spot cannot short) |
| 12-12 08:38 | LINK/USD | C-H1-tweezer-bottom | 3/5 | 7.2965706 | 7.2265734 | 7.4015666 | $75.00 | order placed |
| 12-12 08:38 | LINK/USD | S22-rsi-bear-div | 4/5 | 7.2384293 | 7.3064266 | 7.1364334 | $100.00 | paper-graded (spot cannot short) |
| 12-12 08:38 | LINK/USD | S13-ichimoku-long | 3/5 | 7.256856 | 7.0752881 | 7.3915543 | $75.00 | order placed |
| 12-12 08:38 | ADA/USD | C-M15-evening-star | 4/5 | 0.12519171 | 0.12587074 | 0.12417316 | $100.00 | paper-graded (spot cannot short) |
| 12-12 08:38 | DOGE/USD | C-M15-tweezer-bottom | 3/5 | 0.04775051 | 0.04747874 | 0.04815816 | $75.00 | order placed |
| 12-12 08:38 | DOGE/USD | S13-ichimoku-long | 3/5 | 0.04777076 | 0.04680848 | 0.04860112 | $75.00 | order placed |
| 12-12 08:38 | ETH/USD | C-H1-three-outside-up | 3/5 | 1464.6754 | 1454.0614 | 1480.5964 | $75.00 | not fired (guard/duplicate) |
| 12-12 08:38 | ETH/USD | S13-ichimoku-long | 3/5 | 1460.8931 | 1435.2387 | 1484.9894 | $75.00 | not fired (guard/duplicate) |
| 12-12 08:38 | BTC/USD | C-H1-tweezer-bottom | 3/5 | 47656.53 | 47325.176 | 48153.561 | $75.00 | not fired (guard/duplicate) |
| 12-12 08:38 | BTC/USD | C-H1-bull-engulfing | 3/5 | 47656.53 | 47325.176 | 48153.561 | $75.00 | not fired (guard/duplicate) |
| 12-12 08:38 | BTC/USD | S21-pivot-S1-short | 4/5 | 47477.77 | 49208 | 44138.9 | $100.00 | not fired (guard/duplicate) |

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
