# Sentry — live status

_Written by the bot at the end of every cycle. Never edited by hand — if it disagrees with `journal.md`, the journal is right._

**2026-12-02 09:30 UTC** · venue `shadow-ledger(okx-no-key)` → shadow book (paper) · cash $-108,588.46 · equity $97,793.85

_Venue cost: 0.02 % maker / 0.05 % taker per side · **$500.25 paid on this book to date** · every graded R is net of it · live orders refused when the fee costs more than 0.25R of the trade's own risk_

## Orders resting on the book now (4)

| symbol | order | trigger | size | notional | risk | tape | to trigger | age |
|---|---|---|---|---|---|---|---|---|
| BTC/USD | buy_stop | 60259.278 | 0.136654 | $8,235 | $100.00 | 59816.6 | +0.74% | 0 min |
| DOGE/USD | buy_limit | 0.05935 | 153830 | $9,130 | $100.00 | 0.05935 | +0.00% | 0 min |
| DOGE/USD | buy_stop | 0.05943126 | 134448 | $7,990 | $100.00 | 0.05935 | +0.14% | 0 min |
| ETH/USD | buy_stop | 1682.3778 | 4.00043 | $6,730 | $100.00 | 1672.82 | +0.57% | 0 min |

_Entries expire after 6 h (`pending_ttl_h`): a breakout trigger from 6 hours ago is not the same trade, it is just an old order._

## Positions (2)

| symbol | qty | entry | mark | P&L | stop | target | R held |
|---|---|---|---|---|---|---|---|
| SOL/USD | 89.9789 | 70.29 | 72.52 | $200.65 | 69.188628 | 71.689215 | +2.01R |
| XRP/USD | 5578.33 | 0.9326 | 0.9421 | $52.99 | 0.92035512 | 0.95060611 | +0.71R |

## Last 12 signals (1043 ever logged)

| time | symbol | skill | score | entry | stop | target | size | outcome |
|---|---|---|---|---|---|---|---|---|
| 12-02 09:30 | AVAX/USD | S13-ichimoku-short | 4/5 | 6.4764907 | 6.5695185 | 6.3601976 | $100.00 | paper-graded (spot cannot short) |
| 12-02 09:30 | AVAX/USD | S1-pullback-short | 3/5 | 6.5154591 | 6.5301821 | 6.4933746 | $75.00 | paper-graded (spot cannot short) |
| 12-02 09:30 | LTC/USD | S13-ichimoku-short | 3/5 | 42.472875 | 43.234251 | 41.692163 | $75.00 | paper-graded (spot cannot short) |
| 12-02 09:30 | DOGE/USD | S13-ichimoku-long | 4/5 | 0.05943126 | 0.05868748 | 0.06054179 | $100.00 | order placed |
| 12-02 09:30 | DOGE/USD | S18-rsi2-long | 4/5 | 0.05935 | 0.05869993 | 0.06016258 | $100.00 | order placed |
| 12-02 09:30 | SOL/USD | C-H1-morning-star | 5/5 | 72.924176 | 72.089561 | 74.176098 | $125.00 | not fired (guard/duplicate) |
| 12-02 09:30 | ETH/USD | C-H1-bull-engulfing | 4/5 | 1682.3778 | 1657.3805 | 1719.8738 | $100.00 | order placed |
| 12-02 09:30 | BTC/USD | C-H1-morning-star | 4/5 | 60259.278 | 59527.504 | 61356.939 | $100.00 | order placed |
| 12-01 11:46 | AVAX/USD | C-H1-shooting-star | 4/5 | 6.6145743 | 6.6890642 | 6.5028394 | $100.00 | paper-graded (spot cannot short) |
| 12-01 11:46 | BCH/USD | S23-upthrust-short | 3/5 | 215.02797 | 218.07009 | 210.3726 | $75.00 | paper-graded (spot cannot short) |
| 12-01 11:46 | LTC/USD | C-H1-gravestone | 3/5 | 43.420533 | 43.878667 | 42.733331 | $75.00 | paper-graded (spot cannot short) |
| 12-01 11:46 | ADA/USD | C-M15-evening-star | 5/5 | 0.15124113 | 0.15229717 | 0.14965708 | $125.00 | paper-graded (spot cannot short) |

## Accuracy so far

18 graded outcomes (5 win / 12 loss / 1 scratch) · win rate 29% · avg -0.66R · sizing today: score 3 -> $75.00 · score 4 -> $100.00 · score 5 -> $125.00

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
