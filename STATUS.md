# Sentry — live status

_Written by the bot at the end of every cycle. Never edited by hand — if it disagrees with `journal.md`, the journal is right._

**2026-12-30 15:00 UTC** · venue `shadow-ledger(okx-no-key)` → shadow book (paper) · cash $-183,264.44 · equity $73,637.49

_Venue cost: 0.02 % maker / 0.05 % taker per side · **$1,055.57 paid on this book to date** · every graded R is net of it · live orders refused when the fee costs more than 0.25R of the trade's own risk_

## Orders resting on the book now (3)

| symbol | order | trigger | size | notional | risk | tape | to trigger | age |
|---|---|---|---|---|---|---|---|---|
| ADA/USD | buy_stop | 0.12607263 | 22950.6 | $2,893 | $75.00 | 0.1259 | +0.14% | 0 min |
| ETH/USD | buy_stop | 1585.27 | 5.66317 | $8,978 | $100.00 | 1585.27 | +0.00% | 0 min |
| ETH/USD | buy_stop | 1585.27 | 5.66317 | $8,978 | $100.00 | 1585.27 | +0.00% | 0 min |

_Entries expire after 6 h (`pending_ttl_h`): a breakout trigger from 6 hours ago is not the same trade, it is just an old order._

## Positions (3)

| symbol | qty | entry | mark | P&L | stop | target | R held |
|---|---|---|---|---|---|---|---|
| BTC/USD | 0.0148865 | 48624 | 49081.73 | $6.81 | 45265.244 | 49965.24 | +0.14R |
| DOGE/USD | 149786 | 0.0460368 | 0.04688 | $126.30 | 0.04570299 | 0.04653753 | +2.53R |
| SOL/USD | 13.6935 | 61.578792 | 60.44 | $-15.59 | 57.927416 | 63.202283 | -0.31R |

## Last 12 signals (2273 ever logged)

| time | symbol | skill | score | entry | stop | target | size | outcome |
|---|---|---|---|---|---|---|---|---|
| 12-30 15:00 | AVAX/USD | S22-rsi-bear-div | 4/5 | 5.5914297 | 5.6894259 | 5.4444354 | $100.00 | paper-graded (spot cannot short) |
| 12-30 15:00 | ADA/USD | S13-ichimoku-long | 3/5 | 0.12607263 | 0.12280474 | 0.12843193 | $75.00 | order placed |
| 12-30 15:00 | DOGE/USD | C-H1-tweezer-bottom | 3/5 | 0.04695112 | 0.04659719 | 0.04748201 | $75.00 | not fired (guard/duplicate) |
| 12-30 15:00 | DOGE/USD | S22-rsi-bear-div | 3/5 | 0.04652888 | 0.04733281 | 0.04532299 | $75.00 | not fired (guard/duplicate) |
| 12-30 15:00 | DOGE/USD | S13-ichimoku-long | 4/5 | 0.04693168 | 0.04624163 | 0.04777469 | $100.00 | not fired (guard/duplicate) |
| 12-30 15:00 | SOL/USD | C-H1-bull-engulfing | 3/5 | 60.471353 | 60.011618 | 61.160955 | $75.00 | not fired (guard/duplicate) |
| 12-30 15:00 | XRP/USD | C-M15-bear-harami | 4/5 | 0.750561 | 0.75994749 | 0.73648126 | $100.00 | paper-graded (spot cannot short) |
| 12-30 15:00 | XRP/USD | S22-rsi-bear-div | 4/5 | 0.750561 | 0.76174749 | 0.73378126 | $100.00 | paper-graded (spot cannot short) |
| 12-30 15:00 | ETH/USD | C-H1-tweezer-bottom | 4/5 | 1582.7412 | 1567.612 | 1605.4349 | $100.00 | order placed |
| 12-30 15:00 | ETH/USD | C-H1-bull-engulfing | 4/5 | 1582.7412 | 1567.612 | 1605.4349 | $100.00 | order placed |
| 12-30 15:00 | ETH/USD | S22-rsi-bear-div | 3/5 | 1572.6588 | 1602.258 | 1528.2601 | $75.00 | paper-graded (spot cannot short) |
| 12-30 15:00 | BTC/USD | S13-ichimoku-long | 4/5 | 49158.69 | 48208.07 | 49927.983 | $100.00 | not fired (guard/duplicate) |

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
