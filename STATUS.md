# Sentry — live status

_Written by the bot at the end of every cycle. Never edited by hand — if it disagrees with `journal.md`, the journal is right._

**2026-12-21 00:31 UTC** · venue `shadow-ledger(okx-no-key)` → shadow book (paper) · cash $-80,970.56 · equity $73,503.96

_Venue cost: 0.02 % maker / 0.05 % taker per side · **$837.70 paid on this book to date** · every graded R is net of it · live orders refused when the fee costs more than 0.25R of the trade's own risk_

## Orders resting on the book now (2)

| symbol | order | trigger | size | notional | risk | tape | to trigger | age |
|---|---|---|---|---|---|---|---|---|
| DOGE/USD | buy_stop | 0.04858 | 40035.7 | $1,945 | $75.00 | 0.04858 | +0.00% | 0 min |
| LINK/USD | buy_stop | 7.9419118 | 2371.96 | $18,838 | $77.65 | 7.844 | +1.25% | 192 min |

_Entries expire after 6 h (`pending_ttl_h`): a breakout trigger from 6 hours ago is not the same trade, it is just an old order._

## Positions (4)

| symbol | qty | entry | mark | P&L | stop | target | R held |
|---|---|---|---|---|---|---|---|
| ADA/USD | 10526.3 | 0.1347 | 0.13142 | $-34.53 | 0.1252 | 0.151 | -0.35R |
| ETH/USD | 0.752377 | 1412.2012 | 1532.12 | $90.22 | 1312.5171 | 1561.7273 | +1.20R |
| LTC/USD | 63.6943 | 41.1 | 43.287 | $139.30 | 39.53 | 43.01 | +1.39R |
| XRP/USD | 3921.2 | 0.78676746 | 0.7742 | $-49.28 | 0.76126507 | 0.80545612 | -0.49R |

## Last 12 signals (1770 ever logged)

| time | symbol | skill | score | entry | stop | target | size | outcome |
|---|---|---|---|---|---|---|---|---|
| 12-21 00:31 | AVAX/USD | C-M15-three-inside-down | 4/5 | 5.9447519 | 5.9891202 | 5.8781995 | $100.00 | paper-graded (spot cannot short) |
| 12-21 00:31 | AVAX/USD | C-M15-marubozu | 4/5 | 5.9447519 | 5.9891202 | 5.8781995 | $100.00 | paper-graded (spot cannot short) |
| 12-21 00:31 | AVAX/USD | S13-ichimoku-short | 3/5 | 5.9441279 | 6.0402443 | 5.8365421 | $75.00 | paper-graded (spot cannot short) |
| 12-21 00:31 | BCH/USD | S13-ichimoku-short | 4/5 | 182.1124 | 184.57019 | 178.04527 | $100.00 | paper-graded (spot cannot short) |
| 12-21 00:31 | ADA/USD | C-M15-three-outside-down | 4/5 | 0.13145965 | 0.13275087 | 0.12952284 | $100.00 | not fired (guard/duplicate) |
| 12-21 00:31 | ADA/USD | C-M15-marubozu | 4/5 | 0.13145965 | 0.13275087 | 0.12952284 | $100.00 | not fired (guard/duplicate) |
| 12-21 00:31 | ADA/USD | S13-ichimoku-short | 3/5 | 0.13138948 | 0.13322104 | 0.12851238 | $75.00 | not fired (guard/duplicate) |
| 12-21 00:31 | DOGE/USD | C-M15-three-inside-down | 5/5 | 0.04855115 | 0.04900712 | 0.04786721 | $125.00 | paper-graded (spot cannot short) |
| 12-21 00:31 | DOGE/USD | C-M15-tweezer-top | 5/5 | 0.04855115 | 0.04900712 | 0.04786721 | $125.00 | paper-graded (spot cannot short) |
| 12-21 00:31 | DOGE/USD | S21-pivot-R1-long | 3/5 | 0.04820218 | 0.04670667 | 0.05101667 | $75.00 | order placed |
| 12-21 00:31 | DOGE/USD | S13-ichimoku-short | 3/5 | 0.04849173 | 0.04973154 | 0.04728538 | $75.00 | paper-graded (spot cannot short) |
| 12-21 00:31 | DOGE/USD | S11-dc20-short | 3/5 | 0.04845115 | 0.04886308 | 0.04721538 | $75.00 | paper-graded (spot cannot short) |

## Accuracy so far

29 graded outcomes (13 win / 14 loss / 2 scratch) · win rate 48% · avg -0.10R · sizing today: score 3 -> $75.00 · score 4 -> $100.00 · score 5 -> $125.00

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
