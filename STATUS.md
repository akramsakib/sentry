# Sentry — live status

_Written by the bot at the end of every cycle. Never edited by hand — if it disagrees with `journal.md`, the journal is right._

**2026-12-20 21:20 UTC** · venue `shadow-ledger(okx-no-key)` → shadow book (paper) · cash $-98,952.60 · equity $75,351.54

_Venue cost: 0.02 % maker / 0.05 % taker per side · **$828.70 paid on this book to date** · every graded R is net of it · live orders refused when the fee costs more than 0.25R of the trade's own risk_

## Orders resting on the book now (1)

| symbol | order | trigger | size | notional | risk | tape | to trigger | age |
|---|---|---|---|---|---|---|---|---|
| LINK/USD | buy_stop | 7.9419118 | 2371.96 | $18,838 | $77.65 | 7.915 | +0.34% | 0 min |

_Entries expire after 6 h (`pending_ttl_h`): a breakout trigger from 6 hours ago is not the same trade, it is just an old order._

## Positions (5)

| symbol | qty | entry | mark | P&L | stop | target | R held |
|---|---|---|---|---|---|---|---|
| ADA/USD | 10526.3 | 0.1347 | 0.13312 | $-16.63 | 0.1252 | 0.151 | -0.17R |
| DOGE/USD | 181657 | 0.04411089 | 0.04908 | $902.67 | 0.04342278 | 0.04514304 | +7.22R |
| ETH/USD | 0.752377 | 1412.2012 | 1546.56 | $101.09 | 1312.5171 | 1561.7273 | +1.35R |
| LTC/USD | 63.6943 | 41.1 | 43.667 | $163.50 | 39.53 | 43.01 | +1.64R |
| XRP/USD | 3921.2 | 0.78676746 | 0.783 | $-14.77 | 0.76126507 | 0.80545612 | -0.15R |

## Last 12 signals (1742 ever logged)

| time | symbol | skill | score | entry | stop | target | size | outcome |
|---|---|---|---|---|---|---|---|---|
| 12-20 21:20 | AVAX/USD | S22-rsi-bear-div | 3/5 | 5.9963388 | 6.0666529 | 5.8908678 | $75.00 | paper-graded (spot cannot short) |
| 12-20 21:20 | LINK/USD | C-H1-tweezer-top | 3/5 | 7.9253921 | 7.9815197 | 7.8412008 | $75.00 | paper-graded (spot cannot short) |
| 12-20 21:20 | LINK/USD | S13-ichimoku-long | 4/5 | 7.9419118 | 7.9091764 | 8.0773732 | $77.65 | order placed |
| 12-20 21:20 | ADA/USD | S13-ichimoku-long | 4/5 | 0.1332913 | 0.1324174 | 0.13590573 | $100.00 | not fired (guard/duplicate) |
| 12-20 21:20 | XRP/USD | C-H1-tweezer-top | 4/5 | 0.78664481 | 0.79183797 | 0.77885508 | $100.00 | not fired (guard/duplicate) |
| 12-20 21:20 | BTC/USD | C-M15-marubozu | 5/5 | 46518.488 | 46847.679 | 46024.702 | $125.00 | paper-graded (spot cannot short) |
| 12-20 17:59 | LTC/USD | S4-band-fade-short | 3/5 | 44.20359 | 44.553296 | 43.133 | $75.00 | not fired (guard/duplicate) |
| 12-20 17:59 | ADA/USD | C-H1-homing-pigeon | 3/5 | 0.13312774 | 0.13168065 | 0.13529839 | $75.00 | not fired (guard/duplicate) |
| 12-20 17:59 | ADA/USD | C-H1-shooting-star | 3/5 | 0.13187226 | 0.13331935 | 0.12970161 | $75.00 | not fired (guard/duplicate) |
| 12-20 13:50 | BCH/USD | S18-ma-revert-short | 3/5 | 188.36 | 189.81983 | 183.11416 | $75.00 | paper-graded (spot cannot short) |
| 12-20 13:50 | BCH/USD | S4-band-fade-short | 4/5 | 184.32578 | 189.2359 | 182.8605 | $100.00 | paper-graded (spot cannot short) |
| 12-20 13:50 | LTC/USD | C-M15-three-soldiers | 4/5 | 43.528054 | 43.104866 | 44.162835 | $100.00 | not fired (guard/duplicate) |

## Accuracy so far

28 graded outcomes (12 win / 14 loss / 2 scratch) · win rate 46% · avg -0.36R · sizing today: score 3 -> $75.00 · score 4 -> $100.00 · score 5 -> $125.00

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
