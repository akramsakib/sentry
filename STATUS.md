# Sentry — live status

_Written by the bot at the end of every cycle. Never edited by hand — if it disagrees with `journal.md`, the journal is right._

**2027-01-02 12:58 UTC** · venue `shadow-ledger(okx-no-key)` → shadow book (paper) · cash $-190,274.44 · equity $58,501.64

_Venue cost: 0.02 % maker / 0.05 % taker per side · **$1,139.74 paid on this book to date** · every graded R is net of it · live orders refused when the fee costs more than 0.25R of the trade's own risk_

## Orders resting on the book now (2)

| symbol | order | trigger | size | notional | risk | tape | to trigger | age |
|---|---|---|---|---|---|---|---|---|
| ADA/USD | buy_stop | 0.11804478 | 74497.9 | $8,794 | $75.00 | 0.1177 | +0.29% | 0 min |
| LTC/USD | buy_stop | 38.807742 | 158.865 | $6,165 | $75.00 | 38.54 | +0.69% | 0 min |

_Entries expire after 6 h (`pending_ttl_h`): a breakout trigger from 6 hours ago is not the same trade, it is just an old order._

## Positions (3)

| symbol | qty | entry | mark | P&L | stop | target | R held |
|---|---|---|---|---|---|---|---|
| BTC/USD | 0.0148865 | 48624 | 46951.33 | $-24.90 | 45265.244 | 49965.24 | -0.50R |
| ETH/USD | 3.22096 | 1585.48 | 1524.19 | $-197.41 | 1554.4333 | 1623.6833 | -1.97R |
| SOL/USD | 13.6935 | 61.578792 | 57.45 | $-56.54 | 57.927416 | 63.202283 | -1.13R |

## Last 12 signals (2508 ever logged)

| time | symbol | skill | score | entry | stop | target | size | outcome |
|---|---|---|---|---|---|---|---|---|
| 01-02 12:58 | BCH/USD | C-M15-three-inside-down | 3/5 | 177.24454 | 178.63365 | 175.16088 | $75.00 | paper-graded (spot cannot short) |
| 01-02 12:58 | LTC/USD | C-M15-three-outside-up | 3/5 | 38.807742 | 38.335645 | 39.515889 | $75.00 | order placed |
| 01-02 12:58 | ADA/USD | C-M15-three-outside-up | 3/5 | 0.11804478 | 0.11703804 | 0.1195549 | $75.00 | order placed |
| 01-02 12:58 | DOGE/USD | C-M15-tweezer-top | 5/5 | 0.04376759 | 0.04406603 | 0.04331992 | $125.00 | paper-graded (spot cannot short) |
| 01-02 12:58 | DOGE/USD | S23-upthrust-short | 4/5 | 0.04366759 | 0.04415603 | 0.04292849 | $100.00 | paper-graded (spot cannot short) |
| 01-02 12:58 | SOL/USD | C-H1-three-outside-up | 3/5 | 57.824781 | 57.203046 | 58.757384 | $75.00 | not fired (guard/duplicate) |
| 01-02 12:58 | SOL/USD | C-H1-bull-engulfing | 3/5 | 57.824781 | 57.203046 | 58.757384 | $75.00 | not fired (guard/duplicate) |
| 01-02 12:58 | ETH/USD | C-H1-three-outside-up | 4/5 | 1532.6034 | 1515.4916 | 1558.2711 | $100.00 | not fired (guard/duplicate) |
| 01-02 12:58 | ETH/USD | C-H1-tweezer-bottom | 4/5 | 1532.6034 | 1515.4916 | 1558.2711 | $100.00 | not fired (guard/duplicate) |
| 01-02 12:58 | BTC/USD | C-M15-three-inside-down | 3/5 | 46981.659 | 47314.403 | 46482.542 | $75.00 | not fired (guard/duplicate) |
| 01-02 12:58 | BTC/USD | C-M15-evening-star | 3/5 | 46981.659 | 47314.403 | 46482.542 | $75.00 | not fired (guard/duplicate) |
| 01-02 12:58 | BTC/USD | C-M15-tweezer-top | 3/5 | 46981.659 | 47314.403 | 46482.542 | $75.00 | not fired (guard/duplicate) |

## Accuracy so far

43 graded outcomes (21 win / 20 loss / 2 scratch) · win rate 51% · avg +0.50R · sizing today: score 3 -> $75.00 · score 4 -> $100.00 · score 5 -> $125.00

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
