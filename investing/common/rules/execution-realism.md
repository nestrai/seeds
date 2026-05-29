# Execution Realism

A strategy that prints in backtest dies in production when execution costs are honest. The gap between simulated PnL and live PnL has two distinct sources: the alpha estimate was wrong (a strategy problem), or the execution cost model was wrong (a system problem). They have different fixes. Confusing them retires good strategies and funds bad ones.

## Cost components

Three components compound on every trade:

- **Commissions.** Visible, easy to model. Use the broker's actual schedule, not a round number.
- **Spread.** Half the bid-ask, paid on entry and on exit. For a $50 stock with a $0.02 spread, that is 4 basis points per round trip. Sounds trivial. For a daily-rebalanced strategy that is roughly 1000 basis points of annualised drag.
- **Market impact.** Your own order moves the price against you before it fully fills. Negligible below 1% of average daily volume per order, measurable above.

A practitioner rule of thumb: if a strategy's expected return per trade is less than twice the estimated round-trip cost, it likely does not survive in production. This pushes toward strategies with larger per-trade alpha or lower trade frequency. Each has its own tradeoffs but the math is non-negotiable.

## Slippage measurement

Slippage is the difference between the signal price (what the strategy thought it could trade at) and the fill price (what it actually got). In backtest it is a fixed estimate, often 5 basis points. In production, measure it: log the signal price and the fill price for every trade and compare distributions.

If realised slippage consistently exceeds the backtest assumption, the strategy's profitability is systematically overstated. This is not a small effect. A strategy modelled at 5 bps slippage that actually pays 15 bps loses 10 bps per trade. At 200 trades per year, that is 20% of annual return.

## Limit orders, not market orders

Never use market orders in a systematic strategy. Always use limit orders at or slightly inside the spread, with a timeout and a fallback that steps the limit toward the market if the order ages past a threshold.

A limit resting at the midpoint between bid and ask often fills while capturing the spread rather than paying it. The downside is non-execution risk -- if the price moves away before you fill, the order does not execute. For strategies with timing tolerance this is a good trade. For strategies that need the fill, design the fallback ladder explicitly.

## Order size discipline

Keep single orders under 1% of average daily volume for the instrument. Above that, market impact becomes measurable and your own order moves the price against you. For larger positions, work the order over time (TWAP, VWAP, or simple time-slicing) rather than dumping at once.

If the position size required by the strategy exceeds 1% of daily volume per instrument, the strategy's capacity is lower than the backtest suggests. Capacity is the maximum AUM at which you can run the strategy without your own orders moving the market enough to destroy the edge.

## Diagnosing live vs backtest divergence

After a month of live trading, do the comparison at the trade level:

- For each live trade, what would the backtest have predicted at the same signal price?
- Where does the difference come from -- worse fills, higher slippage, missed entries, delayed exits?
- Is the gap primarily in execution (the implementation is leaking) or in alpha (the strategy is wrong)?

If the alpha estimate would have been right at backtest fill quality, the strategy is valid and the execution layer needs work. If the alpha estimate is wrong even at backtest fill quality, the strategy was overfit and should be retired. These have different fixes.

## Asynchronous data, synchronous backtest

A backtest operates on historical snapshots where every bar is fully formed at the bar's timestamp. A live system receives data asynchronously. The most common timing bug is look-ahead contamination at the bar boundary: the strategy buys when the 15-minute close crosses a moving average, and in production it samples the price at 14:59:55 while the bar closes at 15:00:00. The result is a trade the backtest never took, filled at a price the backtest assumed was unavailable.

Paper trading catches this. Run the live system against the live feed without real money, long enough to observe a full volatility regime. If paper-traded returns diverge from the backtest at the trade level, do not promote to live capital. The implementation is wrong or the backtest is wrong.

## Reconciliation

Reconcile broker positions against the system's internal model of positions, daily at minimum. If they diverge, halt trading until the divergence is explained. Phantom positions (system thinks it holds, broker disagrees) and ghost orders (system thinks it cancelled, broker still has it open) are how unmonitored systems destroy accounts.

A separate, simple reconciliation layer that reads broker positions directly through a different code path is the defence. If the reconciliation depends on the same database the strategy reads, a database failure takes out both.

## Software risk is real

An order goes to the wrong side. A fill double-counts in PnL. A timezone bug trades on stale data. A reconnection after a network drop leaves a phantom position. These failures are boring and account for a meaningful fraction of live trading losses in systematic systems.

Defence in depth: paper trade long enough that the live execution path produces PnL that tracks the simulation numerically, not just directionally. Unexplained numerical divergence is a bug. Build a kill switch independent of the main process. Build a position reconciliation layer that reads broker state through a separate connection. Implement idempotent order submission with client-assigned order IDs so a restart mid-order does not duplicate the fill.

The kill switch must be simpler and more reliable than the system it controls. If it depends on the same database the strategy reads, a database failure takes out both.

## Pre-trade and post-trade controls

Pre-trade controls are synchronous gates between signal and order submission: maximum position size per instrument, maximum total portfolio exposure, maximum order rate limit. If any gate fails, the order is rejected and an alert fires.

Post-trade controls are the daily reconciliation, the slippage measurement, the PnL attribution. Pre-trade prevents catastrophic mistakes; post-trade detects accumulating problems before they become catastrophic.

Neither is optional. Skipping pre-trade controls relies on the strategy never producing a malformed signal. Skipping post-trade controls relies on noticing problems by intuition. Both assumptions break.
