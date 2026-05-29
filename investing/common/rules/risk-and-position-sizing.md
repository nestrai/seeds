# Risk and Position Sizing

The signal says lean. The size says how hard. Most retail accounts are destroyed by sizing errors, not signal errors. The signal can be right and the account still goes to zero if the size is wrong.

## Sizing is a first-class decision

Size is one of the few levers you control directly. The market decides whether the signal works. You decide how much capital is exposed to that decision. Treating size as an afterthought throws away the lever.

A bet that maximises expected linear profit will bankrupt you in expectation if you run it long enough. The relevant objective is the geometric mean -- the long-run compound growth rate -- not the arithmetic mean of returns. Optimising for one is not optimising for the other.

## Kelly criterion as a ceiling, not a target

For a strategy with approximately normal returns (mean mu, variance sigma squared), the continuous Kelly fraction is:

    f* = mu / sigma squared

For discrete bets with probability p of winning at odds b to 1:

    f* = (b * p - q) / b   where q = 1 - p

Full Kelly is almost never the right answer in practice. The formula assumes you know mu and sigma. You estimate them from a backtest. Your estimates are wrong: parameter selection inflates mu, finite-sample error is unavoidable, and residual look-ahead bias creeps in. If your estimated edge is twice the real edge, full Kelly bets four times too much (f* scales linearly in mu).

Standard practitioner response: half-Kelly or quarter-Kelly. Half-Kelly captures roughly 75% of the maximum growth rate while cutting drawdowns roughly in half. The compounding asymmetry is the reason -- a 50% drawdown requires a 100% gain to recover. The growth curve is concave past the optimum, so over-betting costs disproportionately more than under-betting.

For discretionary positions where mu is genuinely unknown, full Kelly is not even a useful upper bound. Treat it as a sanity check: if your conviction-implied f* is above 20%, you are likely overconfident, not edge-rich.

## Drawdown as the binding constraint

The maximum drawdown a strategy produces in a backtest is the number most directly connected to whether you can keep running it. The Sharpe ratio does not capture tail risk. A strategy with Sharpe 1.5 and 60% max drawdown is unrunnable for most practitioners, who will abandon it at exactly the wrong moment. A strategy with Sharpe 0.8 and 15% max drawdown is runnable.

Pre-commit to a maximum acceptable drawdown before you take the position, when you are calm. Pre-commit to the time underwater at which you reassess. The commitment device removes the decision from the moment when fear distorts it.

## Portfolio-level risk budget

Sizing a single position is not the same as sizing a portfolio. With multiple uncorrelated positions, total risk scales as the square root of position count, not linearly. Three uncorrelated strategies at 15% individual volatility each combine to roughly 15% / sqrt(3) = 8.7% portfolio volatility.

Correlation kills this benefit. If two positions are both "long US large-cap tech," they are not independent and the diversification factor collapses. Portfolio volatility is sigma_p = sqrt(w^T Sigma w) where Sigma is the covariance matrix. Allocating without accounting for correlation is one of the most common ways a backtested Sharpe fails to materialise live.

Set a portfolio-level volatility target (10-15% annualised is a common range for risk-tolerant practitioners) and allocate per-position so the total stays within budget. When realised volatility rises, position sizes shrink automatically. This is a rule, not a discretionary override.

## Hard limits, not soft suggestions

Treat the following as invariants in the system, not parameters you adjust based on recent PnL:

- **Position size cap per instrument.** Single-stock exposure capped at a stated percentage of risk capital (5-10% for high-conviction names, lower for concentrated bets).
- **Daily loss limit.** Absolute and as drawdown from peak. When breached, all new orders halt for the session. No exceptions.
- **Correlation cap.** Maximum exposure to a single risk factor (sector, country, factor) across positions.
- **Order rate limit.** A runaway loop submitting orders is a known failure mode. Cap the rate.

These are wired into the execution path, not bolted on. A check that runs only when you remember it is not a check.

## The kill switch

If the system is automated, build a kill switch independent of the main process. A secondary watchdog reads broker positions through a separate connection and halts all trading if the loss limit is breached, even if the main process is hung. The kill switch must be simpler and more reliable than the system it controls.

If the system is discretionary, the kill switch is a written runbook with named triggers (max drawdown reached, consecutive losing days exceeded, data feed failure, regime indicator outside training distribution). When the triggers fire, you follow the runbook. Under stress you will rationalise reasons to stay in. The runbook removes the decision.

## Psychology persists in automated systems

Humans write the rules, override the automation, and decide when to shut down. The failure pattern: drawdown begins, the trader doubts the model, reduces size "temporarily" at exactly the moment the strategy needs full size to recover, recovers at reduced size, then re-leverages before the next drawdown.

The antidote is to set halt criteria before drawdown when calm. Write down the maximum drawdown at which you halt and reassess, the maximum time underwater before questioning edge decay, and the specific evidence needed to distinguish edge decay from normal variance. Then follow the rules. They are a commitment device against the fear-driven overrides that destroy the compounding sizing was meant to produce.
