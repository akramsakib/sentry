# Sentry — live status

_Written by the bot at the end of every cycle. Never edited by hand — if it disagrees with `journal.md`, the journal is right._

**2026-12-18 07:12 UTC** · venue `shadow-ledger(okx-no-key)` → shadow book (paper) · cash $-201,946.10 · equity $64,717.50

_Venue cost: 0.02 % maker / 0.05 % taker per side · **$768.70 paid on this book to date** · every graded R is net of it · live orders refused when the fee costs more than 0.25R of the trade's own risk_

## Orders resting on the book now (0)

_None. Every symbol is scanned each cycle; a resting entry above is a trigger waiting to be hit, not a position._

## Positions (6)

| symbol | qty | entry | mark | P&L | stop | target | R held |
|---|---|---|---|---|---|---|---|
| ADA/USD | 96562.4 | 0.12814794 | 0.12744 | $-68.36 | 0.12711234 | 0.13125475 | -0.68R |
| BTC/USD | 0.301944 | 44109.151 | 44780.31 | $202.65 | 43790.022 | 44587.844 | +2.10R |
| DOGE/USD | 181657 | 0.04411089 | 0.04602 | $346.80 | 0.04342278 | 0.04514304 | +2.77R |
| ETH/USD | 0.752377 | 1412.2012 | 1429.93 | $13.34 | 1312.5171 | 1561.7273 | +0.18R |
| LTC/USD | 63.6943 | 41.1 | 40.684 | $-26.50 | 39.53 | 43.01 | -0.26R |
| XRP/USD | 11208.3 | 0.73732926 | 0.7628 | $285.48 | 0.72617686 | 0.75405785 | +2.28R |

## Last 12 signals (1563 ever logged)

| time | symbol | skill | score | entry | stop | target | size | outcome |
|---|---|---|---|---|---|---|---|---|
| 12-18 07:12 | AVAX/USD | C-M15-evening-star | 5/5 | 5.8893501 | 5.9311248 | 5.826688 | $125.00 | paper-graded (spot cannot short) |
| 12-18 07:12 | AVAX/USD | C-M15-marubozu | 5/5 | 5.8893501 | 5.9311248 | 5.826688 | $125.00 | paper-graded (spot cannot short) |
| 12-18 07:12 | AVAX/USD | S18-rsi2-short | 4/5 | 5.917 | 5.984799 | 5.8322513 | $100.00 | paper-graded (spot cannot short) |
| 12-18 07:12 | BCH/USD | C-M15-three-outside-down | 5/5 | 177.26198 | 178.66006 | 175.16485 | $125.00 | paper-graded (spot cannot short) |
| 12-18 07:12 | BCH/USD | C-M15-bear-engulfing | 5/5 | 177.26198 | 178.66006 | 175.16485 | $125.00 | paper-graded (spot cannot short) |
| 12-18 07:12 | BCH/USD | C-M15-marubozu | 5/5 | 177.26198 | 178.66006 | 175.16485 | $125.00 | paper-graded (spot cannot short) |
| 12-18 07:12 | BCH/USD | S13-ichimoku-short | 4/5 | 177.55796 | 182.36407 | 173.29348 | $100.00 | paper-graded (spot cannot short) |
| 12-18 07:12 | BCH/USD | S10-ma-cross-short | 4/5 | 177.45395 | 180.36629 | 172.87743 | $100.00 | paper-graded (spot cannot short) |
| 12-18 07:12 | LTC/USD | C-H1-tweezer-bottom | 4/5 | 40.707455 | 40.156361 | 41.534097 | $100.00 | not fired (guard/duplicate) |
| 12-18 07:12 | ADA/USD | S18-rsi2-short | 4/5 | 0.1276 | 0.12949676 | 0.12522905 | $100.00 | not fired (guard/duplicate) |
| 12-18 07:12 | DOGE/USD | C-M15-bear-engulfing | 4/5 | 0.04559579 | 0.04596553 | 0.04504118 | $100.00 | not fired (guard/duplicate) |
| 12-18 07:12 | DOGE/USD | S18-rsi2-short | 4/5 | 0.04602 | 0.04667054 | 0.04520683 | $100.00 | not fired (guard/duplicate) |

## Accuracy so far

24 graded outcomes (8 win / 14 loss / 2 scratch) · win rate 36% · avg -0.80R · sizing today: score 3 -> $75.00 · score 4 -> $100.00 · score 5 -> $125.00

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
