# Sentry — live status

_Written by the bot at the end of every cycle. Never edited by hand — if it disagrees with `journal.md`, the journal is right._

**2026-12-11 01:28 UTC** · venue `shadow-ledger(okx-no-key)` → shadow book (paper) · cash $-111,316.45 · equity $60,912.82

_Venue cost: 0.02 % maker / 0.05 % taker per side · **$606.56 paid on this book to date** · every graded R is net of it · live orders refused when the fee costs more than 0.25R of the trade's own risk_

## Orders resting on the book now (4)

| symbol | order | trigger | size | notional | risk | tape | to trigger | age |
|---|---|---|---|---|---|---|---|---|
| SOL/USD | buy_stop | 58.43 | 74.8034 | $4,371 | $75.00 | 58.56 | -0.22% | 0 min |
| SOL/USD | buy_stop | 58.723051 | 100.579 | $5,906 | $75.00 | 58.56 | +0.28% | 0 min |
| XRP/USD | buy_stop | 0.78427082 | 7247.88 | $5,684 | $75.00 | 0.7846 | -0.04% | 0 min |
| XRP/USD | buy_stop | 0.78587082 | 8672.67 | $6,816 | $75.00 | 0.7846 | +0.16% | 0 min |

_Entries expire after 6 h (`pending_ttl_h`): a breakout trigger from 6 hours ago is not the same trade, it is just an old order._

## Positions (2)

| symbol | qty | entry | mark | P&L | stop | target | R held |
|---|---|---|---|---|---|---|---|
| BTC/USD | 0.0544657 | 44523.44 | 47178.03 | $144.58 | 43432.588 | 50228.672 | +1.93R |
| ETH/USD | 0.752377 | 1412.2012 | 1456.42 | $33.27 | 1312.5171 | 1561.7273 | +0.44R |

## Last 12 signals (1314 ever logged)

| time | symbol | skill | score | entry | stop | target | size | outcome |
|---|---|---|---|---|---|---|---|---|
| 12-11 01:28 | AVAX/USD | S13-ichimoku-short | 4/5 | 5.6327285 | 5.693043 | 5.4923513 | $100.00 | paper-graded (spot cannot short) |
| 12-11 01:28 | BCH/USD | S13-ichimoku-short | 4/5 | 182.52958 | 184.66583 | 178.28723 | $100.00 | paper-graded (spot cannot short) |
| 12-11 01:28 | BCH/USD | S1-pullback-short | 4/5 | 183.69561 | 185.16736 | 181.48797 | $100.00 | paper-graded (spot cannot short) |
| 12-11 01:28 | LINK/USD | S13-ichimoku-short | 4/5 | 7.2348176 | 7.3968647 | 7.0546587 | $100.00 | paper-graded (spot cannot short) |
| 12-11 01:28 | LINK/USD | S11-dc20-short | 4/5 | 7.1802118 | 7.2417295 | 6.9956587 | $100.00 | paper-graded (spot cannot short) |
| 12-11 01:28 | ADA/USD | S13-ichimoku-short | 4/5 | 0.1245852 | 0.1276796 | 0.12164963 | $100.00 | paper-graded (spot cannot short) |
| 12-11 01:28 | DOGE/USD | S21-pivot-S1-short | 4/5 | 0.04734122 | 0.04848 | 0.04524 | $100.00 | paper-graded (spot cannot short) |
| 12-11 01:28 | DOGE/USD | S13-ichimoku-short | 4/5 | 0.04728183 | 0.04825134 | 0.04607684 | $100.00 | paper-graded (spot cannot short) |
| 12-11 01:28 | SOL/USD | C-M15-marubozu | 3/5 | 58.723051 | 57.977372 | 59.841571 | $75.00 | order placed |
| 12-11 01:28 | SOL/USD | S23-spring-long | 3/5 | 58.283051 | 57.427372 | 59.579087 | $75.00 | order placed |
| 12-11 01:28 | SOL/USD | S13-ichimoku-short | 4/5 | 58.320423 | 60.279154 | 56.822872 | $100.00 | paper-graded (spot cannot short) |
| 12-11 01:28 | XRP/USD | C-M15-marubozu | 3/5 | 0.78587082 | 0.77722296 | 0.7988426 | $75.00 | order placed |

## Accuracy so far

22 graded outcomes (8 win / 13 loss / 1 scratch) · win rate 38% · avg -0.86R · sizing today: score 3 -> $75.00 · score 4 -> $100.00 · score 5 -> $125.00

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
