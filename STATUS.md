# Sentry — live status

_Written by the bot at the end of every cycle. Never edited by hand — if it disagrees with `journal.md`, the journal is right._

**2026-12-20 07:47 UTC** · venue `shadow-ledger(okx-no-key)` → shadow book (paper) · cash $-132,669.40 · equity $74,807.24

_Venue cost: 0.02 % maker / 0.05 % taker per side · **$816.79 paid on this book to date** · every graded R is net of it · live orders refused when the fee costs more than 0.25R of the trade's own risk_

## Orders resting on the book now (0)

_None. Every symbol is scanned each cycle; a resting entry above is a trigger waiting to be hit, not a position._

## Positions (6)

| symbol | qty | entry | mark | P&L | stop | target | R held |
|---|---|---|---|---|---|---|---|
| ADA/USD | 96562.4 | 0.12814794 | 0.13198 | $370.03 | 0.12711234 | 0.13125475 | +3.70R |
| BTC/USD | 0.178493 | 45732.71 | 46535.31 | $143.26 | 45110.004 | 46622.67 | +1.19R |
| DOGE/USD | 181657 | 0.04411089 | 0.0498 | $1,033.47 | 0.04342278 | 0.04514304 | +8.27R |
| ETH/USD | 0.752377 | 1412.2012 | 1550.06 | $103.72 | 1312.5171 | 1561.7273 | +1.38R |
| LTC/USD | 63.6943 | 41.1 | 42.77 | $106.37 | 39.53 | 43.01 | +1.06R |
| XRP/USD | 3921.2 | 0.78676746 | 0.7833 | $-13.60 | 0.76126507 | 0.80545612 | -0.14R |

## Last 12 signals (1714 ever logged)

| time | symbol | skill | score | entry | stop | target | size | outcome |
|---|---|---|---|---|---|---|---|---|
| 12-20 07:47 | AVAX/USD | C-M15-three-outside-down | 3/5 | 6.0088835 | 6.0342912 | 5.9707719 | $75.00 | paper-graded (spot cannot short) |
| 12-20 07:47 | AVAX/USD | C-M15-tweezer-top | 3/5 | 6.0088835 | 6.0342912 | 5.9707719 | $75.00 | paper-graded (spot cannot short) |
| 12-20 07:47 | BCH/USD | C-M15-three-crows | 3/5 | 181.77439 | 182.71403 | 180.36494 | $75.00 | paper-graded (spot cannot short) |
| 12-20 07:47 | BCH/USD | S18-rsi2-short | 3/5 | 182.24 | 184.22732 | 179.75585 | $75.00 | paper-graded (spot cannot short) |
| 12-20 07:47 | BCH/USD | S1-pullback-short | 3/5 | 183.17112 | 184.98403 | 180.45176 | $75.00 | paper-graded (spot cannot short) |
| 12-20 07:47 | LTC/USD | C-M15-homing-pigeon | 3/5 | 42.765392 | 42.506519 | 43.153701 | $75.00 | not fired (guard/duplicate) |
| 12-20 07:47 | LTC/USD | C-H1-tweezer-bottom | 4/5 | 42.635392 | 42.166519 | 43.338701 | $100.00 | not fired (guard/duplicate) |
| 12-20 07:47 | LTC/USD | C-H1-bull-engulfing | 4/5 | 42.635392 | 42.166519 | 43.338701 | $100.00 | not fired (guard/duplicate) |
| 12-20 07:47 | LTC/USD | S25-session-break-long | 4/5 | 42.575392 | 42.189216 | 43.225118 | $100.00 | not fired (guard/duplicate) |
| 12-20 07:47 | LTC/USD | S21-pivot-R1-long | 4/5 | 42.332059 | 40.973333 | 44.913333 | $100.00 | not fired (guard/duplicate) |
| 12-20 07:47 | LTC/USD | S18-rsi2-short | 4/5 | 42.72 | 43.264706 | 42.039117 | $100.00 | not fired (guard/duplicate) |
| 12-20 07:47 | LINK/USD | C-M15-bear-engulfing | 4/5 | 7.8501426 | 7.8896434 | 7.7908915 | $100.00 | paper-graded (spot cannot short) |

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
