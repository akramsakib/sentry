# Sentry — live status

_Written by the bot at the end of every cycle. Never edited by hand — if it disagrees with `journal.md`, the journal is right._

**2026-12-19 06:55 UTC** · venue `shadow-ledger(okx-no-key)` → shadow book (paper) · cash $-136,963.03 · equity $77,250.45

_Venue cost: 0.02 % maker / 0.05 % taker per side · **$808.27 paid on this book to date** · every graded R is net of it · live orders refused when the fee costs more than 0.25R of the trade's own risk_

## Orders resting on the book now (0)

_None. Every symbol is scanned each cycle; a resting entry above is a trigger waiting to be hit, not a position._

## Positions (6)

| symbol | qty | entry | mark | P&L | stop | target | R held |
|---|---|---|---|---|---|---|---|
| ADA/USD | 96562.4 | 0.12814794 | 0.13529 | $689.65 | 0.12711234 | 0.13125475 | +6.90R |
| BTC/USD | 0.178493 | 45732.71 | 47029.1 | $231.40 | 45110.004 | 46622.67 | +1.93R |
| DOGE/USD | 181657 | 0.04411089 | 0.04994 | $1,058.90 | 0.04342278 | 0.04514304 | +8.47R |
| ETH/USD | 0.752377 | 1412.2012 | 1565.22 | $115.13 | 1312.5171 | 1561.7273 | +1.54R |
| LTC/USD | 63.6943 | 41.1 | 43.41 | $147.13 | 39.53 | 43.01 | +1.47R |
| XRP/USD | 3921.2 | 0.78676746 | 0.7927 | $23.26 | 0.76126507 | 0.80545612 | +0.23R |

## Last 12 signals (1631 ever logged)

| time | symbol | skill | score | entry | stop | target | size | outcome |
|---|---|---|---|---|---|---|---|---|
| 12-19 06:55 | BCH/USD | C-H1-tweezer-top | 4/5 | 185.22457 | 187.10357 | 182.40607 | $100.00 | paper-graded (spot cannot short) |
| 12-19 06:55 | BCH/USD | S18-ma-revert-short | 3/5 | 187 | 189.25429 | 181.19426 | $75.00 | paper-graded (spot cannot short) |
| 12-19 06:55 | LTC/USD | C-M15-morning-star | 4/5 | 42.981714 | 42.660715 | 43.463212 | $100.00 | not fired (guard/duplicate) |
| 12-19 06:55 | LTC/USD | S11-dc55-long | 4/5 | 42.851714 | 42.489716 | 43.937707 | $100.00 | not fired (guard/duplicate) |
| 12-19 06:55 | LTC/USD | S11-dc20-long | 4/5 | 42.851714 | 42.489716 | 43.937707 | $100.00 | not fired (guard/duplicate) |
| 12-19 06:55 | LTC/USD | S18-ma-revert-short | 3/5 | 43.42 | 43.937139 | 41.891331 | $75.00 | not fired (guard/duplicate) |
| 12-19 06:55 | LTC/USD | S4-band-fade-short | 3/5 | 43.337055 | 43.730284 | 41.61 | $75.00 | not fired (guard/duplicate) |
| 12-19 06:55 | LINK/USD | C-M15-evening-star | 4/5 | 7.9517383 | 8.0346543 | 7.8273643 | $100.00 | paper-graded (spot cannot short) |
| 12-19 06:55 | ADA/USD | S23-upthrust-short | 4/5 | 0.13423438 | 0.13571406 | 0.1320325 | $100.00 | not fired (guard/duplicate) |
| 12-19 06:55 | DOGE/USD | C-M15-marubozu | 4/5 | 0.04992243 | 0.04948393 | 0.05058019 | $100.00 | not fired (guard/duplicate) |
| 12-19 06:55 | XRP/USD | C-M15-evening-star | 4/5 | 0.78941788 | 0.7951053 | 0.78088675 | $100.00 | not fired (guard/duplicate) |
| 12-19 06:55 | XRP/USD | S23-upthrust-short | 4/5 | 0.78921788 | 0.7980053 | 0.77604012 | $100.00 | not fired (guard/duplicate) |

## Accuracy so far

26 graded outcomes (10 win / 14 loss / 2 scratch) · win rate 42% · avg -0.58R · sizing today: score 3 -> $75.00 · score 4 -> $100.00 · score 5 -> $125.00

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
