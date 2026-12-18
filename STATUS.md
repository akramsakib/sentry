# Sentry — live status

_Written by the bot at the end of every cycle. Never edited by hand — if it disagrees with `journal.md`, the journal is right._

**2026-12-18 22:28 UTC** · venue `shadow-ledger(okx-no-key)` → shadow book (paper) · cash $-125,709.37 · equity $70,621.92

_Venue cost: 0.02 % maker / 0.05 % taker per side · **$806.73 paid on this book to date** · every graded R is net of it · live orders refused when the fee costs more than 0.25R of the trade's own risk_

## Orders resting on the book now (1)

| symbol | order | trigger | size | notional | risk | tape | to trigger | age |
|---|---|---|---|---|---|---|---|---|
| BTC/USD | buy_limit | 45782.3 | 0.178493 | $8,172 | $120.00 | 45930.1 | -0.32% | 0 min |

_Entries expire after 6 h (`pending_ttl_h`): a breakout trigger from 6 hours ago is not the same trade, it is just an old order._

## Positions (4)

| symbol | qty | entry | mark | P&L | stop | target | R held |
|---|---|---|---|---|---|---|---|
| ADA/USD | 96562.4 | 0.12814794 | 0.13052 | $229.05 | 0.12711234 | 0.13125475 | +2.29R |
| DOGE/USD | 181657 | 0.04411089 | 0.048 | $706.48 | 0.04342278 | 0.04514304 | +5.65R |
| ETH/USD | 0.752377 | 1412.2012 | 1515.15 | $77.46 | 1312.5171 | 1561.7273 | +1.03R |
| LTC/USD | 63.6943 | 41.1 | 42.277 | $74.97 | 39.53 | 43.01 | +0.75R |

## Last 12 signals (1593 ever logged)

| time | symbol | skill | score | entry | stop | target | size | outcome |
|---|---|---|---|---|---|---|---|---|
| 12-18 22:28 | LTC/USD | C-M15-three-outside-up | 5/5 | 42.324705 | 41.603236 | 43.406909 | $175.00 | not fired (guard/duplicate) |
| 12-18 22:28 | LTC/USD | C-H1-three-soldiers | 4/5 | 42.004705 | 41.463236 | 42.816909 | $133.00 | not fired (guard/duplicate) |
| 12-18 22:28 | LTC/USD | S11-dc20-long | 4/5 | 41.714705 | 41.331767 | 42.86352 | $133.00 | not fired (guard/duplicate) |
| 12-18 22:28 | LTC/USD | S4-band-fade-short | 3/5 | 41.915678 | 42.758233 | 40.8545 | $100.00 | not fired (guard/duplicate) |
| 12-18 22:28 | LINK/USD | C-H1-evening-star | 3/5 | 7.6606451 | 7.7938872 | 7.4607821 | $100.00 | paper-graded (spot cannot short) |
| 12-18 22:28 | LINK/USD | C-H1-bear-engulfing | 3/5 | 7.6606451 | 7.7938872 | 7.4607821 | $100.00 | paper-graded (spot cannot short) |
| 12-18 22:28 | ADA/USD | C-H1-tweezer-bottom | 3/5 | 0.13036307 | 0.12919232 | 0.13211921 | $100.00 | not fired (guard/duplicate) |
| 12-18 22:28 | ETH/USD | S18-rsi2-long | 4/5 | 1518.4 | 1491.9516 | 1551.4604 | $120.00 | not fired (guard/duplicate) |
| 12-18 22:28 | BTC/USD | S18-rsi2-long | 4/5 | 45782.3 | 45110.004 | 46622.67 | $120.00 | order placed |
| 12-18 18:41 | ADA/USD | S23-upthrust-short | 4/5 | 0.1282314 | 0.1311215 | 0.12377585 | $133.00 | not fired (guard/duplicate) |
| 12-18 18:41 | DOGE/USD | S4-band-fade-short | 3/5 | 0.04702214 | 0.04788203 | 0.0460665 | $100.00 | not fired (guard/duplicate) |
| 12-18 18:41 | XRP/USD | S23-upthrust-short | 4/5 | 0.75991734 | 0.77440665 | 0.7376171 | $133.00 | paper-graded (spot cannot short) |

## Accuracy so far

26 graded outcomes (10 win / 14 loss / 2 scratch) · win rate 42% · avg -0.58R · sizing today: score 3 -> $100.00 · score 4 -> $133.00 · score 5 -> $167.00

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
