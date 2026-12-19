# Sentry — live status

_Written by the bot at the end of every cycle. Never edited by hand — if it disagrees with `journal.md`, the journal is right._

**2026-12-19 17:27 UTC** · venue `shadow-ledger(okx-no-key)` → shadow book (paper) · cash $-136,963.03 · equity $76,852.36

_Venue cost: 0.02 % maker / 0.05 % taker per side · **$808.27 paid on this book to date** · every graded R is net of it · live orders refused when the fee costs more than 0.25R of the trade's own risk_

## Orders resting on the book now (0)

_None. Every symbol is scanned each cycle; a resting entry above is a trigger waiting to be hit, not a position._

## Positions (6)

| symbol | qty | entry | mark | P&L | stop | target | R held |
|---|---|---|---|---|---|---|---|
| ADA/USD | 96562.4 | 0.12814794 | 0.13403 | $567.99 | 0.12711234 | 0.13125475 | +5.68R |
| BTC/USD | 0.178493 | 45732.71 | 47159.99 | $254.76 | 45110.004 | 46622.67 | +2.12R |
| DOGE/USD | 181657 | 0.04411089 | 0.0502 | $1,106.13 | 0.04342278 | 0.04514304 | +8.85R |
| ETH/USD | 0.752377 | 1412.2012 | 1561.14 | $112.06 | 1312.5171 | 1561.7273 | +1.49R |
| LTC/USD | 63.6943 | 41.1 | 43.258 | $137.45 | 39.53 | 43.01 | +1.37R |
| XRP/USD | 3921.2 | 0.78676746 | 0.796 | $36.20 | 0.76126507 | 0.80545612 | +0.36R |

## Last 12 signals (1653 ever logged)

| time | symbol | skill | score | entry | stop | target | size | outcome |
|---|---|---|---|---|---|---|---|---|
| 12-19 17:27 | LTC/USD | C-H1-tweezer-bottom | 4/5 | 43.256304 | 42.734241 | 44.039397 | $100.00 | not fired (guard/duplicate) |
| 12-19 17:27 | LTC/USD | S18-rsi2-long | 4/5 | 43.07 | 42.514357 | 43.764553 | $100.00 | not fired (guard/duplicate) |
| 12-19 17:27 | DOGE/USD | S18-rsi2-long | 4/5 | 0.0499 | 0.0492764 | 0.0506795 | $100.00 | not fired (guard/duplicate) |
| 12-19 17:27 | SOL/USD | S23-upthrust-short | 4/5 | 60.190076 | 60.819811 | 59.242423 | $100.00 | paper-graded (spot cannot short) |
| 12-19 17:27 | XRP/USD | S18-rsi2-long | 4/5 | 0.7927 | 0.78453305 | 0.80290869 | $100.00 | not fired (guard/duplicate) |
| 12-19 17:27 | ETH/USD | C-M15-tweezer-top | 3/5 | 1558.8929 | 1567.9829 | 1545.2578 | $75.00 | not fired (guard/duplicate) |
| 12-19 17:27 | ETH/USD | C-H1-tweezer-bottom | 4/5 | 1568.2571 | 1553.8871 | 1589.8122 | $100.00 | not fired (guard/duplicate) |
| 12-19 17:27 | ETH/USD | S21-pivot-R1-long | 4/5 | 1541.4205 | 1421.1167 | 1777.0567 | $100.00 | not fired (guard/duplicate) |
| 12-19 17:27 | ETH/USD | S18-rsi2-long | 4/5 | 1552.52 | 1532.6342 | 1577.3772 | $100.00 | not fired (guard/duplicate) |
| 12-19 17:27 | BTC/USD | C-M15-tweezer-top | 3/5 | 47062.459 | 47320.352 | 46675.619 | $75.00 | not fired (guard/duplicate) |
| 12-19 17:27 | BTC/USD | C-M15-bear-engulfing | 3/5 | 47062.459 | 47320.352 | 46675.619 | $75.00 | not fired (guard/duplicate) |
| 12-19 17:27 | BTC/USD | C-H1-evening-star | 4/5 | 47181.659 | 47544.252 | 46637.769 | $100.00 | not fired (guard/duplicate) |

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
