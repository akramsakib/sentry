# Sentry — live status

_Written by the bot at the end of every cycle. Never edited by hand — if it disagrees with `journal.md`, the journal is right._

**2026-12-27 14:50 UTC** · venue `shadow-ledger(okx-no-key)` → shadow book (paper) · cash $-102,810.15 · equity $76,940.74

_Venue cost: 0.02 % maker / 0.05 % taker per side · **$982.71 paid on this book to date** · every graded R is net of it · live orders refused when the fee costs more than 0.25R of the trade's own risk_

## Orders resting on the book now (3)

| symbol | order | trigger | size | notional | risk | tape | to trigger | age |
|---|---|---|---|---|---|---|---|---|
| DOGE/USD | buy_stop | 0.0487788 | 183221 | $8,937 | $100.00 | 0.04853 | +0.51% | 0 min |
| DOGE/USD | buy_stop | 0.04863 | 272487 | $13,251 | $100.00 | 0.04853 | +0.21% | 0 min |
| XRP/USD | buy_stop | 0.80666286 | 11025.4 | $8,894 | $100.00 | 0.8032 | +0.43% | 0 min |

_Entries expire after 6 h (`pending_ttl_h`): a breakout trigger from 6 hours ago is not the same trade, it is just an old order._

## Positions (3)

| symbol | qty | entry | mark | P&L | stop | target | R held |
|---|---|---|---|---|---|---|---|
| BTC/USD | 0.0148865 | 48624 | 49914.72 | $19.21 | 45265.244 | 49965.24 | +0.38R |
| ETH/USD | 5.49877 | 1546.7664 | 1597.21 | $277.38 | 1524.034 | 1580.8649 | +2.22R |
| SOL/USD | 13.6935 | 61.578792 | 60.54 | $-14.22 | 57.927416 | 63.202283 | -0.28R |

## Last 12 signals (2124 ever logged)

| time | symbol | skill | score | entry | stop | target | size | outcome |
|---|---|---|---|---|---|---|---|---|
| 12-27 14:50 | AVAX/USD | S16-inside-short | 3/5 | 5.7510045 | 5.8059886 | 5.6950681 | $75.00 | paper-graded (spot cannot short) |
| 12-27 14:50 | BCH/USD | S16-inside-short | 3/5 | 185.25345 | 186.92638 | 183.48174 | $75.00 | paper-graded (spot cannot short) |
| 12-27 14:50 | LTC/USD | S16-inside-short | 3/5 | 42.559289 | 42.966777 | 42.129336 | $75.00 | paper-graded (spot cannot short) |
| 12-27 14:50 | LINK/USD | S16-inside-short | 3/5 | 7.8154629 | 7.9038427 | 7.7379436 | $75.00 | paper-graded (spot cannot short) |
| 12-27 14:50 | ADA/USD | C-H1-bear-harami | 4/5 | 0.12648648 | 0.12788379 | 0.12439051 | $100.00 | paper-graded (spot cannot short) |
| 12-27 14:50 | ADA/USD | C-H1-tweezer-top | 4/5 | 0.12648648 | 0.12788379 | 0.12439051 | $100.00 | paper-graded (spot cannot short) |
| 12-27 14:50 | ADA/USD | S16-inside-short | 3/5 | 0.12518648 | 0.12678379 | 0.12359723 | $75.00 | paper-graded (spot cannot short) |
| 12-27 14:50 | DOGE/USD | C-M15-hammer/takuri | 4/5 | 0.0485588 | 0.04826301 | 0.04900247 | $100.00 | order placed |
| 12-27 14:50 | DOGE/USD | C-H1-tweezer-top | 4/5 | 0.0486512 | 0.04910699 | 0.04796753 | $100.00 | paper-graded (spot cannot short) |
| 12-27 14:50 | DOGE/USD | S16-inside-short | 3/5 | 0.0482912 | 0.04883699 | 0.04774807 | $75.00 | paper-graded (spot cannot short) |
| 12-27 14:50 | DOGE/USD | S16-inside-long | 4/5 | 0.0487788 | 0.04823301 | 0.04932193 | $100.00 | order placed |
| 12-27 14:50 | SOL/USD | S16-inside-short | 3/5 | 60.04761 | 60.705975 | 59.454151 | $75.00 | not fired (guard/duplicate) |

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
