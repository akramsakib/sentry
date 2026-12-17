# Sentry — live status

_Written by the bot at the end of every cycle. Never edited by hand — if it disagrees with `journal.md`, the journal is right._

**2026-12-17 22:28 UTC** · venue `shadow-ledger(okx-no-key)` → shadow book (paper) · cash $-228,978.89 · equity $69,627.60

_Venue cost: 0.02 % maker / 0.05 % taker per side · **$741.00 paid on this book to date** · every graded R is net of it · live orders refused when the fee costs more than 0.25R of the trade's own risk_

## Orders resting on the book now (1)

| symbol | order | trigger | size | notional | risk | tape | to trigger | age |
|---|---|---|---|---|---|---|---|---|
| SOL/USD | buy_limit | 57.25 | 130.491 | $7,471 | $100.00 | 57.67 | -0.73% | 0 min |

_Entries expire after 6 h (`pending_ttl_h`): a breakout trigger from 6 hours ago is not the same trade, it is just an old order._

## Positions (5)

| symbol | qty | entry | mark | P&L | stop | target | R held |
|---|---|---|---|---|---|---|---|
| ADA/USD | 96562.4 | 0.12814794 | 0.12886 | $68.76 | 0.12711234 | 0.13125475 | +0.69R |
| BTC/USD | 0.301944 | 44109.151 | 45601.31 | $450.55 | 43790.022 | 44587.844 | +4.68R |
| DOGE/USD | 181657 | 0.04411089 | 0.04659 | $450.35 | 0.04342278 | 0.04514304 | +3.60R |
| ETH/USD | 0.752377 | 1412.2012 | 1474.06 | $46.54 | 1312.5171 | 1561.7273 | +0.62R |
| XRP/USD | 11208.3 | 0.73732926 | 0.7722 | $390.84 | 0.72617686 | 0.75405785 | +3.13R |

## Last 12 signals (1531 ever logged)

| time | symbol | skill | score | entry | stop | target | size | outcome |
|---|---|---|---|---|---|---|---|---|
| 12-17 22:28 | AVAX/USD | C-M15-shooting-star | 3/5 | 6.0184769 | 6.0508077 | 5.9699808 | $75.00 | paper-graded (spot cannot short) |
| 12-17 22:28 | BCH/USD | C-M15-three-outside-down | 5/5 | 184.46286 | 185.95785 | 182.22038 | $125.00 | paper-graded (spot cannot short) |
| 12-17 22:28 | LTC/USD | C-H1-tweezer-top | 3/5 | 41.507006 | 42.117486 | 40.591286 | $75.00 | paper-graded (spot cannot short) |
| 12-17 22:28 | ADA/USD | S18-rsi2-long | 3/5 | 0.129 | 0.1272267 | 0.13121662 | $75.00 | not fired (guard/duplicate) |
| 12-17 22:28 | SOL/USD | S18-rsi2-long | 4/5 | 57.25 | 56.483664 | 58.20792 | $100.00 | order placed |
| 12-17 22:28 | XRP/USD | S18-rsi2-long | 3/5 | 0.773 | 0.76241514 | 0.78623108 | $75.00 | not fired (guard/duplicate) |
| 12-17 22:28 | ETH/USD | S18-rsi2-long | 3/5 | 1474.34 | 1452.7039 | 1501.3851 | $75.00 | not fired (guard/duplicate) |
| 12-17 22:28 | BTC/USD | S18-rsi2-long | 4/5 | 45631.3 | 44993.812 | 46428.16 | $100.00 | not fired (guard/duplicate) |
| 12-17 18:38 | ADA/USD | C-H1-tweezer-bottom | 3/5 | 0.1301721 | 0.12786974 | 0.13362564 | $75.00 | not fired (guard/duplicate) |
| 12-17 18:38 | DOGE/USD | C-M15-three-outside-down | 3/5 | 0.04740193 | 0.04788516 | 0.04667709 | $75.00 | not fired (guard/duplicate) |
| 12-17 18:38 | DOGE/USD | S18-ma-revert-short | 3/5 | 0.04742 | 0.04800066 | 0.04574555 | $75.00 | not fired (guard/duplicate) |
| 12-17 18:38 | XRP/USD | S22-rsi-bear-div | 4/5 | 0.77577099 | 0.78257253 | 0.76556868 | $100.00 | not fired (guard/duplicate) |

## Accuracy so far

23 graded outcomes (8 win / 14 loss / 1 scratch) · win rate 36% · avg -0.84R · sizing today: score 3 -> $75.00 · score 4 -> $100.00 · score 5 -> $125.00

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
