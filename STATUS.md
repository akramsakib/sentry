# Sentry — live status

_Written by the bot at the end of every cycle. Never edited by hand — if it disagrees with `journal.md`, the journal is right._

**2026-12-16 18:21 UTC** · venue `shadow-ledger(okx-no-key)` → shadow book (paper) · cash $-132,526.91 · equity $49,102.76

_Venue cost: 0.02 % maker / 0.05 % taker per side · **$692.80 paid on this book to date** · every graded R is net of it · live orders refused when the fee costs more than 0.25R of the trade's own risk_

## Orders resting on the book now (5)

| symbol | order | trigger | size | notional | risk | tape | to trigger | age |
|---|---|---|---|---|---|---|---|---|
| BTC/USD | buy_stop | 43023.138 | 0.15526 | $6,680 | $100.00 | 42621.5 | +0.94% | 0 min |
| DOGE/USD | buy_stop | 0.04320343 | 103162 | $4,457 | $75.00 | 0.04276 | +1.04% | 0 min |
| LTC/USD | buy_stop | 40.887827 | 92.8914 | $3,798 | $75.00 | 40.38 | +1.26% | 0 min |
| SOL/USD | buy_stop | 53.90623 | 120.22 | $6,481 | $100.00 | 53.09 | +1.54% | 0 min |
| SOL/USD | buy_stop | 53.90623 | 90.1653 | $4,860 | $75.00 | 53.09 | +1.54% | 0 min |

_Entries expire after 6 h (`pending_ttl_h`): a breakout trigger from 6 hours ago is not the same trade, it is just an old order._

## Positions (1)

| symbol | qty | entry | mark | P&L | stop | target | R held |
|---|---|---|---|---|---|---|---|
| ETH/USD | 0.752377 | 1412.2012 | 1316.48 | $-72.02 | 1312.5171 | 1561.7273 | -0.96R |

## Last 12 signals (1472 ever logged)

| time | symbol | skill | score | entry | stop | target | size | outcome |
|---|---|---|---|---|---|---|---|---|
| 12-16 18:21 | BCH/USD | S13-ichimoku-short | 3/5 | 173.97857 | 180.31286 | 169.85906 | $75.00 | paper-graded (spot cannot short) |
| 12-16 18:21 | LTC/USD | C-H1-homing-pigeon | 3/5 | 40.887827 | 40.080433 | 42.098918 | $75.00 | order placed |
| 12-16 18:21 | LINK/USD | S13-ichimoku-short | 4/5 | 6.7235478 | 6.9724044 | 6.5533675 | $100.00 | paper-graded (spot cannot short) |
| 12-16 18:21 | LINK/USD | S11-dc55-short | 4/5 | 6.7256985 | 6.7838089 | 6.5513675 | $100.00 | paper-graded (spot cannot short) |
| 12-16 18:21 | LINK/USD | S11-dc20-short | 4/5 | 6.7286985 | 6.7868089 | 6.5543675 | $100.00 | paper-graded (spot cannot short) |
| 12-16 18:21 | ADA/USD | S13-ichimoku-short | 3/5 | 0.11709225 | 0.1201655 | 0.11425303 | $75.00 | paper-graded (spot cannot short) |
| 12-16 18:21 | DOGE/USD | C-H1-tweezer-bottom | 3/5 | 0.04320343 | 0.04247642 | 0.04429394 | $75.00 | order placed |
| 12-16 18:21 | SOL/USD | C-H1-hammer/takuri | 3/5 | 53.90623 | 53.074425 | 55.153938 | $75.00 | order placed |
| 12-16 18:21 | SOL/USD | S23-spring-long | 4/5 | 53.90623 | 53.074425 | 55.170889 | $100.00 | order placed |
| 12-16 18:21 | SOL/USD | S13-ichimoku-short | 3/5 | 53.000655 | 55.08869 | 51.642938 | $75.00 | paper-graded (spot cannot short) |
| 12-16 18:21 | ETH/USD | S23-spring-long | 4/5 | 1323.2296 | 1297.8961 | 1361.9336 | $100.00 | not fired (guard/duplicate) |
| 12-16 18:21 | ETH/USD | S13-ichimoku-short | 3/5 | 1313.6756 | 1367.9987 | 1276.1695 | $75.00 | not fired (guard/duplicate) |

## Accuracy so far

23 graded outcomes (8 win / 14 loss / 1 scratch) · win rate 36% · avg -0.84R · sizing today: score 3 -> $75.00 · score 4 -> $100.00 · score 5 -> $125.00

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
