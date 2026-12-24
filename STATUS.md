# Sentry — live status

_Written by the bot at the end of every cycle. Never edited by hand — if it disagrees with `journal.md`, the journal is right._

**2026-12-24 01:55 UTC** · venue `shadow-ledger(okx-no-key)` → shadow book (paper) · cash $-110,504.85 · equity $74,514.99

_Venue cost: 0.02 % maker / 0.05 % taker per side · **$906.11 paid on this book to date** · every graded R is net of it · live orders refused when the fee costs more than 0.25R of the trade's own risk_

## Orders resting on the book now (1)

| symbol | order | trigger | size | notional | risk | tape | to trigger | age |
|---|---|---|---|---|---|---|---|---|
| BCH/USD | buy_limit | 181.35262 | 18.3839 | $3,334 | $50.00 | 182.75 | -0.76% | 255 min |

_Entries expire after 6 h (`pending_ttl_h`): a breakout trigger from 6 hours ago is not the same trade, it is just an old order._

## Positions (5)

| symbol | qty | entry | mark | P&L | stop | target | R held |
|---|---|---|---|---|---|---|---|
| AVAX/USD | 2895.98 | 5.579828 | 5.846 | $770.83 | 5.55393 | 5.6186749 | +10.28R |
| BTC/USD | 0.0148865 | 48624 | 47074.22 | $-23.07 | 45265.244 | 49965.24 | -0.46R |
| DOGE/USD | 125471 | 0.04780057 | 0.04971 | $239.58 | 0.04700357 | 0.04899609 | +2.40R |
| SOL/USD | 13.6935 | 61.578792 | 59.08 | $-34.22 | 57.927416 | 63.202283 | -0.68R |
| XRP/USD | 10651.9 | 0.76349828 | 0.7743 | $115.06 | 0.75880429 | 0.77053928 | +2.30R |

## Last 12 signals (1935 ever logged)

| time | symbol | skill | score | entry | stop | target | size | outcome |
|---|---|---|---|---|---|---|---|---|
| 12-24 01:55 | AVAX/USD | C-M15-tweezer-top | 3/5 | 5.8233258 | 5.8591854 | 5.7695366 | $50.00 | not fired (guard/duplicate) |
| 12-24 01:55 | AVAX/USD | S22-rsi-bear-div | 4/5 | 5.8233258 | 5.8871854 | 5.7275366 | $50.00 | not fired (guard/duplicate) |
| 12-24 01:55 | LTC/USD | C-M15-marubozu | 3/5 | 42.042379 | 42.289052 | 41.672371 | $50.00 | paper-graded (spot cannot short) |
| 12-24 01:55 | LINK/USD | C-M15-gravestone | 3/5 | 7.7135163 | 7.7567094 | 7.6487266 | $50.00 | paper-graded (spot cannot short) |
| 12-24 01:55 | LINK/USD | C-M15-shooting-star | 3/5 | 7.7135163 | 7.7567094 | 7.6487266 | $50.00 | paper-graded (spot cannot short) |
| 12-24 01:55 | ADA/USD | C-M15-tweezer-top | 4/5 | 0.12685981 | 0.12775048 | 0.12552381 | $50.00 | paper-graded (spot cannot short) |
| 12-24 01:55 | DOGE/USD | C-M15-tweezer-top | 4/5 | 0.04956804 | 0.04986989 | 0.04911527 | $50.00 | not fired (guard/duplicate) |
| 12-24 01:55 | SOL/USD | C-M15-tweezer-top | 4/5 | 58.953743 | 59.325643 | 58.395891 | $50.00 | not fired (guard/duplicate) |
| 12-24 01:55 | SOL/USD | C-H1-morning-star | 3/5 | 59.336257 | 58.554357 | 60.509109 | $50.00 | not fired (guard/duplicate) |
| 12-24 01:55 | ETH/USD | C-M15-bear-harami | 3/5 | 1524.7921 | 1535.5898 | 1508.5954 | $50.00 | paper-graded (spot cannot short) |
| 12-24 01:55 | ETH/USD | C-M15-tweezer-top | 3/5 | 1524.7921 | 1535.5898 | 1508.5954 | $50.00 | paper-graded (spot cannot short) |
| 12-24 01:55 | BTC/USD | C-M15-tweezer-top | 5/5 | 46988.314 | 47322.916 | 46486.411 | $62.00 | not fired (guard/duplicate) |

## Accuracy so far

34 graded outcomes (15 win / 17 loss / 2 scratch) · win rate 47% · avg -0.10R · sizing today: score 3 -> $75.00 · score 4 -> $100.00 · score 5 -> $125.00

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
