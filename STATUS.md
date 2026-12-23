# Sentry — live status

_Written by the bot at the end of every cycle. Never edited by hand — if it disagrees with `journal.md`, the journal is right._

**2026-12-23 16:50 UTC** · venue `shadow-ledger(okx-no-key)` → shadow book (paper) · cash $-99,185.33 · equity $71,536.04

_Venue cost: 0.02 % maker / 0.05 % taker per side · **$906.11 paid on this book to date** · every graded R is net of it · live orders refused when the fee costs more than 0.25R of the trade's own risk_

## Orders resting on the book now (2)

| symbol | order | trigger | size | notional | risk | tape | to trigger | age |
|---|---|---|---|---|---|---|---|---|
| XRP/USD | buy_stop | 0.7632 | 4168.16 | $3,181 | $50.00 | 0.7632 | +0.00% | 0 min |
| XRP/USD | buy_stop | 0.76349828 | 10651.9 | $8,133 | $50.00 | 0.7632 | +0.04% | 0 min |

_Entries expire after 6 h (`pending_ttl_h`): a breakout trigger from 6 hours ago is not the same trade, it is just an old order._

## Positions (4)

| symbol | qty | entry | mark | P&L | stop | target | R held |
|---|---|---|---|---|---|---|---|
| AVAX/USD | 2895.98 | 5.579828 | 5.681 | $292.99 | 5.55393 | 5.6186749 | +3.91R |
| BTC/USD | 0.0148865 | 48624 | 46807.85 | $-27.04 | 45265.244 | 49965.24 | -0.54R |
| DOGE/USD | 125471 | 0.04780057 | 0.04875 | $119.13 | 0.04700357 | 0.04899609 | +1.19R |
| SOL/USD | 13.6935 | 61.578792 | 58.7 | $-39.42 | 57.927416 | 63.202283 | -0.79R |

## Last 12 signals (1912 ever logged)

| time | symbol | skill | score | entry | stop | target | size | outcome |
|---|---|---|---|---|---|---|---|---|
| 12-23 16:50 | AVAX/USD | C-M15-three-soldiers | 4/5 | 5.6871053 | 5.6457368 | 5.7491579 | $50.00 | not fired (guard/duplicate) |
| 12-23 16:50 | AVAX/USD | S23-spring-long | 3/5 | 5.6511053 | 5.5547368 | 5.7991895 | $50.00 | not fired (guard/duplicate) |
| 12-23 16:50 | AVAX/USD | S13-ichimoku-short | 4/5 | 5.6688421 | 5.7813158 | 5.5436842 | $50.00 | not fired (guard/duplicate) |
| 12-23 16:50 | BCH/USD | C-M15-tweezer-top | 4/5 | 180.05866 | 181.46335 | 177.95164 | $50.00 | paper-graded (spot cannot short) |
| 12-23 16:50 | BCH/USD | S13-ichimoku-short | 4/5 | 179.79799 | 183.23901 | 175.26056 | $50.00 | paper-graded (spot cannot short) |
| 12-23 16:50 | LINK/USD | S13-ichimoku-short | 3/5 | 7.6357528 | 7.8219943 | 7.4547081 | $50.00 | paper-graded (spot cannot short) |
| 12-23 16:50 | ADA/USD | S13-ichimoku-short | 4/5 | 0.12485323 | 0.12834354 | 0.12148072 | $50.00 | paper-graded (spot cannot short) |
| 12-23 16:50 | DOGE/USD | S13-ichimoku-short | 4/5 | 0.04864898 | 0.05000204 | 0.04740501 | $50.00 | not fired (guard/duplicate) |
| 12-23 16:50 | SOL/USD | S23-spring-long | 3/5 | 58.903228 | 57.846929 | 60.520079 | $50.00 | not fired (guard/duplicate) |
| 12-23 16:50 | SOL/USD | S13-ichimoku-short | 4/5 | 58.550157 | 59.839685 | 57.048975 | $50.00 | not fired (guard/duplicate) |
| 12-23 16:50 | XRP/USD | C-M15-tweezer-bottom | 3/5 | 0.76349828 | 0.75880429 | 0.77053928 | $50.00 | order placed |
| 12-23 16:50 | XRP/USD | S23-spring-long | 3/5 | 0.76229828 | 0.75120429 | 0.77925039 | $50.00 | order placed |

## Accuracy so far

34 graded outcomes (15 win / 17 loss / 2 scratch) · win rate 47% · avg -0.10R · sizing today: score 3 -> $50.00 · score 4 -> $50.00 · score 5 -> $62.00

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
