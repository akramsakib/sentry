# Sentry — live status

_Written by the bot at the end of every cycle. Never edited by hand — if it disagrees with `journal.md`, the journal is right._

**2026-12-21 06:15 UTC** · venue `shadow-ledger(okx-no-key)` → shadow book (paper) · cash $-59,411.64 · equity $73,129.36

_Venue cost: 0.02 % maker / 0.05 % taker per side · **$848.48 paid on this book to date** · every graded R is net of it · live orders refused when the fee costs more than 0.25R of the trade's own risk_

## Orders resting on the book now (2)

| symbol | order | trigger | size | notional | risk | tape | to trigger | age |
|---|---|---|---|---|---|---|---|---|
| BTC/USD | buy_stop | 45751.005 | 0.134224 | $6,141 | $75.00 | 45750.5 | +0.00% | 0 min |
| DOGE/USD | buy_stop | 0.04858 | 40035.7 | $1,945 | $75.00 | 0.04839 | +0.39% | 343 min |

_Entries expire after 6 h (`pending_ttl_h`): a breakout trigger from 6 hours ago is not the same trade, it is just an old order._

## Positions (4)

| symbol | qty | entry | mark | P&L | stop | target | R held |
|---|---|---|---|---|---|---|---|
| ADA/USD | 10526.3 | 0.1347 | 0.13056 | $-43.58 | 0.1252 | 0.151 | -0.44R |
| ETH/USD | 0.752377 | 1412.2012 | 1511.93 | $75.03 | 1312.5171 | 1561.7273 | +1.00R |
| LTC/USD | 63.6943 | 41.1 | 42.788 | $107.52 | 39.53 | 43.01 | +1.08R |
| XRP/USD | 3921.2 | 0.78676746 | 0.7685 | $-71.63 | 0.76126507 | 0.80545612 | -0.72R |

## Last 12 signals (1780 ever logged)

| time | symbol | skill | score | entry | stop | target | size | outcome |
|---|---|---|---|---|---|---|---|---|
| 12-21 06:15 | LTC/USD | C-M15-shooting-star | 3/5 | 42.724234 | 43.044415 | 42.243962 | $75.00 | not fired (guard/duplicate) |
| 12-21 06:15 | LTC/USD | C-H1-tweezer-bottom | 4/5 | 42.935766 | 42.525585 | 43.551038 | $100.00 | not fired (guard/duplicate) |
| 12-21 06:15 | LTC/USD | S22-rsi-bull-div | 4/5 | 42.975766 | 42.505585 | 43.681038 | $100.00 | not fired (guard/duplicate) |
| 12-21 06:15 | LINK/USD | S13-ichimoku-short | 3/5 | 7.8329993 | 7.9210014 | 7.6826568 | $75.00 | paper-graded (spot cannot short) |
| 12-21 06:15 | LINK/USD | S18-rsi2-short | 4/5 | 7.844 | 7.9320054 | 7.7339933 | $100.00 | paper-graded (spot cannot short) |
| 12-21 06:15 | ADA/USD | C-M15-shooting-star | 3/5 | 0.13057074 | 0.13152315 | 0.12914213 | $75.00 | not fired (guard/duplicate) |
| 12-21 06:15 | XRP/USD | C-H1-tweezer-bottom | 3/5 | 0.76967243 | 0.76241892 | 0.7805527 | $75.00 | not fired (guard/duplicate) |
| 12-21 06:15 | ETH/USD | C-M15-morning-star | 4/5 | 1511.4261 | 1501.4197 | 1526.4358 | $100.00 | not fired (guard/duplicate) |
| 12-21 06:15 | ETH/USD | C-H1-morning-star | 4/5 | 1512.5861 | 1496.0197 | 1537.4358 | $100.00 | not fired (guard/duplicate) |
| 12-21 06:15 | BTC/USD | S23-spring-long | 3/5 | 45751.005 | 45192.238 | 46601.927 | $75.00 | order placed |
| 12-21 00:31 | AVAX/USD | C-M15-three-inside-down | 4/5 | 5.9447519 | 5.9891202 | 5.8781995 | $100.00 | paper-graded (spot cannot short) |
| 12-21 00:31 | AVAX/USD | C-M15-marubozu | 4/5 | 5.9447519 | 5.9891202 | 5.8781995 | $100.00 | paper-graded (spot cannot short) |

## Accuracy so far

29 graded outcomes (13 win / 14 loss / 2 scratch) · win rate 48% · avg -0.10R · sizing today: score 3 -> $75.00 · score 4 -> $100.00 · score 5 -> $125.00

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
