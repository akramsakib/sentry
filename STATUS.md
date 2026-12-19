# Sentry — live status

_Written by the bot at the end of every cycle. Never edited by hand — if it disagrees with `journal.md`, the journal is right._

**2026-12-19 01:31 UTC** · venue `shadow-ledger(okx-no-key)` → shadow book (paper) · cash $-133,876.41 · equity $75,356.33

_Venue cost: 0.02 % maker / 0.05 % taker per side · **$806.73 paid on this book to date** · every graded R is net of it · live orders refused when the fee costs more than 0.25R of the trade's own risk_

## Orders resting on the book now (1)

| symbol | order | trigger | size | notional | risk | tape | to trigger | age |
|---|---|---|---|---|---|---|---|---|
| XRP/USD | buy_stop | 0.78676746 | 3921.2 | $3,085 | $100.00 | 0.7854 | +0.17% | 0 min |

_Entries expire after 6 h (`pending_ttl_h`): a breakout trigger from 6 hours ago is not the same trade, it is just an old order._

## Positions (5)

| symbol | qty | entry | mark | P&L | stop | target | R held |
|---|---|---|---|---|---|---|---|
| ADA/USD | 96562.4 | 0.12814794 | 0.13389 | $554.47 | 0.12711234 | 0.13125475 | +5.54R |
| BTC/USD | 0.178493 | 45732.71 | 46687.65 | $170.45 | 45110.004 | 46622.67 | +1.42R |
| DOGE/USD | 181657 | 0.04411089 | 0.04936 | $953.54 | 0.04342278 | 0.04514304 | +7.63R |
| ETH/USD | 0.752377 | 1412.2012 | 1553.09 | $106.00 | 1312.5171 | 1561.7273 | +1.41R |
| LTC/USD | 63.6943 | 41.1 | 42.441 | $85.41 | 39.53 | 43.01 | +0.85R |

## Last 12 signals (1618 ever logged)

| time | symbol | skill | score | entry | stop | target | size | outcome |
|---|---|---|---|---|---|---|---|---|
| 12-19 01:31 | AVAX/USD | S18-ma-revert-short | 3/5 | 6.152 | 6.2144391 | 5.9908839 | $100.00 | paper-graded (spot cannot short) |
| 12-19 01:31 | AVAX/USD | S4-band-fade-short | 3/5 | 6.1186903 | 6.1894634 | 5.9606 | $100.00 | paper-graded (spot cannot short) |
| 12-19 01:31 | BCH/USD | S4-band-fade-short | 3/5 | 181.59393 | 184.22633 | 177.052 | $100.00 | paper-graded (spot cannot short) |
| 12-19 01:31 | LTC/USD | S13-ichimoku-long | 4/5 | 42.516655 | 41.08169 | 43.70094 | $133.00 | not fired (guard/duplicate) |
| 12-19 01:31 | LINK/USD | S18-ma-revert-short | 3/5 | 7.999 | 8.1078573 | 7.7051059 | $100.00 | paper-graded (spot cannot short) |
| 12-19 01:31 | LINK/USD | S4-band-fade-short | 3/5 | 7.9139124 | 8.0643144 | 7.6788 | $100.00 | paper-graded (spot cannot short) |
| 12-19 01:31 | ADA/USD | C-H1-tweezer-bottom | 3/5 | 0.13137313 | 0.12946717 | 0.13423207 | $100.00 | not fired (guard/duplicate) |
| 12-19 01:31 | ADA/USD | S13-ichimoku-long | 3/5 | 0.1339597 | 0.12813061 | 0.13750888 | $100.00 | not fired (guard/duplicate) |
| 12-19 01:31 | ADA/USD | S18-ma-revert-short | 3/5 | 0.1337 | 0.13543131 | 0.12929721 | $100.00 | not fired (guard/duplicate) |
| 12-19 01:31 | ADA/USD | S4-band-fade-short | 3/5 | 0.13260531 | 0.13473879 | 0.128475 | $100.00 | not fired (guard/duplicate) |
| 12-19 01:31 | DOGE/USD | C-M15-tweezer-bottom | 3/5 | 0.04907141 | 0.04849648 | 0.0499338 | $100.00 | not fired (guard/duplicate) |
| 12-19 01:31 | DOGE/USD | C-H1-tweezer-bottom | 3/5 | 0.04813141 | 0.04756648 | 0.0489788 | $100.00 | not fired (guard/duplicate) |

## Accuracy so far

26 graded outcomes (10 win / 14 loss / 2 scratch) · win rate 42% · avg -0.58R · sizing today: score 3 -> $75.00 · score 4 -> $100.00 · score 5 -> $125.00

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
