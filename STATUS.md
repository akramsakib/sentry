# Sentry — live status

_Written by the bot at the end of every cycle. Never edited by hand — if it disagrees with `journal.md`, the journal is right._

**2026-12-18 18:41 UTC** · venue `shadow-ledger(okx-no-key)` → shadow book (paper) · cash $-125,709.37 · equity $69,266.37

_Venue cost: 0.02 % maker / 0.05 % taker per side · **$802.64 paid on this book to date** · every graded R is net of it · live orders refused when the fee costs more than 0.25R of the trade's own risk_

## Orders resting on the book now (2)

| symbol | order | trigger | size | notional | risk | tape | to trigger | age |
|---|---|---|---|---|---|---|---|---|
| BCH/USD | buy_limit | 172.03934 | 72.8386 | $12,531 | $75.00 | 179.01 | -3.89% | 283 min |
| BCH/USD | buy_limit | 172.2 | 37.8044 | $6,510 | $75.00 | 179.01 | -3.80% | 283 min |

_Entries expire after 6 h (`pending_ttl_h`): a breakout trigger from 6 hours ago is not the same trade, it is just an old order._

## Positions (4)

| symbol | qty | entry | mark | P&L | stop | target | R held |
|---|---|---|---|---|---|---|---|
| ADA/USD | 96562.4 | 0.12814794 | 0.13003 | $181.74 | 0.12711234 | 0.13125475 | +1.82R |
| DOGE/USD | 181657 | 0.04411089 | 0.04747 | $610.21 | 0.04342278 | 0.04514304 | +4.88R |
| ETH/USD | 0.752377 | 1412.2012 | 1500.21 | $66.22 | 1312.5171 | 1561.7273 | +0.88R |
| LTC/USD | 63.6943 | 41.1 | 41.353 | $16.11 | 39.53 | 43.01 | +0.16R |

## Last 12 signals (1584 ever logged)

| time | symbol | skill | score | entry | stop | target | size | outcome |
|---|---|---|---|---|---|---|---|---|
| 12-18 18:41 | ADA/USD | S23-upthrust-short | 4/5 | 0.1282314 | 0.1311215 | 0.12377585 | $133.00 | not fired (guard/duplicate) |
| 12-18 18:41 | DOGE/USD | S4-band-fade-short | 3/5 | 0.04702214 | 0.04788203 | 0.0460665 | $100.00 | not fired (guard/duplicate) |
| 12-18 18:41 | XRP/USD | S23-upthrust-short | 4/5 | 0.75991734 | 0.77440665 | 0.7376171 | $133.00 | paper-graded (spot cannot short) |
| 12-18 18:41 | ETH/USD | C-M15-tweezer-bottom | 3/5 | 1503.8678 | 1490.1005 | 1524.5189 | $100.00 | not fired (guard/duplicate) |
| 12-18 18:41 | ETH/USD | S13-ichimoku-long | 3/5 | 1505.1717 | 1456.7265 | 1550.022 | $100.00 | not fired (guard/duplicate) |
| 12-18 18:41 | ETH/USD | S4-band-fade-short | 3/5 | 1495.9908 | 1515.0169 | 1446.553 | $100.00 | not fired (guard/duplicate) |
| 12-18 18:41 | BTC/USD | S23-upthrust-short | 4/5 | 44961.436 | 46148.16 | 43121.941 | $133.00 | paper-graded (spot cannot short) |
| 12-18 13:58 | BCH/USD | S18-ma-revert-long | 3/5 | 172.2 | 170.2161 | 178.35607 | $75.00 | order placed |
| 12-18 13:58 | BCH/USD | S4-band-fade-long | 3/5 | 172.03934 | 171.00966 | 179.7585 | $75.00 | order placed |
| 12-18 13:58 | LTC/USD | C-M15-bull-engulfing | 5/5 | 40.349776 | 39.92556 | 40.9861 | $125.00 | not fired (guard/duplicate) |
| 12-18 13:58 | LINK/USD | C-H1-bear-harami | 4/5 | 7.5381936 | 7.6295161 | 7.4012099 | $100.00 | paper-graded (spot cannot short) |
| 12-18 13:58 | LINK/USD | C-H1-tweezer-top | 4/5 | 7.5381936 | 7.6295161 | 7.4012099 | $100.00 | paper-graded (spot cannot short) |

## Accuracy so far

26 graded outcomes (10 win / 14 loss / 2 scratch) · win rate 42% · avg -0.58R · sizing today: score 3 -> $100.00 · score 4 -> $133.00 · score 5 -> $167.00

_Risk per trade is this bot's own decision: it scales with the accuracy it has demonstrated on its own fills, bounded by `min_risk`/`max_risk`, then by `live_max_risk` on a live venue._

## This cycle: 0 new order(s), 10 symbols scanned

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
