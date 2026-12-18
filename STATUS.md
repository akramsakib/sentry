# Sentry — live status

_Written by the bot at the end of every cycle. Never edited by hand — if it disagrees with `journal.md`, the journal is right._

**2026-12-18 01:40 UTC** · venue `shadow-ledger(okx-no-key)` → shadow book (paper) · cash $-236,342.27 · equity $68,330.70

_Venue cost: 0.02 % maker / 0.05 % taker per side · **$750.42 paid on this book to date** · every graded R is net of it · live orders refused when the fee costs more than 0.25R of the trade's own risk_

## Orders resting on the book now (1)

| symbol | order | trigger | size | notional | risk | tape | to trigger | age |
|---|---|---|---|---|---|---|---|---|
| LTC/USD | buy_stop | 41.1 | 63.6943 | $2,618 | $100.00 | 41.03 | +0.17% | 0 min |

_Entries expire after 6 h (`pending_ttl_h`): a breakout trigger from 6 hours ago is not the same trade, it is just an old order._

## Positions (5)

| symbol | qty | entry | mark | P&L | stop | target | R held |
|---|---|---|---|---|---|---|---|
| ADA/USD | 96562.4 | 0.12814794 | 0.13027 | $204.91 | 0.12711234 | 0.13125475 | +2.05R |
| BTC/USD | 0.301944 | 44109.151 | 45415.97 | $394.59 | 43790.022 | 44587.844 | +4.09R |
| DOGE/USD | 181657 | 0.04411089 | 0.04641 | $417.65 | 0.04342278 | 0.04514304 | +3.34R |
| ETH/USD | 0.752377 | 1412.2012 | 1454.76 | $32.02 | 1312.5171 | 1561.7273 | +0.43R |
| XRP/USD | 11208.3 | 0.73732926 | 0.7735 | $405.41 | 0.72617686 | 0.75405785 | +3.24R |

## Last 12 signals (1541 ever logged)

| time | symbol | skill | score | entry | stop | target | size | outcome |
|---|---|---|---|---|---|---|---|---|
| 12-18 01:40 | AVAX/USD | C-M15-bear-harami | 3/5 | 5.9618268 | 6.0124329 | 5.8859176 | $75.00 | paper-graded (spot cannot short) |
| 12-18 01:40 | AVAX/USD | C-H1-three-crows | 5/5 | 5.8608268 | 6.0064329 | 5.6424176 | $125.00 | paper-graded (spot cannot short) |
| 12-18 01:40 | BCH/USD | C-M15-bear-harami | 3/5 | 180.87635 | 182.40413 | 178.58468 | $75.00 | paper-graded (spot cannot short) |
| 12-18 01:40 | BCH/USD | C-H1-three-crows | 4/5 | 178.57635 | 184.29413 | 169.99968 | $100.00 | paper-graded (spot cannot short) |
| 12-18 01:40 | BCH/USD | S11-dc20-short | 4/5 | 179.88635 | 181.38191 | 175.39968 | $100.00 | paper-graded (spot cannot short) |
| 12-18 01:40 | LTC/USD | S21-pivot-R1-long | 4/5 | 40.75316 | 39.53 | 43.01 | $100.00 | order placed |
| 12-18 01:40 | DOGE/USD | C-M15-bear-harami | 4/5 | 0.04615879 | 0.04660302 | 0.04549245 | $100.00 | not fired (guard/duplicate) |
| 12-18 01:40 | DOGE/USD | C-H1-three-crows | 5/5 | 0.04529879 | 0.04688302 | 0.04292245 | $125.00 | not fired (guard/duplicate) |
| 12-18 01:40 | XRP/USD | C-M15-bear-harami | 3/5 | 0.76991851 | 0.77715373 | 0.75906568 | $75.00 | not fired (guard/duplicate) |
| 12-18 01:40 | BTC/USD | C-M15-bear-harami | 4/5 | 45080.992 | 45522.421 | 44418.849 | $100.00 | not fired (guard/duplicate) |
| 12-17 22:28 | AVAX/USD | C-M15-shooting-star | 3/5 | 6.0184769 | 6.0508077 | 5.9699808 | $75.00 | paper-graded (spot cannot short) |
| 12-17 22:28 | BCH/USD | C-M15-three-outside-down | 5/5 | 184.46286 | 185.95785 | 182.22038 | $125.00 | paper-graded (spot cannot short) |

## Accuracy so far

24 graded outcomes (8 win / 14 loss / 2 scratch) · win rate 36% · avg -0.80R · sizing today: score 3 -> $75.00 · score 4 -> $100.00 · score 5 -> $125.00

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
