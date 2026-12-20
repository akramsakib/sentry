# Sentry — live status

_Written by the bot at the end of every cycle. Never edited by hand — if it disagrees with `journal.md`, the journal is right._

**2026-12-20 01:58 UTC** · venue `shadow-ledger(okx-no-key)` → shadow book (paper) · cash $-136,963.03 · equity $75,628.24

_Venue cost: 0.02 % maker / 0.05 % taker per side · **$808.27 paid on this book to date** · every graded R is net of it · live orders refused when the fee costs more than 0.25R of the trade's own risk_

## Orders resting on the book now (0)

_None. Every symbol is scanned each cycle; a resting entry above is a trigger waiting to be hit, not a position._

## Positions (6)

| symbol | qty | entry | mark | P&L | stop | target | R held |
|---|---|---|---|---|---|---|---|
| ADA/USD | 96562.4 | 0.12814794 | 0.13221 | $392.24 | 0.12711234 | 0.13125475 | +3.92R |
| BTC/USD | 0.178493 | 45732.71 | 46977.93 | $222.26 | 45110.004 | 46622.67 | +1.85R |
| DOGE/USD | 181657 | 0.04411089 | 0.04985 | $1,042.55 | 0.04342278 | 0.04514304 | +8.34R |
| ETH/USD | 0.752377 | 1412.2012 | 1562.5 | $113.08 | 1312.5171 | 1561.7273 | +1.51R |
| LTC/USD | 63.6943 | 41.1 | 43.172 | $131.97 | 39.53 | 43.01 | +1.32R |
| XRP/USD | 3921.2 | 0.78676746 | 0.7881 | $5.23 | 0.76126507 | 0.80545612 | +0.05R |

## Last 12 signals (1692 ever logged)

| time | symbol | skill | score | entry | stop | target | size | outcome |
|---|---|---|---|---|---|---|---|---|
| 12-20 01:58 | AVAX/USD | C-M15-three-crows | 4/5 | 6.0698188 | 6.097453 | 6.0283676 | $100.00 | paper-graded (spot cannot short) |
| 12-20 01:58 | AVAX/USD | C-M15-marubozu | 4/5 | 6.0698188 | 6.097453 | 6.0283676 | $100.00 | paper-graded (spot cannot short) |
| 12-20 01:58 | BCH/USD | C-M15-marubozu | 5/5 | 182.72544 | 184.4064 | 180.20399 | $125.00 | paper-graded (spot cannot short) |
| 12-20 01:58 | BCH/USD | S22-rsi-bear-div | 4/5 | 182.72544 | 184.8864 | 179.48399 | $100.00 | paper-graded (spot cannot short) |
| 12-20 01:58 | LTC/USD | C-M15-evening-star | 4/5 | 43.209364 | 43.586589 | 42.643527 | $100.00 | not fired (guard/duplicate) |
| 12-20 01:58 | LTC/USD | C-H1-bear-harami | 4/5 | 43.619364 | 44.256589 | 42.663527 | $100.00 | not fired (guard/duplicate) |
| 12-20 01:58 | LTC/USD | C-H1-tweezer-top | 4/5 | 43.619364 | 44.256589 | 42.663527 | $100.00 | not fired (guard/duplicate) |
| 12-20 01:58 | LTC/USD | S13-ichimoku-long | 4/5 | 43.255953 | 42.883093 | 44.293984 | $100.00 | not fired (guard/duplicate) |
| 12-20 01:58 | LINK/USD | C-M15-three-outside-down | 4/5 | 7.8614235 | 7.9104413 | 7.7878966 | $100.00 | paper-graded (spot cannot short) |
| 12-20 01:58 | LINK/USD | C-M15-marubozu | 4/5 | 7.8614235 | 7.9104413 | 7.7878966 | $100.00 | paper-graded (spot cannot short) |
| 12-20 01:58 | ADA/USD | C-H1-tweezer-top | 3/5 | 0.1332792 | 0.13460199 | 0.13129502 | $75.00 | not fired (guard/duplicate) |
| 12-20 01:58 | DOGE/USD | C-M15-three-outside-down | 5/5 | 0.049742 | 0.05010999 | 0.04919002 | $125.00 | not fired (guard/duplicate) |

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
