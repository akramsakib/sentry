# Sentry — live status

_Written by the bot at the end of every cycle. Never edited by hand — if it disagrees with `journal.md`, the journal is right._

**2026-12-23 21:40 UTC** · venue `shadow-ledger(okx-no-key)` → shadow book (paper) · cash $-110,504.85 · equity $72,592.20

_Venue cost: 0.02 % maker / 0.05 % taker per side · **$906.11 paid on this book to date** · every graded R is net of it · live orders refused when the fee costs more than 0.25R of the trade's own risk_

## Orders resting on the book now (1)

| symbol | order | trigger | size | notional | risk | tape | to trigger | age |
|---|---|---|---|---|---|---|---|---|
| BCH/USD | buy_limit | 181.35262 | 18.3839 | $3,334 | $50.00 | 181.83 | -0.26% | 0 min |

_Entries expire after 6 h (`pending_ttl_h`): a breakout trigger from 6 hours ago is not the same trade, it is just an old order._

## Positions (5)

| symbol | qty | entry | mark | P&L | stop | target | R held |
|---|---|---|---|---|---|---|---|
| AVAX/USD | 2895.98 | 5.579828 | 5.774 | $562.32 | 5.55393 | 5.6186749 | +7.50R |
| BTC/USD | 0.0148865 | 48624 | 46859.24 | $-26.27 | 45265.244 | 49965.24 | -0.53R |
| DOGE/USD | 125471 | 0.04780057 | 0.04932 | $190.64 | 0.04700357 | 0.04899609 | +1.91R |
| SOL/USD | 13.6935 | 61.578792 | 58.65 | $-40.11 | 57.927416 | 63.202283 | -0.80R |
| XRP/USD | 10651.9 | 0.76349828 | 0.7686 | $54.34 | 0.75880429 | 0.77053928 | +1.09R |

## Last 12 signals (1923 ever logged)

| time | symbol | skill | score | entry | stop | target | size | outcome |
|---|---|---|---|---|---|---|---|---|
| 12-23 21:40 | AVAX/USD | C-M15-evening-star | 5/5 | 5.7244271 | 5.7959322 | 5.6171695 | $62.00 | not fired (guard/duplicate) |
| 12-23 21:40 | BCH/USD | C-H1-shooting-star | 4/5 | 181.82714 | 183.85715 | 178.78213 | $50.00 | paper-graded (spot cannot short) |
| 12-23 21:40 | BCH/USD | S1-pullback-long | 4/5 | 181.35262 | 178.63285 | 185.43227 | $50.00 | order placed |
| 12-23 21:40 | LINK/USD | C-M15-evening-star | 4/5 | 7.6530569 | 7.7348577 | 7.5303556 | $50.00 | paper-graded (spot cannot short) |
| 12-23 21:40 | LINK/USD | C-H1-tweezer-top | 3/5 | 7.6650569 | 7.7458577 | 7.5438556 | $50.00 | paper-graded (spot cannot short) |
| 12-23 21:40 | ADA/USD | C-M15-evening-star | 5/5 | 0.12624862 | 0.12757844 | 0.12425389 | $62.00 | paper-graded (spot cannot short) |
| 12-23 21:40 | DOGE/USD | C-M15-evening-star | 5/5 | 0.0492154 | 0.04969651 | 0.04849372 | $62.00 | not fired (guard/duplicate) |
| 12-23 21:40 | XRP/USD | C-H1-tweezer-top | 4/5 | 0.76937487 | 0.77611283 | 0.75926793 | $50.00 | not fired (guard/duplicate) |
| 12-23 21:40 | XRP/USD | S23-upthrust-short | 4/5 | 0.76937487 | 0.77611283 | 0.75931926 | $50.00 | not fired (guard/duplicate) |
| 12-23 21:40 | XRP/USD | S22-rsi-bear-div | 4/5 | 0.76757487 | 0.77721283 | 0.75311793 | $50.00 | not fired (guard/duplicate) |
| 12-23 21:40 | ETH/USD | C-M15-evening-star | 4/5 | 1509.5332 | 1527.3221 | 1482.8499 | $50.00 | paper-graded (spot cannot short) |
| 12-23 16:50 | AVAX/USD | C-M15-three-soldiers | 4/5 | 5.6871053 | 5.6457368 | 5.7491579 | $50.00 | not fired (guard/duplicate) |

## Accuracy so far

34 graded outcomes (15 win / 17 loss / 2 scratch) · win rate 47% · avg -0.10R · sizing today: score 3 -> $50.00 · score 4 -> $50.00 · score 5 -> $62.00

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
