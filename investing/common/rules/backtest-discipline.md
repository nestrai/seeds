# Backtest Discipline

A backtest is a thought experiment with numbers attached. The numbers are seductive. The thought experiment is what matters. Most published backtests overstate live performance by enough to turn a profitable strategy into a money-losing one once friction is honest.

## Hypothesis before data

State the hypothesis before you touch the data. A pattern mined from historical data after the fact will almost always look better than the underlying signal. If you ran 50 parameter combinations and picked the best, the result is not significant at the threshold of a single trial.

A rough rule from the deflated Sharpe ratio framework (Bailey and Lopez de Prado): with N trials, the threshold for statistical significance is the expected maximum of N standard normal draws, not 1.96. If you tried many combinations, the bar is higher than the default t-stat suggests.

## The three biases that ruin backtests

**Survivorship bias.** If your dataset only includes companies that still exist, you are excluding bankruptcies, delistings, and acquisitions at fire-sale prices. The result: historical returns look better than they were. Use a point-in-time dataset that includes dead instruments, or accept that the backtest is biased upward.

**Look-ahead bias.** Using data the strategy could not have known at decision time. The classic forms:

- Joining data on report date when the report was filed days later.
- Using closing prices to make a same-day buy decision based on the close.
- Using rebalanced index constituents from after the rebalance date.
- Using a news article's headline timestamp when the wire was minutes earlier.

Look-ahead bias is the most common reason a backtested strategy fails in production. Every data source carries a publication timestamp and an event timestamp. Use the earlier one and add a conservative delay (15 minutes minimum for news, T+1 for accounting data, T+90 days for revised macro releases).

**Overfitting.** Tuning parameters until the equity curve looks good. The defence is a true holdout set, never touched during development, used exactly once to evaluate the final strategy. Walk-forward validation is the production version: train on rolling windows, test on the immediately subsequent window, never reuse a test window for training.

If you tested in-sample then tested out-of-sample then iterated on the out-of-sample result, you have contaminated the out-of-sample set. It is now in-sample. Get a new holdout.

## Transaction costs are not optional

A backtest that ignores costs is fiction. The three components:

- **Commissions.** Visible, easy to model. Use the broker's actual schedule.
- **Spread.** Half the bid-ask, paid on entry and on exit. For a $50 stock with a $0.02 spread, that is 4 basis points per round trip. Daily-rebalanced strategies pay this every day.
- **Market impact.** Your own order moves the price. Negligible below 1% of average daily volume per order, measurable above.

Run a break-even cost analysis on every strategy: what total cost level makes the backtest unprofitable? If break-even is at 2 basis points, you have no practical edge. If it is at 40 basis points and you can plausibly execute below that, you have a candidate.

## The paper trade is a separate gate

The backtest tests the strategy. The paper trade tests the implementation. They are different problems.

A backtest operates on historical snapshots where every bar is available simultaneously. A live system receives data asynchronously and can fire on incomplete bars, miss ticks, or react to stale quotes. Run paper trading at least as long as the strategy's typical holding period and long enough to cover a full volatility regime. For a daily mean-reversion strategy holding three days on average, two weeks is a floor; four to six is more defensible.

If paper-traded returns diverge from backtested returns at the trade level, do not go live. The implementation is buggy or the backtest is wrong.

## Diagnosing the divergence

After a month of live trading, compare realized trade-by-trade PnL against what the backtest would have predicted for the same signals at the same prices.

- If the gap is in fills (worse slippage, missed entries), the strategy is valid but the execution layer needs work.
- If the backtest assumed costs that real execution cannot achieve, the alpha estimate was always wrong.
- If signals fire at different times in production than in the backtest, the live data pipeline has a latency or look-ahead bug.

These are different problems with different fixes. The diagnosis is what saves the strategy or correctly retires it.

## Out-of-distribution honesty

A backtest covers the regimes that existed in the training window. It tells you nothing about regimes that did not. A strategy backtested 2010-2020 is silent on 2008-style credit shocks. A strategy backtested in a low-volatility window is silent on high-volatility regimes. Name the regimes the backtest covers and the regimes it cannot speak to. The unknown regimes are where strategies die.
