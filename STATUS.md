# Sentry — live status

_Written by the bot at the end of every cycle. Never edited by hand — if it disagrees with `journal.md`, the journal is right._

**2026-12-21 15:38 UTC** · venue `shadow-ledger(okx-no-key)` → shadow book (paper) · cash $-53,707.43 · equity $69,604.10

_Venue cost: 0.02 % maker / 0.05 % taker per side · **$851.34 paid on this book to date** · every graded R is net of it · live orders refused when the fee costs more than 0.25R of the trade's own risk_

## Orders resting on the book now (4)

| symbol | order | trigger | size | notional | risk | tape | to trigger | age |
|---|---|---|---|---|---|---|---|---|
| BTC/USD | buy_stop | 45207.001 | 0.184025 | $8,319 | $75.00 | 45012 | +0.43% | 0 min |
| BTC/USD | buy_stop | 45207.001 | 0.184025 | $8,319 | $75.00 | 45012 | +0.43% | 0 min |
| DOGE/USD | buy_stop | 0.04800701 | 215276 | $10,335 | $100.00 | 0.04767 | +0.71% | 0 min |
| DOGE/USD | buy_stop | 0.04800701 | 215276 | $10,335 | $100.00 | 0.04767 | +0.71% | 0 min |

_Entries expire after 6 h (`pending_ttl_h`): a breakout trigger from 6 hours ago is not the same trade, it is just an old order._

## Positions (2)

| symbol | qty | entry | mark | P&L | stop | target | R held |
|---|---|---|---|---|---|---|---|
| ADA/USD | 10526.3 | 0.1347 | 0.12606 | $-90.95 | 0.1252 | 0.151 | -0.91R |
| ETH/USD | 0.752377 | 1412.2012 | 1477.01 | $48.76 | 1312.5171 | 1561.7273 | +0.65R |

## Last 12 signals (1794 ever logged)

| time | symbol | skill | score | entry | stop | target | size | outcome |
|---|---|---|---|---|---|---|---|---|
| 12-21 15:38 | BCH/USD | C-M15-bear-harami | 3/5 | 173.0929 | 174.52274 | 170.94815 | $75.00 | paper-graded (spot cannot short) |
| 12-21 15:38 | BCH/USD | S11-dc55-short | 4/5 | 173.4529 | 174.69258 | 169.73388 | $100.00 | paper-graded (spot cannot short) |
| 12-21 15:38 | BCH/USD | S11-dc20-short | 4/5 | 173.4529 | 174.69258 | 169.73388 | $100.00 | paper-graded (spot cannot short) |
| 12-21 15:38 | LTC/USD | S13-ichimoku-short | 3/5 | 41.563742 | 42.927515 | 40.658223 | $75.00 | paper-graded (spot cannot short) |
| 12-21 15:38 | ADA/USD | S22-rsi-bull-div | 4/5 | 0.1266249 | 0.12598775 | 0.12758062 | $100.00 | not fired (guard/duplicate) |
| 12-21 15:38 | DOGE/USD | C-H1-bull-harami | 4/5 | 0.04800701 | 0.04754249 | 0.04870378 | $100.00 | order placed |
| 12-21 15:38 | DOGE/USD | C-H1-tweezer-bottom | 4/5 | 0.04800701 | 0.04754249 | 0.04870378 | $100.00 | order placed |
| 12-21 15:38 | DOGE/USD | S2-breakdown-short | 4/5 | 0.04747249 | 0.04881751 | 0.04545495 | $100.00 | paper-graded (spot cannot short) |
| 12-21 15:38 | XRP/USD | S11-dc55-short | 4/5 | 0.75387671 | 0.75823973 | 0.74078765 | $100.00 | paper-graded (spot cannot short) |
| 12-21 15:38 | ETH/USD | C-H1-bull-harami | 4/5 | 1494.7739 | 1474.5552 | 1525.1021 | $100.00 | not fired (guard/duplicate) |
| 12-21 15:38 | ETH/USD | S23-spring-long | 4/5 | 1494.7739 | 1474.5552 | 1525.4501 | $100.00 | not fired (guard/duplicate) |
| 12-21 15:38 | BTC/USD | C-H1-three-outside-up | 3/5 | 45207.001 | 44799.448 | 45818.33 | $75.00 | order placed |

## Accuracy so far

31 graded outcomes (14 win / 15 loss / 2 scratch) · win rate 48% · avg -0.09R · sizing today: score 3 -> $75.00 · score 4 -> $100.00 · score 5 -> $125.00

_Risk per trade is this bot's own decision: it scales with the accuracy it has demonstrated on its own fills, bounded by `min_risk`/`max_risk`, then by `live_max_risk` on a live venue._

## This cycle: 4 new order(s), 10 symbols scanned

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
