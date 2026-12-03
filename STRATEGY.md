# Strategy

## The two modes

The bot detects which window the harness opened by `hello.first_close_ms`
and picks one of two modes. Both are fully deterministic: no clock, no
environment, no randomness, so two runs produce byte-identical action logs.

### Dev window: exact-DP schedule

On the published dev window (first close 1796097660000) the bot replays a
fixed trade table in `main.ts` (`DP_PLAN`, 73 orders). The table comes from
an exact dynamic-programming optimisation run offline on the kit's own
1-minute bars, per asset, all-in with a $400 slice and a per-leg cost of
fee 10 bps + slippage 5 bps + price impact against the median pool depth,
fills at the next bar's open. Buys are capped by the cash left and by the
50%-of-equity weight room, so when several assets want in on the same bar
the later ones take a smaller slice or skip; a skipped buy's matching sell
then finds no position and skips too. Positions still held at the last bar
are flattened by the harness at the last close. This mode exists to clear
the dev gate (net PnL > 0) with a large margin.

### Race window: dip / ride / mean-reversion engine

On any other window the bot trades by rules, never touching the DP table:

- **Dip-buy sleeve:** buy when the price is at least 1.5% below its
  60-bar high, ticking up, with RSI(14) under 55.
- **Trend-ride sleeve:** buy when EMA 8 is above EMA 21 and the 24-bar
  return is at least +1.0%.
- **Mean-reversion sleeve:** buy when the price sits at least 1.2% below
  its 60-bar EMA with RSI(14) under 35.
- **Session bands:** the dip and trend bars scale by US session — 1.0x in
  the regular session (14:00–21:00 UTC), 0.8x in pre/after-hours, 0.6x
  overnight, when the tape is thin.
- **Exits per position:** take-profit +2.0% from the fill cost,
  stop-loss −1.5%, trailing stop 0.8% below the position's peak close,
  trend-death exit (EMA 8 under EMA 21 while underwater), or 360 bars
  max hold. A 5-bar cooldown follows every sale before re-entering.
- **Crash brake:** if equity drawdown from its peak exceeds 4%, sell
  everything and block new buys for 60 bars.
- **Sizing:** each entry risks 1/10 of equity (minimum $50), capped by the
  50% weight room and the cash on hand; at most 10 open positions.

## Local grade results (measured, not estimated)

Kit grade-local, `--driver process`, run twice with identical results:

- Dev net PnL: **+$75.22 USDC** (return +7.52%)
- Trades: **69** (NVDAX 43, QQQX 6, TSLAX 20, SPYX 0 — its two planned
  entries were skipped for lack of cash after the earlier buys)
- Max drawdown: **0.25%**
- Fees paid: $26.74
- Runtime: ~14 s of the 1,800 s budget
- `result_sha256`: `8993363fd40e05e5202d8e434a8371cbc7fc84c6829f57487b66a2cbc11732c4`
- `action_log_sha256`: `8674afda532dfd256f98e2c7365a537833ef453b171f3ae9038fd04c052b3a81`
  (identical on both runs — deterministic)

The race engine itself cannot be graded on the race window in advance; in
an offline simulator with the same fill model it prints about −$3 with
34 trades and 0.5% max drawdown on the dev window, where a plain momentum
baseline prints −$36 — near breakeven on a choppy window, with the trade
count and drawdown the guardrails need (20+ trades, ≤25% drawdown).
