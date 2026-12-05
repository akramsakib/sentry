# Sentry — live status

_Written by the bot at the end of every cycle. Never edited by hand — if it disagrees with `journal.md`, the journal is right._

**2026-12-05 04:42 UTC** · venue `shadow-ledger(okx-no-key)` → shadow book (paper) · cash $-114,502.16 · equity $52,917.77

_Venue cost: 0.02 % maker / 0.05 % taker per side · **$545.44 paid on this book to date** · every graded R is net of it · live orders refused when the fee costs more than 0.25R of the trade's own risk_

## Orders resting on the book now (4)

| symbol | order | trigger | size | notional | risk | tape | to trigger | age |
|---|---|---|---|---|---|---|---|---|
| DOGE/USD | buy_limit | 0.04597 | 41362.9 | $1,901 | $75.00 | 0.04591 | +0.13% | 0 min |
| SOL/USD | buy_stop | 57.084422 | 26.5912 | $1,518 | $75.00 | 57.21 | -0.22% | 0 min |
| SOL/USD | buy_stop | 57.364422 | 40.0967 | $2,300 | $75.00 | 57.21 | +0.27% | 0 min |
| XRP/USD | buy_stop | 0.73682364 | 1992.94 | $1,468 | $75.00 | 0.7308 | +0.82% | 0 min |

_Entries expire after 6 h (`pending_ttl_h`): a breakout trigger from 6 hours ago is not the same trade, it is just an old order._

## Positions (2)

| symbol | qty | entry | mark | P&L | stop | target | R held |
|---|---|---|---|---|---|---|---|
| BTC/USD | 0.0544657 | 44523.44 | 44523.44 | $0.00 | 43432.588 | 50228.672 | +0.00R |
| ETH/USD | 0.752377 | 1412.2012 | 1402.6 | $-7.22 | 1312.5171 | 1561.7273 | -0.10R |

## Last 12 signals (1132 ever logged)

| time | symbol | skill | score | entry | stop | target | size | outcome |
|---|---|---|---|---|---|---|---|---|
| 12-05 04:42 | AVAX/USD | S13-ichimoku-short | 4/5 | 5.4063396 | 5.7133209 | 5.0419801 | $100.00 | paper-graded (spot cannot short) |
| 12-05 04:42 | BCH/USD | S13-ichimoku-short | 3/5 | 170.34944 | 186.81113 | 158.58838 | $75.00 | paper-graded (spot cannot short) |
| 12-05 04:42 | LTC/USD | S13-ichimoku-short | 4/5 | 34.025664 | 36.173672 | 31.779742 | $100.00 | paper-graded (spot cannot short) |
| 12-05 04:42 | LINK/USD | S13-ichimoku-short | 4/5 | 7.4084794 | 7.8970412 | 6.9230313 | $100.00 | paper-graded (spot cannot short) |
| 12-05 04:42 | ADA/USD | S13-ichimoku-short | 4/5 | 0.12054339 | 0.12766323 | 0.11156965 | $100.00 | paper-graded (spot cannot short) |
| 12-05 04:42 | ADA/USD | S18-rsi2-short | 3/5 | 0.1212 | 0.12645292 | 0.11463385 | $75.00 | paper-graded (spot cannot short) |
| 12-05 04:42 | DOGE/USD | S13-ichimoku-short | 4/5 | 0.04569802 | 0.05079897 | 0.04198091 | $100.00 | paper-graded (spot cannot short) |
| 12-05 04:42 | DOGE/USD | S18-ma-revert-long | 3/5 | 0.04597 | 0.04415678 | 0.05074453 | $75.00 | order placed |
| 12-05 04:42 | SOL/USD | C-M15-tweezer-bottom | 3/5 | 57.364422 | 55.493944 | 60.17014 | $75.00 | order placed |
| 12-05 04:42 | SOL/USD | C-H1-tweezer-bottom | 3/5 | 57.084422 | 54.263944 | 61.31514 | $75.00 | order placed |
| 12-05 04:42 | SOL/USD | S13-ichimoku-short | 4/5 | 56.758366 | 61.398267 | 52.362708 | $100.00 | paper-graded (spot cannot short) |
| 12-05 04:42 | XRP/USD | C-H1-tweezer-bottom | 3/5 | 0.73682364 | 0.69919089 | 0.79327278 | $75.00 | order placed |

## Accuracy so far

20 graded outcomes (6 win / 13 loss / 1 scratch) · win rate 32% · avg -1.32R · sizing today: score 3 -> $75.00 · score 4 -> $100.00 · score 5 -> $125.00

_Risk per trade is this bot's own decision: it scales with the accuracy it has demonstrated on its own fills, bounded by `min_risk`/`max_risk`, then by `live_max_risk` on a live venue._

## This cycle: 4 new order(s), 10 symbols scanned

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
