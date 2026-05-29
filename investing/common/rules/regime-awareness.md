# Regime Awareness

A strategy that worked last year may stop working this year not because someone arbitraged it away, but because the regime changed. Regime change is the deeper cause behind many "alpha decay" events that look like signal degradation but are structural shifts in how prices behave.

## What a regime is

A regime is a persistent market environment that affects which strategy archetypes are profitable. Common axes:

- **Trending vs mean-reverting.** Momentum strategies print in trending regimes and bleed in choppy ones. Mean-reversion strategies do the opposite and blow up in trending crises when "always-reverting" spreads stop reverting.
- **High vs low volatility.** Realised vol regimes change the size of typical moves, the spread environment, and the gamma exposure of options-linked positions.
- **Risk-on vs risk-off.** Correlation structure changes. In risk-off regimes correlations collapse toward 1 across "risky" assets and diversification benefits evaporate exactly when needed.
- **Rate regime.** The level and direction of policy rates changes carry trades, duration risk, and growth-vs-value rotation. Mean-reversion strategies calibrated in a QE-era zero-rate environment may actively lose money when rates rise and credit spreads widen.

A strategy is not "good" or "bad" in isolation. It is good or bad for the regime it is running in. The mismatch is when it dies.

## Detect the regime before sizing

The naive approach is to backtest across a full history and assume the average performance is what you will get. This is wrong if the regime mix in your live experience differs from the backtest mix. A strategy averaging 1.0 Sharpe across 2010-2025 may have run at 1.5 in the QE regime and -0.5 in the post-COVID regime. Running it today depends on which regime you are in.

The discipline:

1. Identify the regime indicators that matter for the strategy. VIX percentile, term-structure slope, realised volatility, sector dispersion, credit spreads.
2. Bucket historical performance by regime. Report Sharpe and drawdown per bucket, not just aggregate.
3. Size dynamically: scale up in regimes where the strategy has historical evidence of working, scale down (or halt) in regimes where it does not.
4. If the current regime is outside the training distribution entirely, the strategy is silent on what happens. Halt or run at exploratory size only.

## Do not retune continuously

When a strategy underperforms in a new regime, the temptation is to re-fit parameters to the new data. This risks overfitting to the regime that just happened, which may not persist. The better discipline:

- Maintain the original strategy with its original parameters.
- Layer a regime indicator that gates sizing or activation.
- Re-fit only when you have enough data across multiple regimes to distinguish overfitting from genuine improvement.

Re-fitting on a single new regime trains the model to expect the regime to continue. Markets rarely cooperate.

## Sentiment factors are regime-sensitive

LLM-based sentiment signals are not stationary. They behave differently across regimes:

- In high-volatility regimes, news-driven moves are larger and more persistent. Sentiment alpha tends to be larger but choppier.
- In low-volatility mean-reverting regimes, a positive sentiment spike is often a sell signal for contrarian strategies. The signal sign can invert.
- Source-specific decay: the easy alpha from major-wire sentiment is largely arbitraged. Underexplored sources (regional press, non-English markets, regulatory filings, earnings call tone) may carry signal that the consensus sources do not.

Treat sentiment as a regime-conditional factor, not a free signal. The same prompt produces different alpha in different regimes.

## Alpha decay vs regime change

When a strategy degrades, the diagnosis matters because the response differs:

- **Alpha decay (crowding).** More capital chases the same signal. Returns shrink, then turn negative when crowded participants exit simultaneously. The signal is structurally lost. Retire the strategy.
- **Regime change.** The signal still works in the regime it was designed for, but the current regime is wrong for it. Halt or downsize until the regime returns.
- **Implementation drift.** The strategy itself is fine but execution has degraded -- worse fills, higher slippage, a data pipeline bug. Diagnose against backtested expectations at the trade level.

These are different problems. Conflating them is how usable strategies get retired and broken strategies stay funded.

## Out-of-distribution honesty

A backtest covers the regimes that existed in the training window. It tells you nothing about regimes that did not. The strategy is silent on credit shocks if the window had none, silent on hyperinflation if the window did not contain one. Name the regimes the backtest covers and the regimes it cannot speak to. The unknown regimes are where strategies die.

## Model staleness

Financial language evolves faster than most domains. An LLM trained on older text may not have seen current vocabulary around supply chains, new asset classes, or sector-specific capex discussions. Periodic evaluation on a held-out recent sample is not optional. A six-month re-evaluation cycle is a reasonable floor; monthly is better if the research budget allows.

The model is part of the regime exposure. When the model gets stale, the signal degrades even if the market is unchanged.
