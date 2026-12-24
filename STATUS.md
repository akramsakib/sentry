# Sentry — live status

_Written by the bot at the end of every cycle. Never edited by hand — if it disagrees with `journal.md`, the journal is right._

**2026-12-24 15:45 UTC** · venue `shadow-ledger(okx-no-key)` → shadow book (paper) · cash $-113,624.14 · equity $81,067.28

_Venue cost: 0.02 % maker / 0.05 % taker per side · **$907.67 paid on this book to date** · every graded R is net of it · live orders refused when the fee costs more than 0.25R of the trade's own risk_

## Orders resting on the book now (1)

| symbol | order | trigger | size | notional | risk | tape | to trigger | age |
|---|---|---|---|---|---|---|---|---|
| ADA/USD | buy_stop | 0.13462484 | 21204.7 | $2,855 | $75.00 | 0.1324 | +1.68% | 0 min |

_Entries expire after 6 h (`pending_ttl_h`): a breakout trigger from 6 hours ago is not the same trade, it is just an old order._

## Positions (5)

| symbol | qty | entry | mark | P&L | stop | target | R held |
|---|---|---|---|---|---|---|---|
| AVAX/USD | 2895.98 | 5.579828 | 6.064 | $1,402.15 | 5.55393 | 5.6186749 | +18.70R |
| BTC/USD | 0.0148865 | 48624 | 49317.12 | $10.32 | 45265.244 | 49965.24 | +0.21R |
| DOGE/USD | 125471 | 0.04780057 | 0.05097 | $397.67 | 0.04700357 | 0.04899609 | +3.98R |
| SOL/USD | 13.6935 | 61.578792 | 61.39 | $-2.59 | 57.927416 | 63.202283 | -0.05R |
| XRP/USD | 10651.9 | 0.76349828 | 0.8156 | $554.98 | 0.75880429 | 0.77053928 | +11.10R |

## Last 12 signals (1979 ever logged)

| time | symbol | skill | score | entry | stop | target | size | outcome |
|---|---|---|---|---|---|---|---|---|
| 12-24 15:45 | BCH/USD | C-M15-tweezer-top | 4/5 | 184.40197 | 187.58508 | 179.6273 | $100.00 | paper-graded (spot cannot short) |
| 12-24 15:45 | LTC/USD | C-M15-bear-harami | 4/5 | 41.978256 | 42.674361 | 40.934098 | $100.00 | paper-graded (spot cannot short) |
| 12-24 15:45 | ADA/USD | S16-inside-short | 4/5 | 0.13127516 | 0.13481211 | 0.12952733 | $100.00 | paper-graded (spot cannot short) |
| 12-24 15:45 | ADA/USD | S16-inside-long | 3/5 | 0.13462484 | 0.13108789 | 0.13637267 | $75.00 | order placed |
| 12-24 15:45 | ADA/USD | S18-ma-revert-short | 3/5 | 0.1324 | 0.13364845 | 0.12905687 | $75.00 | paper-graded (spot cannot short) |
| 12-24 15:45 | DOGE/USD | S16-inside-short | 4/5 | 0.05053574 | 0.05167065 | 0.04991613 | $100.00 | not fired (guard/duplicate) |
| 12-24 15:45 | DOGE/USD | S16-inside-long | 3/5 | 0.05160426 | 0.05046935 | 0.05222387 | $75.00 | not fired (guard/duplicate) |
| 12-24 15:45 | SOL/USD | S23-upthrust-short | 4/5 | 60.314178 | 61.029554 | 59.225398 | $100.00 | not fired (guard/duplicate) |
| 12-24 15:45 | SOL/USD | S16-inside-short | 4/5 | 60.964178 | 62.379554 | 60.182674 | $100.00 | not fired (guard/duplicate) |
| 12-24 15:45 | SOL/USD | S16-inside-long | 3/5 | 62.295822 | 60.880446 | 63.077326 | $75.00 | not fired (guard/duplicate) |
| 12-24 15:45 | SOL/USD | S18-ma-revert-short | 3/5 | 61.41 | 61.968217 | 59.846883 | $75.00 | not fired (guard/duplicate) |
| 12-24 15:45 | XRP/USD | S16-inside-short | 4/5 | 0.80935138 | 0.82777154 | 0.79887074 | $100.00 | not fired (guard/duplicate) |

## Accuracy so far

34 graded outcomes (15 win / 17 loss / 2 scratch) · win rate 47% · avg -0.10R · sizing today: score 3 -> $75.00 · score 4 -> $100.00 · score 5 -> $125.00

_Risk per trade is this bot's own decision: it scales with the accuracy it has demonstrated on its own fills, bounded by `min_risk`/`max_risk`, then by `live_max_risk` on a live venue._

## This cycle: 1 new order(s), 10 symbols scanned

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
