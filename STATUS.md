# Sentry — live status

_Written by the bot at the end of every cycle. Never edited by hand — if it disagrees with `journal.md`, the journal is right._

**2026-12-04 16:37 UTC** · venue `shadow-ledger(okx-no-key)` → shadow book (paper) · cash $-109,172.92 · equity $74,626.61

_Venue cost: 0.02 % maker / 0.05 % taker per side · **$535.20 paid on this book to date** · every graded R is net of it · live orders refused when the fee costs more than 0.25R of the trade's own risk_

## Orders resting on the book now (5)

| symbol | order | trigger | size | notional | risk | tape | to trigger | age |
|---|---|---|---|---|---|---|---|---|
| BTC/USD | buy_stop | 51531.191 | 0.100077 | $5,157 | $75.00 | 51007.8 | +1.03% | 0 min |
| DOGE/USD | buy_stop | 0.05509153 | 101991 | $5,619 | $75.00 | 0.05472 | +0.68% | 0 min |
| ETH/USD | buy_stop | 1567.0492 | 3.84771 | $6,030 | $75.00 | 1559.1 | +0.51% | 0 min |
| ETH/USD | buy_stop | 1567.0492 | 3.84771 | $6,030 | $75.00 | 1559.1 | +0.51% | 0 min |
| ETH/USD | buy_stop | 1567.0492 | 3.84771 | $6,030 | $75.00 | 1559.1 | +0.51% | 0 min |

_Entries expire after 6 h (`pending_ttl_h`): a breakout trigger from 6 hours ago is not the same trade, it is just an old order._

## Positions (1)

| symbol | qty | entry | mark | P&L | stop | target | R held |
|---|---|---|---|---|---|---|---|
| XRP/USD | 5578.33 | 0.9326 | 0.8023 | $-726.86 | 0.92035512 | 0.95060611 | -9.69R |

## Last 12 signals (1092 ever logged)

| time | symbol | skill | score | entry | stop | target | size | outcome |
|---|---|---|---|---|---|---|---|---|
| 12-04 16:37 | AVAX/USD | C-H1-evening-star | 4/5 | 6.0018485 | 6.1718786 | 5.7468034 | $100.00 | paper-graded (spot cannot short) |
| 12-04 16:37 | AVAX/USD | S13-ichimoku-short | 4/5 | 5.9562728 | 6.1829544 | 5.727668 | $100.00 | paper-graded (spot cannot short) |
| 12-04 16:37 | BCH/USD | S13-ichimoku-short | 3/5 | 195.4528 | 205.05439 | 187.97444 | $75.00 | paper-graded (spot cannot short) |
| 12-04 16:37 | LTC/USD | S13-ichimoku-short | 4/5 | 38.595685 | 40.23863 | 37.306711 | $100.00 | paper-graded (spot cannot short) |
| 12-04 16:37 | LINK/USD | C-H1-evening-star | 5/5 | 8.3790828 | 8.5907929 | 8.0615177 | $125.00 | paper-graded (spot cannot short) |
| 12-04 16:37 | LINK/USD | S13-ichimoku-short | 4/5 | 8.2841242 | 8.6167515 | 7.9988224 | $100.00 | paper-graded (spot cannot short) |
| 12-04 16:37 | ADA/USD | C-H1-evening-star | 5/5 | 0.13703467 | 0.14096331 | 0.13114172 | $125.00 | paper-graded (spot cannot short) |
| 12-04 16:37 | ADA/USD | S13-ichimoku-short | 4/5 | 0.13590201 | 0.14034598 | 0.13046284 | $100.00 | paper-graded (spot cannot short) |
| 12-04 16:37 | DOGE/USD | C-M15-tweezer-bottom | 3/5 | 0.05509153 | 0.05435617 | 0.05619457 | $75.00 | order placed |
| 12-04 16:37 | DOGE/USD | C-H1-tweezer-top | 4/5 | 0.05525847 | 0.05679383 | 0.05295543 | $100.00 | paper-graded (spot cannot short) |
| 12-04 16:37 | SOL/USD | S13-ichimoku-short | 4/5 | 63.99311 | 67.46878 | 61.302279 | $100.00 | paper-graded (spot cannot short) |
| 12-04 16:37 | SOL/USD | S11-dc20-short | 4/5 | 65.14874 | 66.06756 | 62.392279 | $100.00 | paper-graded (spot cannot short) |

## Accuracy so far

19 graded outcomes (6 win / 12 loss / 1 scratch) · win rate 33% · avg -0.53R · sizing today: score 3 -> $75.00 · score 4 -> $100.00 · score 5 -> $125.00

_Risk per trade is this bot's own decision: it scales with the accuracy it has demonstrated on its own fills, bounded by `min_risk`/`max_risk`, then by `live_max_risk` on a live venue._

## This cycle: 5 new order(s), 10 symbols scanned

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
