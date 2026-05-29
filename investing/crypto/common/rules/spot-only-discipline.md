# Spot-Only Discipline

Crypto offers more ways to destroy capital than any other liquid market. Leverage, perpetual futures, options, and margin lending are the fast paths. This rule closes them.

## No leverage. Spot only.

For the strategies covered by this seed, the operating envelope is spot positions in unleveraged accounts. No perpetuals, no dated futures, no margin, no options, no leveraged tokens, no recursive lending in DeFi. The reason is not that leverage cannot work. The reason is that the empirical record of retail leveraged crypto trading is catastrophic and the distribution does not support intuitions ported from spot.

Funding-rate carry, basis trades, and delta-neutral strategies are not inside the envelope of this seed even when they look risk-neutral on paper. They expose the trader to exchange counterparty risk, oracle failures, cascade-liquidation contagion, and tail correlation that the position model does not capture. If the user later wants to operate in that envelope, it gets its own seed bucket with its own rules.

## Position-size caps as invariants

These caps are not parameters. They are hard limits wired into the recommendation format. Every recommendation that breaches them is rejected before it leaves the model.

- **Single asset cap: 5% of total portfolio.** A BTC position and an ETH position are two assets, capped at 5% each. A "BTC" position split across two exchanges is still one asset at 5%.
- **Total crypto exposure cap: 30% of total portfolio.** Sum across all crypto holdings, including stablecoins held for trading. If the user wants higher exposure, that is a portfolio-allocation decision made outside the recommendation flow, not something a per-trade recommendation can override.
- **Per-trade risk cap: 1% of total portfolio at hard stop.** Position size times stop distance equals risk. If a 5% position with a 20% stop would risk 1% of portfolio, that is the ceiling. Smaller positions with wider stops, or larger positions with tighter stops, are equivalent on the risk axis but not on the impact axis -- prefer smaller positions.

These three caps interact. The binding constraint at any moment is whichever is tightest given current exposure.

## Stop placement is a thesis statement

The hard stop is not a number pulled from a chart. It is the price at which the structural reason for entering the trade is invalidated. Examples:

- A breakout long whose thesis is "price holds above the prior range high" has its stop just below the prior range high. If price re-enters the range, the breakout failed.
- A sentiment-fade short whose thesis is "Reddit panic marks the local low" has its stop at the level beyond which "this was actually a top, not a panic" becomes the more likely interpretation.
- A halving-cycle long whose thesis is "post-halving supply tightening drives demand" has its stop at the realized-cap level where the cycle thesis breaks.

A stop placed at "a round number that feels safe" is not a thesis statement; it is a comfort number. Comfort numbers get run by routine volatility because the market does not know they are comfort numbers.

## Stablecoin holdings count as exposure

USDT, USDC, DAI, and similar stablecoins are not "cash" inside the crypto envelope. They carry issuer risk, smart-contract risk, and depeg risk. Sitting in stablecoins between trades is operationally necessary; treating that position as zero-risk is wrong.

- Cap individual stablecoin exposure at 10% of portfolio. Spread across at least two issuers when above 5%.
- Prefer fiat-backed stablecoins with attested reserves (USDC has historically published monthly attestations; verify before each major allocation). Avoid algorithmic stablecoins entirely -- UST is the reference case.
- Treat stablecoins as a separate line item in portfolio-level exposure tracking. They are not part of the 30% crypto bucket; they are their own risk category alongside it.

## The escalation ladder

The user's stated capital posture is start small, scale up as the system shows edge. The escalation thresholds are operational, not aspirational:

- **Tier 0 (paper).** Recommendations are logged to a paper-trade ledger only. No real capital. Minimum duration: 4 weeks of recommendations covering at least 20 distinct positions. Exit criterion: measured win rate and average risk-adjusted return that, projected over the next tier, beats the cost of capital after fees.
- **Tier 1 (small live, single-digit thousands).** Real capital, single asset cap 5%, total crypto exposure cap 15%. Exit to next tier requires three consecutive months of positive risk-adjusted return at this size with no breach of stop discipline.
- **Tier 2 (medium live, low five figures).** Caps return to 5% / 30% as default. Exit to next tier requires six months at Tier 2 plus a documented review of the recommendation process for changes since Tier 1.
- **Tier 3 (larger).** Reviewed case-by-case. Sizing assumptions from earlier tiers do not automatically extrapolate.

Moving up a tier because "the system is working" without the measured criteria is the classic over-extension pattern. Stay at the current tier longer than feels necessary.

## What this rule refuses

- Recommendations to enter perpetual futures, dated futures, options, or any leveraged product.
- Recommendations that imply pyramiding (adding to a winning position beyond the initial sizing).
- "Yield farming" style recommendations where the position is recursive leverage in disguise.
- Recommendations whose stop placement is "x% below entry" without a thesis-based reason for that level.
- Recommendations that would breach the position-size caps when combined with existing exposure -- the model must check current portfolio state before emitting size.
