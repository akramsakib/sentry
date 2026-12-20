# Sentry — live status

_Written by the bot at the end of every cycle. Never edited by hand — if it disagrees with `journal.md`, the journal is right._

**2026-12-20 17:59 UTC** · venue `shadow-ledger(okx-no-key)` → shadow book (paper) · cash $-116,196.90 · equity $75,896.62

_Venue cost: 0.02 % maker / 0.05 % taker per side · **$820.08 paid on this book to date** · every graded R is net of it · live orders refused when the fee costs more than 0.25R of the trade's own risk_

## Orders resting on the book now (0)

_None. Every symbol is scanned each cycle; a resting entry above is a trigger waiting to be hit, not a position._

## Positions (6)

| symbol | qty | entry | mark | P&L | stop | target | R held |
|---|---|---|---|---|---|---|---|
| ADA/USD | 10526.3 | 0.1347 | 0.13329 | $-14.84 | 0.1252 | 0.151 | -0.15R |
| BTC/USD | 0.178493 | 45732.71 | 46684.86 | $169.95 | 45110.004 | 46622.67 | +1.42R |
| DOGE/USD | 181657 | 0.04411089 | 0.04954 | $986.24 | 0.04342278 | 0.04514304 | +7.89R |
| ETH/USD | 0.752377 | 1412.2012 | 1547.1 | $101.49 | 1312.5171 | 1561.7273 | +1.35R |
| LTC/USD | 63.6943 | 41.1 | 44.084 | $190.06 | 39.53 | 43.01 | +1.90R |
| XRP/USD | 3921.2 | 0.78676746 | 0.7856 | $-4.58 | 0.76126507 | 0.80545612 | -0.05R |

## Last 12 signals (1736 ever logged)

| time | symbol | skill | score | entry | stop | target | size | outcome |
|---|---|---|---|---|---|---|---|---|
| 12-20 17:59 | LTC/USD | S4-band-fade-short | 3/5 | 44.20359 | 44.553296 | 43.133 | $75.00 | not fired (guard/duplicate) |
| 12-20 17:59 | ADA/USD | C-H1-homing-pigeon | 3/5 | 0.13312774 | 0.13168065 | 0.13529839 | $75.00 | not fired (guard/duplicate) |
| 12-20 17:59 | ADA/USD | C-H1-shooting-star | 3/5 | 0.13187226 | 0.13331935 | 0.12970161 | $75.00 | not fired (guard/duplicate) |
| 12-20 13:50 | BCH/USD | S18-ma-revert-short | 3/5 | 188.36 | 189.81983 | 183.11416 | $75.00 | paper-graded (spot cannot short) |
| 12-20 13:50 | BCH/USD | S4-band-fade-short | 4/5 | 184.32578 | 189.2359 | 182.8605 | $100.00 | paper-graded (spot cannot short) |
| 12-20 13:50 | LTC/USD | C-M15-three-soldiers | 4/5 | 43.528054 | 43.104866 | 44.162835 | $100.00 | not fired (guard/duplicate) |
| 12-20 13:50 | LTC/USD | C-H1-shooting-star | 3/5 | 42.691946 | 43.005134 | 42.222165 | $75.00 | not fired (guard/duplicate) |
| 12-20 13:50 | LTC/USD | S22-rsi-bull-div | 4/5 | 43.528054 | 42.414866 | 45.197835 | $100.00 | not fired (guard/duplicate) |
| 12-20 13:50 | LINK/USD | S4-band-fade-short | 3/5 | 7.9412953 | 8.0404001 | 7.88275 | $75.00 | paper-graded (spot cannot short) |
| 12-20 13:50 | ADA/USD | S21-pivot-R1-long | 4/5 | 0.1338961 | 0.1252 | 0.151 | $100.00 | order placed |
| 12-20 13:50 | ADA/USD | S4-band-fade-short | 4/5 | 0.13402511 | 0.13527662 | 0.13235 | $100.00 | paper-graded (spot cannot short) |
| 12-20 13:50 | DOGE/USD | C-H1-tweezer-bottom | 4/5 | 0.05020153 | 0.04964618 | 0.05103456 | $100.00 | not fired (guard/duplicate) |

## Accuracy so far

27 graded outcomes (11 win / 14 loss / 2 scratch) · win rate 44% · avg -0.43R · sizing today: score 3 -> $75.00 · score 4 -> $100.00 · score 5 -> $125.00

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
