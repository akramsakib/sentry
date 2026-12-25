# Sentry — live status

_Written by the bot at the end of every cycle. Never edited by hand — if it disagrees with `journal.md`, the journal is right._

**2026-12-25 01:02 UTC** · venue `shadow-ledger(okx-no-key)` → shadow book (paper) · cash $-110,547.29 · equity $78,962.19

_Venue cost: 0.02 % maker / 0.05 % taker per side · **$917.72 paid on this book to date** · every graded R is net of it · live orders refused when the fee costs more than 0.25R of the trade's own risk_

## Orders resting on the book now (1)

| symbol | order | trigger | size | notional | risk | tape | to trigger | age |
|---|---|---|---|---|---|---|---|---|
| ADA/USD | buy_stop | 0.13072096 | 150857 | $19,720 | $100.00 | 0.1305 | +0.17% | 0 min |

_Entries expire after 6 h (`pending_ttl_h`): a breakout trigger from 6 hours ago is not the same trade, it is just an old order._

## Positions (5)

| symbol | qty | entry | mark | P&L | stop | target | R held |
|---|---|---|---|---|---|---|---|
| AVAX/USD | 2895.98 | 5.579828 | 5.939 | $1,040.16 | 5.55393 | 5.6186749 | +13.87R |
| BTC/USD | 0.0148865 | 48624 | 49348.13 | $10.78 | 45265.244 | 49965.24 | +0.22R |
| ETH/USD | 5.49877 | 1546.7664 | 1560.38 | $74.86 | 1524.034 | 1580.8649 | +0.60R |
| SOL/USD | 13.6935 | 61.578792 | 61.27 | $-4.23 | 57.927416 | 63.202283 | -0.08R |
| XRP/USD | 10651.9 | 0.76349828 | 0.8105 | $500.66 | 0.75880429 | 0.77053928 | +10.01R |

## Last 12 signals (1990 ever logged)

| time | symbol | skill | score | entry | stop | target | size | outcome |
|---|---|---|---|---|---|---|---|---|
| 12-25 01:02 | AVAX/USD | C-M15-three-outside-down | 5/5 | 5.9344195 | 5.9759512 | 5.872122 | $125.00 | not fired (guard/duplicate) |
| 12-25 01:02 | AVAX/USD | S22-rsi-bear-div | 4/5 | 5.9344195 | 6.0039512 | 5.830122 | $100.00 | not fired (guard/duplicate) |
| 12-25 01:02 | ADA/USD | S13-ichimoku-long | 4/5 | 0.13072096 | 0.13005808 | 0.13374073 | $100.00 | order placed |
| 12-25 01:02 | SOL/USD | S13-ichimoku-long | 4/5 | 61.328431 | 60.268137 | 62.673662 | $100.00 | not fired (guard/duplicate) |
| 12-25 01:02 | XRP/USD | S13-ichimoku-long | 3/5 | 0.81205116 | 0.79549768 | 0.83051701 | $75.00 | not fired (guard/duplicate) |
| 12-25 01:02 | ETH/USD | C-M15-morning-star | 3/5 | 1563.0766 | 1551.8835 | 1579.8663 | $75.00 | not fired (guard/duplicate) |
| 12-25 01:02 | BTC/USD | S13-ichimoku-long | 3/5 | 49393.057 | 48279.886 | 50418.834 | $75.00 | not fired (guard/duplicate) |
| 12-24 20:54 | LTC/USD | C-H1-three-outside-down | 4/5 | 41.817287 | 42.456783 | 40.858042 | $100.00 | paper-graded (spot cannot short) |
| 12-24 20:54 | LTC/USD | S13-ichimoku-short | 3/5 | 42.14593 | 42.39814 | 41.270309 | $75.00 | paper-graded (spot cannot short) |
| 12-24 20:54 | ETH/USD | C-M15-three-inside-up | 5/5 | 1546.7664 | 1524.034 | 1580.8649 | $125.00 | order placed |
| 12-24 20:54 | BTC/USD | C-H1-evening-star | 4/5 | 48399.287 | 49709.283 | 46434.291 | $100.00 | not fired (guard/duplicate) |
| 12-24 15:45 | BCH/USD | C-M15-tweezer-top | 4/5 | 184.40197 | 187.58508 | 179.6273 | $100.00 | paper-graded (spot cannot short) |

## Accuracy so far

35 graded outcomes (16 win / 17 loss / 2 scratch) · win rate 48% · avg +0.01R · sizing today: score 3 -> $75.00 · score 4 -> $100.00 · score 5 -> $125.00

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
