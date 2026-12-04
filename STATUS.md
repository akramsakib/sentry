# Sentry — live status

_Written by the bot at the end of every cycle. Never edited by hand — if it disagrees with `journal.md`, the journal is right._

**2026-12-04 07:50 UTC** · venue `shadow-ledger(okx-no-key)` → shadow book (paper) · cash $-113,427.89 · equity $75,634.74

_Venue cost: 0.02 % maker / 0.05 % taker per side · **$532.54 paid on this book to date** · every graded R is net of it · live orders refused when the fee costs more than 0.25R of the trade's own risk_

## Orders resting on the book now (4)

| symbol | order | trigger | size | notional | risk | tape | to trigger | age |
|---|---|---|---|---|---|---|---|---|
| ADA/USD | buy_stop | 0.14056884 | 48997 | $6,887 | $100.00 | 0.1391 | +1.06% | 0 min |
| BCH/USD | buy_stop | 201.88455 | 28.292 | $5,712 | $75.00 | 199.46 | +1.22% | 0 min |
| BTC/USD | buy_stop | 51574.078 | 0.121599 | $6,271 | $100.00 | 51121.8 | +0.88% | 0 min |
| LTC/USD | buy_stop | 39.672631 | 166.961 | $6,624 | $75.00 | 39.34 | +0.85% | 0 min |

_Entries expire after 6 h (`pending_ttl_h`): a breakout trigger from 6 hours ago is not the same trade, it is just an old order._

## Positions (1)

| symbol | qty | entry | mark | P&L | stop | target | R held |
|---|---|---|---|---|---|---|---|
| XRP/USD | 5578.33 | 0.9326 | 0.8297 | $-574.01 | 0.92035512 | 0.95060611 | -7.65R |

## Last 12 signals (1072 ever logged)

| time | symbol | skill | score | entry | stop | target | size | outcome |
|---|---|---|---|---|---|---|---|---|
| 12-04 07:50 | AVAX/USD | S25-session-break-short | 4/5 | 6.1084672 | 6.2000656 | 5.955123 | $100.00 | paper-graded (spot cannot short) |
| 12-04 07:50 | BCH/USD | C-M15-tweezer-bottom | 3/5 | 201.88455 | 199.23363 | 205.86093 | $75.00 | order placed |
| 12-04 07:50 | LTC/USD | C-M15-tweezer-bottom | 3/5 | 39.672631 | 39.223423 | 40.346442 | $75.00 | order placed |
| 12-04 07:50 | LTC/USD | C-M15-shooting-star | 3/5 | 39.317369 | 39.766577 | 38.643558 | $75.00 | paper-graded (spot cannot short) |
| 12-04 07:50 | ADA/USD | C-M15-tweezer-bottom | 4/5 | 0.14056884 | 0.1385279 | 0.14363024 | $100.00 | order placed |
| 12-04 07:50 | XRP/USD | C-M15-bull-harami | 4/5 | 0.84386356 | 0.83179111 | 0.86197223 | $100.00 | not fired (guard/duplicate) |
| 12-04 07:50 | XRP/USD | C-M15-tweezer-bottom | 4/5 | 0.84386356 | 0.83179111 | 0.86197223 | $100.00 | not fired (guard/duplicate) |
| 12-04 07:50 | XRP/USD | S13-ichimoku-short | 3/5 | 0.82995466 | 0.88594067 | 0.79790175 | $75.00 | not fired (guard/duplicate) |
| 12-04 07:50 | ETH/USD | S25-session-break-short | 4/5 | 1570.0935 | 1598.693 | 1521.5208 | $100.00 | paper-graded (spot cannot short) |
| 12-04 07:50 | BTC/USD | C-M15-tweezer-bottom | 4/5 | 51574.078 | 50751.704 | 52807.64 | $100.00 | order placed |
| 12-04 07:50 | BTC/USD | S25-session-break-short | 4/5 | 51509.322 | 52417.257 | 49988.716 | $100.00 | paper-graded (spot cannot short) |
| 12-04 07:50 | BTC/USD | S13-ichimoku-short | 4/5 | 50669.782 | 55459.335 | 48339.374 | $100.00 | paper-graded (spot cannot short) |

## Accuracy so far

19 graded outcomes (6 win / 12 loss / 1 scratch) · win rate 33% · avg -0.53R · sizing today: score 3 -> $75.00 · score 4 -> $100.00 · score 5 -> $125.00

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
