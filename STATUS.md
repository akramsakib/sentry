# Sentry — live status

_Written by the bot at the end of every cycle. Never edited by hand — if it disagrees with `journal.md`, the journal is right._

**2026-12-29 19:04 UTC** · venue `shadow-ledger(okx-no-key)` → shadow book (paper) · cash $-131,510.03 · equity $67,635.34

_Venue cost: 0.02 % maker / 0.05 % taker per side · **$1,029.71 paid on this book to date** · every graded R is net of it · live orders refused when the fee costs more than 0.25R of the trade's own risk_

## Orders resting on the book now (2)

| symbol | order | trigger | size | notional | risk | tape | to trigger | age |
|---|---|---|---|---|---|---|---|---|
| DOGE/USD | buy_stop | 0.0460368 | 97312.2 | $4,480 | $50.00 | 0.04605 | -0.03% | 0 min |
| DOGE/USD | buy_stop | 0.0460368 | 149786 | $6,896 | $50.00 | 0.04605 | -0.03% | 0 min |

_Entries expire after 6 h (`pending_ttl_h`): a breakout trigger from 6 hours ago is not the same trade, it is just an old order._

## Positions (2)

| symbol | qty | entry | mark | P&L | stop | target | R held |
|---|---|---|---|---|---|---|---|
| BTC/USD | 0.0148865 | 48624 | 47897.11 | $-10.82 | 45265.244 | 49965.24 | -0.22R |
| SOL/USD | 13.6935 | 61.578792 | 59.06 | $-34.49 | 57.927416 | 63.202283 | -0.69R |

## Last 12 signals (2223 ever logged)

| time | symbol | skill | score | entry | stop | target | size | outcome |
|---|---|---|---|---|---|---|---|---|
| 12-29 19:04 | AVAX/USD | C-M15-shooting-star | 3/5 | 5.4844347 | 5.5244133 | 5.4244667 | $50.00 | paper-graded (spot cannot short) |
| 12-29 19:04 | AVAX/USD | S13-ichimoku-short | 4/5 | 5.506152 | 5.613696 | 5.4125629 | $50.00 | paper-graded (spot cannot short) |
| 12-29 19:04 | BCH/USD | S13-ichimoku-short | 3/5 | 178.93668 | 183.76663 | 175.4747 | $50.00 | paper-graded (spot cannot short) |
| 12-29 19:04 | LTC/USD | C-H1-gravestone | 4/5 | 39.967607 | 40.615983 | 38.995042 | $50.00 | paper-graded (spot cannot short) |
| 12-29 19:04 | LTC/USD | S23-upthrust-short | 4/5 | 39.967607 | 40.615983 | 38.972598 | $50.00 | paper-graded (spot cannot short) |
| 12-29 19:04 | LINK/USD | S13-ichimoku-short | 4/5 | 7.3791552 | 7.6036896 | 7.2172759 | $50.00 | paper-graded (spot cannot short) |
| 12-29 19:04 | ADA/USD | C-H1-shooting-star | 4/5 | 0.12177319 | 0.12381702 | 0.11870745 | $50.00 | paper-graded (spot cannot short) |
| 12-29 19:04 | ADA/USD | S13-ichimoku-short | 4/5 | 0.12190979 | 0.12398043 | 0.11931021 | $50.00 | paper-graded (spot cannot short) |
| 12-29 19:04 | DOGE/USD | C-M15-bull-harami | 3/5 | 0.0460368 | 0.04570299 | 0.04653753 | $50.00 | order placed |
| 12-29 19:04 | DOGE/USD | S22-rsi-bull-div | 4/5 | 0.0460368 | 0.04552299 | 0.04680753 | $50.00 | order placed |
| 12-29 19:04 | DOGE/USD | S13-ichimoku-short | 3/5 | 0.04597979 | 0.04695541 | 0.04502031 | $50.00 | paper-graded (spot cannot short) |
| 12-29 19:04 | XRP/USD | C-H1-tweezer-top | 4/5 | 0.74541139 | 0.75337152 | 0.73347119 | $50.00 | paper-graded (spot cannot short) |

## Accuracy so far

40 graded outcomes (19 win / 19 loss / 2 scratch) · win rate 50% · avg +0.49R · sizing today: score 3 -> $50.00 · score 4 -> $50.00 · score 5 -> $62.00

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
