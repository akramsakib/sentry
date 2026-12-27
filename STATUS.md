# Sentry — live status

_Written by the bot at the end of every cycle. Never edited by hand — if it disagrees with `journal.md`, the journal is right._

**2026-12-27 19:23 UTC** · venue `shadow-ledger(okx-no-key)` → shadow book (paper) · cash $-133,907.76 · equity $78,402.98

_Venue cost: 0.02 % maker / 0.05 % taker per side · **$991.62 paid on this book to date** · every graded R is net of it · live orders refused when the fee costs more than 0.25R of the trade's own risk_

## Orders resting on the book now (1)

| symbol | order | trigger | size | notional | risk | tape | to trigger | age |
|---|---|---|---|---|---|---|---|---|
| ADA/USD | buy_stop | 0.1271185 | 65283 | $8,299 | $125.00 | 0.1263 | +0.65% | 0 min |

_Entries expire after 6 h (`pending_ttl_h`): a breakout trigger from 6 hours ago is not the same trade, it is just an old order._

## Positions (5)

| symbol | qty | entry | mark | P&L | stop | target | R held |
|---|---|---|---|---|---|---|---|
| BTC/USD | 0.0148865 | 48624 | 50253.95 | $24.26 | 45265.244 | 49965.24 | +0.49R |
| DOGE/USD | 272487 | 0.04863 | 0.04908 | $122.62 | 0.04826301 | 0.04900247 | +1.23R |
| ETH/USD | 5.49877 | 1546.7664 | 1609.35 | $344.13 | 1524.034 | 1580.8649 | +2.75R |
| SOL/USD | 13.6935 | 61.578792 | 61.18 | $-5.46 | 57.927416 | 63.202283 | -0.11R |
| XRP/USD | 11025.4 | 0.80666286 | 0.807 | $3.72 | 0.79759286 | 0.81454284 | +0.04R |

## Last 12 signals (2138 ever logged)

| time | symbol | skill | score | entry | stop | target | size | outcome |
|---|---|---|---|---|---|---|---|---|
| 12-27 19:23 | ADA/USD | C-H1-three-outside-up | 5/5 | 0.1271185 | 0.12520376 | 0.1299906 | $125.00 | order placed |
| 12-27 19:23 | DOGE/USD | C-H1-three-outside-up | 5/5 | 0.04925098 | 0.04833756 | 0.0506211 | $125.00 | not fired (guard/duplicate) |
| 12-27 19:23 | SOL/USD | C-M15-morning-star | 3/5 | 61.185797 | 60.855507 | 61.681233 | $75.00 | not fired (guard/duplicate) |
| 12-27 19:23 | SOL/USD | C-H1-three-outside-up | 5/5 | 61.235797 | 60.365507 | 62.541233 | $125.00 | not fired (guard/duplicate) |
| 12-27 19:23 | SOL/USD | C-H1-tweezer-bottom | 5/5 | 61.235797 | 60.365507 | 62.541233 | $125.00 | not fired (guard/duplicate) |
| 12-27 19:23 | SOL/USD | S13-ichimoku-long | 4/5 | 61.168696 | 60.147608 | 62.107542 | $100.00 | not fired (guard/duplicate) |
| 12-27 19:23 | SOL/USD | S11-dc20-long | 4/5 | 61.005797 | 60.685216 | 61.967542 | $100.00 | not fired (guard/duplicate) |
| 12-27 19:23 | XRP/USD | C-H1-three-outside-up | 5/5 | 0.80917991 | 0.79845023 | 0.82527441 | $125.00 | not fired (guard/duplicate) |
| 12-27 19:23 | XRP/USD | C-H1-bull-engulfing | 5/5 | 0.80917991 | 0.79845023 | 0.82527441 | $125.00 | not fired (guard/duplicate) |
| 12-27 19:23 | ETH/USD | C-H1-three-outside-up | 5/5 | 1619.4649 | 1590.2728 | 1663.2529 | $125.00 | not fired (guard/duplicate) |
| 12-27 19:23 | ETH/USD | C-H1-bull-engulfing | 5/5 | 1619.4649 | 1590.2728 | 1663.2529 | $125.00 | not fired (guard/duplicate) |
| 12-27 19:23 | ETH/USD | S11-dc20-long | 4/5 | 1606.2249 | 1597.5808 | 1632.157 | $100.00 | not fired (guard/duplicate) |

## Accuracy so far

37 graded outcomes (18 win / 17 loss / 2 scratch) · win rate 51% · avg +0.59R · sizing today: score 3 -> $75.00 · score 4 -> $100.00 · score 5 -> $125.00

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
