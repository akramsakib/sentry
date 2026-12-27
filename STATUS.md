# Sentry — live status

_Written by the bot at the end of every cycle. Never edited by hand — if it disagrees with `journal.md`, the journal is right._

**2026-12-27 07:46 UTC** · venue `shadow-ledger(okx-no-key)` → shadow book (paper) · cash $-102,810.15 · equity $76,119.19

_Venue cost: 0.02 % maker / 0.05 % taker per side · **$976.08 paid on this book to date** · every graded R is net of it · live orders refused when the fee costs more than 0.25R of the trade's own risk_

## Orders resting on the book now (3)

| symbol | order | trigger | size | notional | risk | tape | to trigger | age |
|---|---|---|---|---|---|---|---|---|
| DOGE/USD | buy_stop | 0.0489 | 158657 | $7,758 | $100.00 | 0.0489 | +0.00% | 0 min |
| DOGE/USD | buy_stop | 0.0489 | 158657 | $7,758 | $100.00 | 0.0489 | +0.00% | 0 min |
| XRP/USD | buy_stop | 0.8076 | 12743.8 | $10,292 | $100.00 | 0.8076 | +0.00% | 0 min |

_Entries expire after 6 h (`pending_ttl_h`): a breakout trigger from 6 hours ago is not the same trade, it is just an old order._

## Positions (3)

| symbol | qty | entry | mark | P&L | stop | target | R held |
|---|---|---|---|---|---|---|---|
| BTC/USD | 0.0148865 | 48624 | 49587.09 | $14.34 | 45265.244 | 49965.24 | +0.29R |
| ETH/USD | 5.49877 | 1546.7664 | 1590.5 | $240.48 | 1524.034 | 1580.8649 | +1.92R |
| SOL/USD | 13.6935 | 61.578792 | 60.29 | $-17.65 | 57.927416 | 63.202283 | -0.35R |

## Last 12 signals (2104 ever logged)

| time | symbol | skill | score | entry | stop | target | size | outcome |
|---|---|---|---|---|---|---|---|---|
| 12-27 07:46 | AVAX/USD | C-M15-bear-harami | 3/5 | 5.7433707 | 5.7690732 | 5.704817 | $75.00 | paper-graded (spot cannot short) |
| 12-27 07:46 | AVAX/USD | S13-ichimoku-short | 3/5 | 5.7555561 | 5.7463878 | 5.6811558 | $75.00 | paper-graded (spot cannot short) |
| 12-27 07:46 | LTC/USD | C-M15-tweezer-top | 3/5 | 41.892172 | 42.079569 | 41.611078 | $75.00 | paper-graded (spot cannot short) |
| 12-27 07:46 | LINK/USD | C-M15-bear-harami | 4/5 | 7.7991793 | 7.8390518 | 7.7393704 | $100.00 | paper-graded (spot cannot short) |
| 12-27 07:46 | LINK/USD | C-M15-tweezer-top | 4/5 | 7.7991793 | 7.8390518 | 7.7393704 | $100.00 | paper-graded (spot cannot short) |
| 12-27 07:46 | LINK/USD | S13-ichimoku-short | 3/5 | 7.8327689 | 7.8129622 | 7.7339439 | $75.00 | paper-graded (spot cannot short) |
| 12-27 07:46 | ADA/USD | C-M15-bear-engulfing | 4/5 | 0.12689924 | 0.12775191 | 0.12562023 | $100.00 | paper-graded (spot cannot short) |
| 12-27 07:46 | ADA/USD | C-M15-marubozu | 4/5 | 0.12689924 | 0.12775191 | 0.12562023 | $100.00 | paper-graded (spot cannot short) |
| 12-27 07:46 | ADA/USD | S13-ichimoku-short | 3/5 | 0.12734886 | 0.12715229 | 0.12528321 | $75.00 | paper-graded (spot cannot short) |
| 12-27 07:46 | DOGE/USD | C-M15-tweezer-top | 4/5 | 0.04863789 | 0.04891029 | 0.04822928 | $100.00 | paper-graded (spot cannot short) |
| 12-27 07:46 | DOGE/USD | C-H1-tweezer-bottom | 4/5 | 0.04852211 | 0.04826971 | 0.04890072 | $100.00 | order placed |
| 12-27 07:46 | DOGE/USD | C-H1-bull-engulfing | 4/5 | 0.04852211 | 0.04826971 | 0.04890072 | $100.00 | order placed |

## Accuracy so far

37 graded outcomes (18 win / 17 loss / 2 scratch) · win rate 51% · avg +0.59R · sizing today: score 3 -> $75.00 · score 4 -> $100.00 · score 5 -> $125.00

_Risk per trade is this bot's own decision: it scales with the accuracy it has demonstrated on its own fills, bounded by `min_risk`/`max_risk`, then by `live_max_risk` on a live venue._

## This cycle: 3 new order(s), 10 symbols scanned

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
