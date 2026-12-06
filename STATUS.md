# Sentry — live status

_Written by the bot at the end of every cycle. Never edited by hand — if it disagrees with `journal.md`, the journal is right._

**2026-12-06 10:58 UTC** · venue `shadow-ledger(okx-no-key)` → shadow book (paper) · cash $-124,321.11 · equity $55,574.34

_Venue cost: 0.02 % maker / 0.05 % taker per side · **$553.00 paid on this book to date** · every graded R is net of it · live orders refused when the fee costs more than 0.25R of the trade's own risk_

## Orders resting on the book now (2)

| symbol | order | trigger | size | notional | risk | tape | to trigger | age |
|---|---|---|---|---|---|---|---|---|
| LINK/USD | buy_stop | 7.4885349 | 376.181 | $2,817 | $75.00 | 7.447 | +0.56% | 0 min |
| LTC/USD | buy_stop | 33.16 | 100.398 | $3,329 | $75.00 | 33.07 | +0.27% | 0 min |

_Entries expire after 6 h (`pending_ttl_h`): a breakout trigger from 6 hours ago is not the same trade, it is just an old order._

## Positions (4)

| symbol | qty | entry | mark | P&L | stop | target | R held |
|---|---|---|---|---|---|---|---|
| ADA/USD | 31030.6 | 0.12197628 | 0.12448 | $77.69 | 0.11955931 | 0.12560172 | +1.04R |
| BTC/USD | 0.0544657 | 44523.44 | 44888.01 | $19.86 | 43432.588 | 50228.672 | +0.26R |
| DOGE/USD | 86264.9 | 0.04476 | 0.04661 | $159.59 | 0.04360078 | 0.04600305 | +1.60R |
| ETH/USD | 0.752377 | 1412.2012 | 1411.38 | $-0.62 | 1312.5171 | 1561.7273 | -0.01R |

## Last 12 signals (1171 ever logged)

| time | symbol | skill | score | entry | stop | target | size | outcome |
|---|---|---|---|---|---|---|---|---|
| 12-06 10:58 | BCH/USD | S4-band-fade-short | 4/5 | 169.35511 | 175.08726 | 159.2995 | $100.00 | paper-graded (spot cannot short) |
| 12-06 10:58 | LTC/USD | C-H1-tweezer-bottom | 3/5 | 32.94681 | 32.412975 | 33.747563 | $75.00 | order placed |
| 12-06 10:58 | LINK/USD | C-H1-three-outside-down | 4/5 | 7.3254651 | 7.4358374 | 7.1599066 | $100.00 | paper-graded (spot cannot short) |
| 12-06 10:58 | LINK/USD | C-H1-tweezer-top | 4/5 | 7.3254651 | 7.4358374 | 7.1599066 | $100.00 | paper-graded (spot cannot short) |
| 12-06 10:58 | LINK/USD | C-H1-bear-engulfing | 4/5 | 7.3254651 | 7.4358374 | 7.1599066 | $100.00 | paper-graded (spot cannot short) |
| 12-06 10:58 | LINK/USD | C-H1-shooting-star | 4/5 | 7.3254651 | 7.4358374 | 7.1599066 | $100.00 | paper-graded (spot cannot short) |
| 12-06 10:58 | LINK/USD | S22-rsi-bull-div | 3/5 | 7.4885349 | 7.2891626 | 7.7875934 | $75.00 | order placed |
| 12-06 10:58 | ADA/USD | C-M15-three-outside-up | 4/5 | 0.12444827 | 0.12247933 | 0.12740168 | $100.00 | not fired (guard/duplicate) |
| 12-06 10:58 | ADA/USD | C-M15-bull-engulfing | 4/5 | 0.12444827 | 0.12247933 | 0.12740168 | $100.00 | not fired (guard/duplicate) |
| 12-06 10:58 | ADA/USD | C-M15-marubozu | 4/5 | 0.12444827 | 0.12247933 | 0.12740168 | $100.00 | not fired (guard/duplicate) |
| 12-06 10:58 | ADA/USD | S23-upthrust-short | 4/5 | 0.12215173 | 0.12472067 | 0.1182897 | $100.00 | not fired (guard/duplicate) |
| 12-06 10:58 | ETH/USD | C-M15-shooting-star | 4/5 | 1406.1768 | 1426.5229 | 1375.6577 | $100.00 | not fired (guard/duplicate) |

## Accuracy so far

20 graded outcomes (6 win / 13 loss / 1 scratch) · win rate 32% · avg -1.32R · sizing today: score 3 -> $75.00 · score 4 -> $100.00 · score 5 -> $125.00

_Risk per trade is this bot's own decision: it scales with the accuracy it has demonstrated on its own fills, bounded by `min_risk`/`max_risk`, then by `live_max_risk` on a live venue._

## This cycle: 2 new order(s), 10 symbols scanned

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
