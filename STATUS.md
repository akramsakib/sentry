# Sentry — live status

_Written by the bot at the end of every cycle. Never edited by hand — if it disagrees with `journal.md`, the journal is right._

**2026-12-28 10:27 UTC** · venue `shadow-ledger(okx-no-key)` → shadow book (paper) · cash $-108,398.86 · equity $69,169.90

_Venue cost: 0.02 % maker / 0.05 % taker per side · **$1,020.76 paid on this book to date** · every graded R is net of it · live orders refused when the fee costs more than 0.25R of the trade's own risk_

## Orders resting on the book now (4)

| symbol | order | trigger | size | notional | risk | tape | to trigger | age |
|---|---|---|---|---|---|---|---|---|
| DOGE/USD | buy_stop | 0.04715 | 86917.2 | $4,098 | $50.00 | 0.047 | +0.32% | 0 min |
| LINK/USD | buy_limit | 7.475 | 698.227 | $5,219 | $50.00 | 7.457 | +0.24% | 0 min |
| XRP/USD | buy_stop | 0.7708747 | 11207.1 | $8,639 | $50.00 | 0.7682 | +0.35% | 0 min |
| XRP/USD | buy_stop | 0.7708747 | 11207.1 | $8,639 | $50.00 | 0.7682 | +0.35% | 0 min |

_Entries expire after 6 h (`pending_ttl_h`): a breakout trigger from 6 hours ago is not the same trade, it is just an old order._

## Positions (2)

| symbol | qty | entry | mark | P&L | stop | target | R held |
|---|---|---|---|---|---|---|---|
| BTC/USD | 0.0148865 | 48624 | 48243.42 | $-5.67 | 45265.244 | 49965.24 | -0.11R |
| SOL/USD | 13.6935 | 61.578792 | 58.58 | $-41.06 | 57.927416 | 63.202283 | -0.82R |

## Last 12 signals (2170 ever logged)

| time | symbol | skill | score | entry | stop | target | size | outcome |
|---|---|---|---|---|---|---|---|---|
| 12-28 10:27 | AVAX/USD | S13-ichimoku-short | 3/5 | 5.5664767 | 5.6845466 | 5.4636586 | $50.00 | paper-graded (spot cannot short) |
| 12-28 10:27 | BCH/USD | S13-ichimoku-short | 3/5 | 181.07802 | 185.10395 | 177.49769 | $50.00 | paper-graded (spot cannot short) |
| 12-28 10:27 | LINK/USD | S13-ichimoku-short | 3/5 | 7.4642585 | 7.709983 | 7.3174582 | $50.00 | paper-graded (spot cannot short) |
| 12-28 10:27 | LINK/USD | S18-ma-revert-long | 3/5 | 7.475 | 7.4033901 | 7.6557363 | $50.00 | order placed |
| 12-28 10:27 | DOGE/USD | C-M15-shooting-star | 3/5 | 0.0469539 | 0.04719526 | 0.04659186 | $50.00 | paper-graded (spot cannot short) |
| 12-28 10:27 | DOGE/USD | C-H1-homing-pigeon | 3/5 | 0.0470961 | 0.04657474 | 0.04787814 | $50.00 | order placed |
| 12-28 10:27 | DOGE/USD | S13-ichimoku-short | 3/5 | 0.04708085 | 0.04810331 | 0.04613575 | $50.00 | paper-graded (spot cannot short) |
| 12-28 10:27 | DOGE/USD | S18-rsi2-short | 4/5 | 0.04715 | 0.04770323 | 0.04645846 | $50.00 | paper-graded (spot cannot short) |
| 12-28 10:27 | SOL/USD | S13-ichimoku-short | 3/5 | 58.60023 | 59.81954 | 57.510042 | $50.00 | not fired (guard/duplicate) |
| 12-28 10:27 | XRP/USD | C-M15-three-outside-up | 3/5 | 0.7708747 | 0.76641326 | 0.77756686 | $50.00 | order placed |
| 12-28 10:27 | XRP/USD | C-M15-bull-engulfing | 3/5 | 0.7708747 | 0.76641326 | 0.77756686 | $50.00 | order placed |
| 12-28 10:27 | ETH/USD | S13-ichimoku-short | 3/5 | 1533.723 | 1573.659 | 1505.064 | $50.00 | paper-graded (spot cannot short) |

## Accuracy so far

40 graded outcomes (19 win / 19 loss / 2 scratch) · win rate 50% · avg +0.49R · sizing today: score 3 -> $50.00 · score 4 -> $50.00 · score 5 -> $62.00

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
