# Sentry — live status

_Written by the bot at the end of every cycle. Never edited by hand — if it disagrees with `journal.md`, the journal is right._

**2026-12-31 01:45 UTC** · venue `shadow-ledger(okx-no-key)` → shadow book (paper) · cash $-193,974.94 · equity $79,768.23

_Venue cost: 0.02 % maker / 0.05 % taker per side · **$1,076.40 paid on this book to date** · every graded R is net of it · live orders refused when the fee costs more than 0.25R of the trade's own risk_

## Orders resting on the book now (2)

| symbol | order | trigger | size | notional | risk | tape | to trigger | age |
|---|---|---|---|---|---|---|---|---|
| ETH/USD | buy_limit | 1634.83 | 5.0152 | $8,199 | $112.00 | 1634.83 | +0.00% | 0 min |
| ETH/USD | buy_stop | 1637.6215 | 1.48159 | $2,426 | $112.00 | 1634.83 | +0.17% | 0 min |

_Entries expire after 6 h (`pending_ttl_h`): a breakout trigger from 6 hours ago is not the same trade, it is just an old order._

## Positions (4)

| symbol | qty | entry | mark | P&L | stop | target | R held |
|---|---|---|---|---|---|---|---|
| BTC/USD | 0.0148865 | 48624 | 50731.66 | $31.38 | 45265.244 | 49965.24 | +0.63R |
| DOGE/USD | 96239 | 0.04600266 | 0.04758 | $151.80 | 0.04522335 | 0.04717162 | +2.02R |
| SOL/USD | 13.6935 | 61.578792 | 60.94 | $-8.75 | 57.927416 | 63.202283 | -0.17R |
| XRP/USD | 8860.89 | 0.74586119 | 0.7651 | $170.47 | 0.73739703 | 0.75855742 | +2.27R |

## Last 12 signals (2322 ever logged)

| time | symbol | skill | score | entry | stop | target | size | outcome |
|---|---|---|---|---|---|---|---|---|
| 12-31 01:45 | AVAX/USD | S16-inside-short | 4/5 | 5.7735966 | 5.8590086 | 5.6839487 | $150.00 | paper-graded (spot cannot short) |
| 12-31 01:45 | AVAX/USD | S18-ma-revert-short | 3/5 | 5.766 | 5.8300342 | 5.5815147 | $112.00 | paper-graded (spot cannot short) |
| 12-31 01:45 | BCH/USD | S16-inside-short | 4/5 | 190.92269 | 194.40828 | 187.74034 | $150.00 | paper-graded (spot cannot short) |
| 12-31 01:45 | BCH/USD | S18-ma-revert-short | 3/5 | 189.71 | 191.98311 | 183.29498 | $112.00 | paper-graded (spot cannot short) |
| 12-31 01:45 | LTC/USD | S18-ma-revert-short | 3/5 | 40.96 | 41.377866 | 39.771462 | $112.00 | paper-graded (spot cannot short) |
| 12-31 01:45 | LTC/USD | S4-band-fade-short | 3/5 | 40.421837 | 41.210719 | 39.7545 | $112.00 | paper-graded (spot cannot short) |
| 12-31 01:45 | LINK/USD | C-M15-tweezer-top | 3/5 | 7.8871036 | 7.9687409 | 7.7646476 | $112.00 | paper-graded (spot cannot short) |
| 12-31 01:45 | LINK/USD | S18-ma-revert-short | 3/5 | 7.813 | 7.9119638 | 7.5082038 | $112.00 | paper-graded (spot cannot short) |
| 12-31 01:45 | DOGE/USD | S16-inside-short | 4/5 | 0.0477953 | 0.04848675 | 0.04702951 | $150.00 | not fired (guard/duplicate) |
| 12-31 01:45 | DOGE/USD | S16-inside-long | 3/5 | 0.0484047 | 0.04771325 | 0.04917049 | $112.00 | not fired (guard/duplicate) |
| 12-31 01:45 | DOGE/USD | S18-rsi2-long | 3/5 | 0.04761 | 0.04695361 | 0.04843049 | $112.00 | not fired (guard/duplicate) |
| 12-31 01:45 | SOL/USD | S16-inside-short | 4/5 | 61.413686 | 62.285784 | 60.485296 | $150.00 | not fired (guard/duplicate) |

## Accuracy so far

41 graded outcomes (20 win / 19 loss / 2 scratch) · win rate 51% · avg +0.54R · sizing today: score 3 -> $112.00 · score 4 -> $150.00 · score 5 -> $188.00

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
