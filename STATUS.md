# Sentry — live status

_Written by the bot at the end of every cycle. Never edited by hand — if it disagrees with `journal.md`, the journal is right._

**2026-12-30 07:03 UTC** · venue `shadow-ledger(okx-no-key)` → shadow book (paper) · cash $-163,245.84 · equity $70,000.87

_Venue cost: 0.02 % maker / 0.05 % taker per side · **$1,045.57 paid on this book to date** · every graded R is net of it · live orders refused when the fee costs more than 0.25R of the trade's own risk_

## Orders resting on the book now (3)

| symbol | order | trigger | size | notional | risk | tape | to trigger | age |
|---|---|---|---|---|---|---|---|---|
| ETH/USD | buy_stop | 1570.84 | 5.78147 | $9,082 | $100.00 | 1570.84 | +0.00% | 0 min |
| ETH/USD | buy_stop | 1572.8617 | 4.4833 | $7,052 | $100.00 | 1570.84 | +0.13% | 0 min |
| ETH/USD | buy_stop | 1570.84 | 2.46697 | $3,875 | $100.00 | 1570.84 | +0.00% | 0 min |

_Entries expire after 6 h (`pending_ttl_h`): a breakout trigger from 6 hours ago is not the same trade, it is just an old order._

## Positions (3)

| symbol | qty | entry | mark | P&L | stop | target | R held |
|---|---|---|---|---|---|---|---|
| BTC/USD | 0.0148865 | 48624 | 48531.66 | $-1.37 | 45265.244 | 49965.24 | -0.03R |
| DOGE/USD | 149786 | 0.0460368 | 0.04642 | $57.40 | 0.04570299 | 0.04653753 | +1.15R |
| SOL/USD | 13.6935 | 61.578792 | 59.88 | $-23.26 | 57.927416 | 63.202283 | -0.47R |

## Last 12 signals (2261 ever logged)

| time | symbol | skill | score | entry | stop | target | size | outcome |
|---|---|---|---|---|---|---|---|---|
| 12-30 07:03 | LTC/USD | C-M15-tweezer-top | 5/5 | 39.349873 | 39.730318 | 38.779205 | $125.00 | paper-graded (spot cannot short) |
| 12-30 07:03 | LTC/USD | C-M15-bear-engulfing | 5/5 | 39.349873 | 39.730318 | 38.779205 | $125.00 | paper-graded (spot cannot short) |
| 12-30 07:03 | LINK/USD | C-M15-three-outside-down | 5/5 | 7.4374818 | 7.5267955 | 7.3035113 | $125.00 | paper-graded (spot cannot short) |
| 12-30 07:03 | LINK/USD | S22-rsi-bear-div | 4/5 | 7.4374818 | 7.5467955 | 7.2735113 | $100.00 | paper-graded (spot cannot short) |
| 12-30 07:03 | ADA/USD | S21-pivot-S1-short | 4/5 | 0.12424373 | 0.12623333 | 0.12063333 | $100.00 | paper-graded (spot cannot short) |
| 12-30 07:03 | DOGE/USD | C-M15-three-outside-down | 4/5 | 0.04632655 | 0.04679863 | 0.04561843 | $100.00 | not fired (guard/duplicate) |
| 12-30 07:03 | DOGE/USD | C-H1-marubozu | 5/5 | 0.04685345 | 0.04585137 | 0.04835657 | $125.00 | not fired (guard/duplicate) |
| 12-30 07:03 | DOGE/USD | S25-session-break-long | 4/5 | 0.04606345 | 0.0455331 | 0.04697464 | $100.00 | not fired (guard/duplicate) |
| 12-30 07:03 | SOL/USD | C-M15-three-inside-down | 3/5 | 59.897609 | 60.410976 | 59.127559 | $75.00 | not fired (guard/duplicate) |
| 12-30 07:03 | SOL/USD | C-H1-morning-star | 5/5 | 60.372391 | 58.929024 | 62.537441 | $125.00 | not fired (guard/duplicate) |
| 12-30 07:03 | SOL/USD | S25-session-break-long | 4/5 | 59.302391 | 58.715219 | 60.306909 | $100.00 | not fired (guard/duplicate) |
| 12-30 07:03 | SOL/USD | S13-ichimoku-long | 4/5 | 60.108586 | 59.352828 | 61.182591 | $100.00 | not fired (guard/duplicate) |

## Accuracy so far

40 graded outcomes (19 win / 19 loss / 2 scratch) · win rate 50% · avg +0.49R · sizing today: score 3 -> $75.00 · score 4 -> $100.00 · score 5 -> $125.00

_Risk per trade is this bot's own decision: it scales with the accuracy it has demonstrated on its own fills, bounded by `min_risk`/`max_risk`, then by `live_max_risk` on a live venue._

## This cycle: 3 new order(s), 10 symbols scanned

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
