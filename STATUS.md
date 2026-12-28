# Sentry — live status

_Written by the bot at the end of every cycle. Never edited by hand — if it disagrees with `journal.md`, the journal is right._

**2026-12-28 02:47 UTC** · venue `shadow-ledger(okx-no-key)` → shadow book (paper) · cash $-103,322.45 · equity $71,933.40

_Venue cost: 0.02 % maker / 0.05 % taker per side · **$1,018.16 paid on this book to date** · every graded R is net of it · live orders refused when the fee costs more than 0.25R of the trade's own risk_

## Orders resting on the book now (3)

| symbol | order | trigger | size | notional | risk | tape | to trigger | age |
|---|---|---|---|---|---|---|---|---|
| ETH/USD | buy_limit | 1560.05 | 8.83889 | $13,789 | $75.00 | 1560.05 | +0.00% | 0 min |
| ETH/USD | buy_stop | 1581.9042 | 5.1512 | $8,149 | $75.00 | 1560.05 | +1.40% | 0 min |
| ETH/USD | buy_stop | 1567.1542 | 6.88245 | $10,786 | $100.00 | 1560.05 | +0.46% | 0 min |

_Entries expire after 6 h (`pending_ttl_h`): a breakout trigger from 6 hours ago is not the same trade, it is just an old order._

## Positions (3)

| symbol | qty | entry | mark | P&L | stop | target | R held |
|---|---|---|---|---|---|---|---|
| BTC/USD | 0.0148865 | 48624 | 48475.66 | $-2.21 | 45265.244 | 49965.24 | -0.04R |
| DOGE/USD | 272487 | 0.04863 | 0.0475 | $-307.91 | 0.04826301 | 0.04900247 | -3.08R |
| SOL/USD | 13.6935 | 61.578792 | 59.15 | $-33.26 | 57.927416 | 63.202283 | -0.67R |

## Last 12 signals (2154 ever logged)

| time | symbol | skill | score | entry | stop | target | size | outcome |
|---|---|---|---|---|---|---|---|---|
| 12-28 02:47 | LTC/USD | C-H1-tweezer-top | 3/5 | 41.523791 | 41.930523 | 40.913693 | $75.00 | paper-graded (spot cannot short) |
| 12-28 02:47 | LTC/USD | S13-ichimoku-short | 3/5 | 41.605686 | 42.248628 | 40.863398 | $75.00 | paper-graded (spot cannot short) |
| 12-28 02:47 | ADA/USD | S13-ichimoku-short | 3/5 | 0.12310064 | 0.12554873 | 0.120376 | $75.00 | paper-graded (spot cannot short) |
| 12-28 02:47 | DOGE/USD | C-M15-hammer/takuri | 4/5 | 0.04794685 | 0.04753287 | 0.04856783 | $100.00 | not fired (guard/duplicate) |
| 12-28 02:47 | DOGE/USD | S4-band-fade-long | 3/5 | 0.04792251 | 0.04733888 | 0.048583 | $75.00 | not fired (guard/duplicate) |
| 12-28 02:47 | SOL/USD | C-M15-hammer/takuri | 4/5 | 59.594763 | 59.143093 | 60.272269 | $100.00 | not fired (guard/duplicate) |
| 12-28 02:47 | SOL/USD | C-H1-homing-pigeon | 4/5 | 59.834763 | 59.303093 | 60.632269 | $100.00 | not fired (guard/duplicate) |
| 12-28 02:47 | SOL/USD | C-H1-dragonfly | 4/5 | 59.834763 | 59.303093 | 60.632269 | $100.00 | not fired (guard/duplicate) |
| 12-28 02:47 | XRP/USD | S13-ichimoku-short | 3/5 | 0.78104899 | 0.79955203 | 0.76668514 | $75.00 | paper-graded (spot cannot short) |
| 12-28 02:47 | ETH/USD | C-M15-dragonfly | 4/5 | 1567.1542 | 1552.6245 | 1588.9488 | $100.00 | order placed |
| 12-28 02:47 | ETH/USD | C-H1-homing-pigeon | 3/5 | 1581.9042 | 1567.3445 | 1603.7438 | $75.00 | order placed |
| 12-28 02:47 | ETH/USD | S4-band-fade-long | 3/5 | 1569.3647 | 1551.5648 | 1590.914 | $75.00 | order placed |

## Accuracy so far

39 graded outcomes (19 win / 18 loss / 2 scratch) · win rate 51% · avg +0.59R · sizing today: score 3 -> $50.00 · score 4 -> $50.00 · score 5 -> $62.00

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
