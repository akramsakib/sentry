# Sentry — live status

_Written by the bot at the end of every cycle. Never edited by hand — if it disagrees with `journal.md`, the journal is right._

**2027-01-02 00:01 UTC** · venue `shadow-ledger(okx-no-key)` → shadow book (paper) · cash $-202,078.50 · equity $63,531.53

_Venue cost: 0.02 % maker / 0.05 % taker per side · **$1,120.12 paid on this book to date** · every graded R is net of it · live orders refused when the fee costs more than 0.25R of the trade's own risk_

## Orders resting on the book now (3)

| symbol | order | trigger | size | notional | risk | tape | to trigger | age |
|---|---|---|---|---|---|---|---|---|
| ADA/USD | buy_stop | 0.12873202 | 35781.2 | $4,606 | $75.00 | 0.1222 | +5.35% | 331 min |
| ADA/USD | buy_stop | 0.1285 | 17307.7 | $2,224 | $75.00 | 0.1222 | +5.16% | 331 min |
| XRP/USD | buy_stop | 0.73183243 | 8914.23 | $6,524 | $75.00 | 0.7293 | +0.35% | 0 min |

_Entries expire after 6 h (`pending_ttl_h`): a breakout trigger from 6 hours ago is not the same trade, it is just an old order._

## Positions (3)

| symbol | qty | entry | mark | P&L | stop | target | R held |
|---|---|---|---|---|---|---|---|
| BTC/USD | 0.0148865 | 48624 | 47249.62 | $-20.46 | 45265.244 | 49965.24 | -0.41R |
| ETH/USD | 3.22096 | 1585.48 | 1544.59 | $-131.70 | 1554.4333 | 1623.6833 | -1.32R |
| SOL/USD | 13.6935 | 61.578792 | 58.46 | $-42.71 | 57.927416 | 63.202283 | -0.85R |

## Last 12 signals (2468 ever logged)

| time | symbol | skill | score | entry | stop | target | size | outcome |
|---|---|---|---|---|---|---|---|---|
| 01-02 00:01 | AVAX/USD | S16-inside-short | 4/5 | 5.3420259 | 5.4319353 | 5.2583885 | $100.00 | paper-graded (spot cannot short) |
| 01-02 00:01 | AVAX/USD | S11-dc55-short | 4/5 | 5.4380259 | 5.4798446 | 5.3125698 | $100.00 | paper-graded (spot cannot short) |
| 01-02 00:01 | AVAX/USD | S11-dc20-short | 4/5 | 5.4590259 | 5.5008446 | 5.3335698 | $100.00 | paper-graded (spot cannot short) |
| 01-02 00:01 | AVAX/USD | S18-rsi2-short | 3/5 | 5.408 | 5.4796892 | 5.3183885 | $75.00 | paper-graded (spot cannot short) |
| 01-02 00:01 | BCH/USD | S16-inside-short | 3/5 | 178.6911 | 181.11726 | 176.18643 | $75.00 | paper-graded (spot cannot short) |
| 01-02 00:01 | BCH/USD | S18-rsi2-short | 3/5 | 180.37 | 182.51686 | 177.68643 | $75.00 | paper-graded (spot cannot short) |
| 01-02 00:01 | LTC/USD | S16-inside-short | 4/5 | 38.638666 | 39.283336 | 38.059987 | $100.00 | paper-graded (spot cannot short) |
| 01-02 00:01 | LTC/USD | S11-dc20-short | 4/5 | 39.398666 | 39.688005 | 38.530647 | $100.00 | paper-graded (spot cannot short) |
| 01-02 00:01 | LTC/USD | S18-rsi2-short | 3/5 | 39.2 | 39.696011 | 38.579987 | $75.00 | paper-graded (spot cannot short) |
| 01-02 00:01 | LINK/USD | S16-inside-short | 4/5 | 7.138271 | 7.2498224 | 7.0160656 | $100.00 | paper-graded (spot cannot short) |
| 01-02 00:01 | LINK/USD | S11-dc55-short | 4/5 | 7.263271 | 7.3243738 | 7.0799629 | $100.00 | paper-graded (spot cannot short) |
| 01-02 00:01 | LINK/USD | S11-dc20-short | 4/5 | 7.263271 | 7.3243738 | 7.0799629 | $100.00 | paper-graded (spot cannot short) |

## Accuracy so far

43 graded outcomes (21 win / 20 loss / 2 scratch) · win rate 51% · avg +0.50R · sizing today: score 3 -> $75.00 · score 4 -> $100.00 · score 5 -> $125.00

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
