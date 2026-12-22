# Sentry — live status

_Written by the bot at the end of every cycle. Never edited by hand — if it disagrees with `journal.md`, the journal is right._

**2026-12-22 10:44 UTC** · venue `shadow-ledger(okx-no-key)` → shadow book (paper) · cash $-76,023.26 · equity $70,116.56

_Venue cost: 0.02 % maker / 0.05 % taker per side · **$862.49 paid on this book to date** · every graded R is net of it · live orders refused when the fee costs more than 0.25R of the trade's own risk_

## Orders resting on the book now (2)

| symbol | order | trigger | size | notional | risk | tape | to trigger | age |
|---|---|---|---|---|---|---|---|---|
| BCH/USD | buy_stop | 179.72795 | 26.2174 | $4,712 | $125.00 | 177.41 | +1.31% | 0 min |
| SOL/USD | buy_stop | 57.8 | 136.946 | $7,915 | $100.00 | 57.5 | +0.52% | 0 min |

_Entries expire after 6 h (`pending_ttl_h`): a breakout trigger from 6 hours ago is not the same trade, it is just an old order._

## Positions (3)

| symbol | qty | entry | mark | P&L | stop | target | R held |
|---|---|---|---|---|---|---|---|
| ADA/USD | 10526.3 | 0.1347 | 0.12574 | $-94.32 | 0.1252 | 0.151 | -0.94R |
| ETH/USD | 0.752377 | 1412.2012 | 1476.03 | $48.02 | 1312.5171 | 1561.7273 | +0.64R |
| LTC/USD | 386.383 | 41.772517 | 42.214 | $170.58 | 41.513707 | 42.160733 | +1.71R |

## Last 12 signals (1836 ever logged)

| time | symbol | skill | score | entry | stop | target | size | outcome |
|---|---|---|---|---|---|---|---|---|
| 12-22 10:44 | AVAX/USD | S18-rsi2-short | 4/5 | 5.706 | 5.7625136 | 5.6353581 | $100.00 | paper-graded (spot cannot short) |
| 12-22 10:44 | BCH/USD | C-H1-tweezer-bottom | 5/5 | 179.72795 | 174.96012 | 186.87969 | $125.00 | order placed |
| 12-22 10:44 | LTC/USD | C-H1-three-inside-up | 5/5 | 41.811906 | 41.055234 | 42.946915 | $125.00 | not fired (guard/duplicate) |
| 12-22 10:44 | LTC/USD | S13-ichimoku-short | 3/5 | 41.95714 | 41.920719 | 41.098059 | $75.00 | not fired (guard/duplicate) |
| 12-22 10:44 | LINK/USD | S18-rsi2-short | 4/5 | 7.639 | 7.7272021 | 7.5287474 | $100.00 | paper-graded (spot cannot short) |
| 12-22 10:44 | ADA/USD | C-H1-three-inside-up | 5/5 | 0.12522754 | 0.12218115 | 0.12979712 | $125.00 | not fired (guard/duplicate) |
| 12-22 10:44 | ADA/USD | C-H1-morning-star | 5/5 | 0.12522754 | 0.12218115 | 0.12979712 | $125.00 | not fired (guard/duplicate) |
| 12-22 10:44 | DOGE/USD | C-M15-gravestone | 3/5 | 0.04746129 | 0.04773177 | 0.04705557 | $75.00 | paper-graded (spot cannot short) |
| 12-22 10:44 | DOGE/USD | C-M15-shooting-star | 3/5 | 0.04746129 | 0.04773177 | 0.04705557 | $75.00 | paper-graded (spot cannot short) |
| 12-22 10:44 | SOL/USD | C-M15-tweezer-bottom | 4/5 | 57.460087 | 57.069783 | 58.045543 | $100.00 | order placed |
| 12-22 10:44 | XRP/USD | S13-ichimoku-short | 4/5 | 0.74972142 | 0.75585717 | 0.73634746 | $100.00 | paper-graded (spot cannot short) |
| 12-22 10:44 | XRP/USD | S18-rsi2-short | 4/5 | 0.7507 | 0.75852866 | 0.74091417 | $100.00 | paper-graded (spot cannot short) |

## Accuracy so far

31 graded outcomes (14 win / 15 loss / 2 scratch) · win rate 48% · avg -0.09R · sizing today: score 3 -> $75.00 · score 4 -> $100.00 · score 5 -> $125.00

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
