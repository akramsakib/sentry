# Sentry — live status

_Written by the bot at the end of every cycle. Never edited by hand — if it disagrees with `journal.md`, the journal is right._

**2027-01-02 05:55 UTC** · venue `shadow-ledger(okx-no-key)` → shadow book (paper) · cash $-189,543.08 · equity $59,246.12

_Venue cost: 0.02 % maker / 0.05 % taker per side · **$1,130.89 paid on this book to date** · every graded R is net of it · live orders refused when the fee costs more than 0.25R of the trade's own risk_

## Orders resting on the book now (3)

| symbol | order | trigger | size | notional | risk | tape | to trigger | age |
|---|---|---|---|---|---|---|---|---|
| ADA/USD | buy_limit | 0.1191 | 46657.5 | $5,557 | $75.00 | 0.1189 | +0.17% | 0 min |
| LINK/USD | buy_limit | 7.106 | 892.005 | $6,339 | $75.00 | 7.08 | +0.37% | 0 min |
| XRP/USD | buy_stop | 0.73183243 | 8914.23 | $6,524 | $75.00 | 0.7172 | +2.04% | 354 min |

_Entries expire after 6 h (`pending_ttl_h`): a breakout trigger from 6 hours ago is not the same trade, it is just an old order._

## Positions (3)

| symbol | qty | entry | mark | P&L | stop | target | R held |
|---|---|---|---|---|---|---|---|
| BTC/USD | 0.0148865 | 48624 | 46903.34 | $-25.61 | 45265.244 | 49965.24 | -0.51R |
| ETH/USD | 3.22096 | 1585.48 | 1525.81 | $-192.19 | 1554.4333 | 1623.6833 | -1.92R |
| SOL/USD | 13.6935 | 61.578792 | 57.44 | $-56.67 | 57.927416 | 63.202283 | -1.13R |

## Last 12 signals (2494 ever logged)

| time | symbol | skill | score | entry | stop | target | size | outcome |
|---|---|---|---|---|---|---|---|---|
| 01-02 05:55 | AVAX/USD | C-M15-tweezer-top | 5/5 | 5.2641624 | 5.347594 | 5.1390151 | $125.00 | paper-graded (spot cannot short) |
| 01-02 05:55 | AVAX/USD | S13-ichimoku-short | 4/5 | 5.3162436 | 5.5110127 | 5.1965732 | $100.00 | paper-graded (spot cannot short) |
| 01-02 05:55 | BCH/USD | C-M15-three-outside-down | 4/5 | 175.21741 | 177.62646 | 171.60384 | $100.00 | paper-graded (spot cannot short) |
| 01-02 05:55 | BCH/USD | C-M15-tweezer-top | 4/5 | 175.21741 | 177.62646 | 171.60384 | $100.00 | paper-graded (spot cannot short) |
| 01-02 05:55 | BCH/USD | C-M15-bear-engulfing | 4/5 | 175.21741 | 177.62646 | 171.60384 | $100.00 | paper-graded (spot cannot short) |
| 01-02 05:55 | BCH/USD | S13-ichimoku-short | 3/5 | 176.31612 | 181.81776 | 172.57312 | $75.00 | paper-graded (spot cannot short) |
| 01-02 05:55 | LTC/USD | C-M15-three-outside-down | 5/5 | 37.85889 | 38.742775 | 36.533062 | $125.00 | paper-graded (spot cannot short) |
| 01-02 05:55 | LTC/USD | S13-ichimoku-short | 4/5 | 38.278335 | 39.72333 | 37.435577 | $100.00 | paper-graded (spot cannot short) |
| 01-02 05:55 | LINK/USD | C-M15-three-outside-down | 5/5 | 7.040592 | 7.15102 | 6.8749499 | $125.00 | paper-graded (spot cannot short) |
| 01-02 05:55 | LINK/USD | C-M15-tweezer-top | 5/5 | 7.040592 | 7.15102 | 6.8749499 | $125.00 | paper-graded (spot cannot short) |
| 01-02 05:55 | LINK/USD | C-H1-tweezer-top | 4/5 | 7.138592 | 7.22002 | 7.0164499 | $100.00 | paper-graded (spot cannot short) |
| 01-02 05:55 | LINK/USD | C-H1-bear-engulfing | 4/5 | 7.138592 | 7.22002 | 7.0164499 | $100.00 | paper-graded (spot cannot short) |

## Accuracy so far

43 graded outcomes (21 win / 20 loss / 2 scratch) · win rate 51% · avg +0.50R · sizing today: score 3 -> $75.00 · score 4 -> $100.00 · score 5 -> $125.00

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
