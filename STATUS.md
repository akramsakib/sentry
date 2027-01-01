# Sentry — live status

_Written by the bot at the end of every cycle. Never edited by hand — if it disagrees with `journal.md`, the journal is right._

**2027-01-01 02:53 UTC** · venue `shadow-ledger(okx-no-key)` → shadow book (paper) · cash $-185,887.36 · equity $70,599.11

_Venue cost: 0.02 % maker / 0.05 % taker per side · **$1,089.65 paid on this book to date** · every graded R is net of it · live orders refused when the fee costs more than 0.25R of the trade's own risk_

## Orders resting on the book now (1)

| symbol | order | trigger | size | notional | risk | tape | to trigger | age |
|---|---|---|---|---|---|---|---|---|
| BCH/USD | buy_stop | 183.6 | 53.7105 | $9,861 | $100.00 | 183.67 | -0.04% | 0 min |

_Entries expire after 6 h (`pending_ttl_h`): a breakout trigger from 6 hours ago is not the same trade, it is just an old order._

## Positions (4)

| symbol | qty | entry | mark | P&L | stop | target | R held |
|---|---|---|---|---|---|---|---|
| BTC/USD | 0.0148865 | 48624 | 49228.66 | $9.00 | 45265.244 | 49965.24 | +0.18R |
| DOGE/USD | 96239 | 0.04600266 | 0.04613 | $12.26 | 0.04522335 | 0.04717162 | +0.16R |
| ETH/USD | 3.22096 | 1585.48 | 1590.87 | $17.36 | 1554.4333 | 1623.6833 | +0.17R |
| SOL/USD | 13.6935 | 61.578792 | 59.95 | $-22.30 | 57.927416 | 63.202283 | -0.45R |

## Last 12 signals (2411 ever logged)

| time | symbol | skill | score | entry | stop | target | size | outcome |
|---|---|---|---|---|---|---|---|---|
| 01-01 02:53 | AVAX/USD | C-M15-bear-harami | 3/5 | 5.48965 | 5.5173751 | 5.4480623 | $75.00 | paper-graded (spot cannot short) |
| 01-01 02:53 | AVAX/USD | C-H1-shooting-star | 4/5 | 5.49465 | 5.5573751 | 5.4005624 | $100.00 | paper-graded (spot cannot short) |
| 01-01 02:53 | BCH/USD | S22-rsi-bull-div | 4/5 | 183.43073 | 181.73817 | 185.96958 | $100.00 | order placed |
| 01-01 02:53 | BCH/USD | S13-ichimoku-short | 3/5 | 183.3289 | 188.1722 | 179.62388 | $75.00 | paper-graded (spot cannot short) |
| 01-01 02:53 | LTC/USD | S13-ichimoku-short | 4/5 | 39.995972 | 40.798057 | 39.257584 | $100.00 | paper-graded (spot cannot short) |
| 01-01 02:53 | LTC/USD | S18-rsi2-short | 4/5 | 40.05 | 40.482227 | 39.509717 | $100.00 | paper-graded (spot cannot short) |
| 01-01 02:53 | LINK/USD | C-M15-gravestone | 3/5 | 7.3716891 | 7.4167772 | 7.3040569 | $75.00 | paper-graded (spot cannot short) |
| 01-01 02:53 | LINK/USD | C-M15-shooting-star | 3/5 | 7.3716891 | 7.4167772 | 7.3040569 | $75.00 | paper-graded (spot cannot short) |
| 01-01 02:53 | LINK/USD | S13-ichimoku-short | 4/5 | 7.3875337 | 7.6534327 | 7.2171605 | $100.00 | paper-graded (spot cannot short) |
| 01-01 02:53 | ADA/USD | C-M15-bear-harami | 4/5 | 0.12324982 | 0.12407546 | 0.12201136 | $100.00 | paper-graded (spot cannot short) |
| 01-01 02:53 | ADA/USD | C-H1-evening-star | 3/5 | 0.12364982 | 0.12567546 | 0.12061136 | $75.00 | paper-graded (spot cannot short) |
| 01-01 02:53 | ADA/USD | S13-ichimoku-short | 4/5 | 0.12357473 | 0.12775055 | 0.12049599 | $100.00 | paper-graded (spot cannot short) |

## Accuracy so far

42 graded outcomes (20 win / 20 loss / 2 scratch) · win rate 50% · avg +0.51R · sizing today: score 3 -> $75.00 · score 4 -> $100.00 · score 5 -> $125.00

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
