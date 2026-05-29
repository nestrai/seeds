# Crypto Regime Awareness

The common `regime-awareness` rule covers the general principle: a strategy is calibrated to a regime, and changing regimes change the expected return distribution. This rule specializes the regime question for crypto, where the regime axes are different from equities and several have no equity analog.

## The macro liquidity axis

Crypto, and Bitcoin in particular, correlates with global liquidity conditions on horizons longer than a few weeks. The mechanism is the monetary thesis (see `rag/chunks/01-monetary-foundations.md`): when central banks expand balance sheets and policy rates fall in real terms, monetary-premium assets reprice up; when liquidity tightens, monetary-premium assets reprice down. The correlation is not 1.0 and lags vary, but the direction is consistent across the cycles since 2013.

Indicators that locate the macro liquidity regime:

- **DXY (US Dollar Index).** Rising DXY is dollar tightening; falling DXY is dollar loosening. Crypto has historically performed poorly in sustained DXY uptrends.
- **Real yields.** US 10Y TIPS yield. Rising real yields are tightening; falling are loosening. Strong negative correlation to crypto over multi-month windows.
- **Central bank balance sheet trajectory.** Fed, ECB, BoJ. Combined trajectory matters more than any single one.
- **Credit spreads.** Widening high-yield spreads signal risk-off; tightening signals risk-on. Crypto behaves as a risk asset under spread stress, regardless of long-term thesis.

A long thesis on crypto that ignores the macro liquidity regime is incomplete. A thesis built during a tightening regime needs a stronger asset-specific catalyst to overcome the macro headwind than the same thesis would during a loosening regime.

## The halving-cycle axis (Bitcoin-specific)

Bitcoin's issuance halves every 210,000 blocks. Each halving has been followed by significant price appreciation 6-18 months later, then a multi-month correction, then range consolidation. Four cycles is a small sample; pattern persistence into future cycles is not guaranteed.

The operational use:

- **Locate the position in the cycle when forming any Bitcoin thesis.** Pre-halving accumulation, post-halving expansion, late-cycle distribution, and post-cycle consolidation are different sizing environments.
- **Do not extrapolate the magnitude.** Each cycle has shown smaller percentage returns than the previous one (diminishing returns as market cap grows). Targets calibrated on prior cycles tend to be too high.
- **The halving as a kill input.** If a thesis depends on cycle structure ("we are in expansion phase") and the structure observably breaks (failure to take out the prior cycle high within the historical window), the thesis is invalidated.

## The ETF and institutional-flow axis

Since the US spot Bitcoin ETFs launched in January 2024, persistent net flows have become an observable demand input. ETF flow data is published daily by issuers and tracked by aggregators (Farside, SoSoValue).

- **Sustained net inflows over weeks.** Marginal buyer is large and price-insensitive in the short term. This compresses volatility on the way up and supports the regime.
- **Sustained net outflows over weeks.** Marginal seller is the same; the flow direction reverses.
- **Days-to-weeks of flow direction shift.** Inflection points have historically led intermediate-term price inflections, though the lead time is variable.

ETF flows do not capture spot demand outside the US, non-ETF institutional channels (corporate treasuries, sovereign holdings), or retail. They are a partial picture, useful as a regime input, not a deterministic signal.

## Funding-rate and perpetual-positioning axis (read, do not trade)

Even though this seed forbids leverage participation, the leverage market itself is a regime indicator for spot positions.

- **Funding rates persistently positive (longs paying shorts).** Market is net long; asymmetric liquidation risk to the downside.
- **Funding rates persistently negative.** Market is net short; asymmetric liquidation risk to the upside (short squeeze potential).
- **Open interest growing faster than spot volume.** Leverage building. Increases the probability of cascade liquidation events in either direction.
- **Funding-rate divergence across major venues.** Suggests positioning disagreement, often resolves with a directional move.

Read these to inform spot-position sizing and stop placement, not to take leveraged positions on them.

## The regulatory-event axis

Crypto regulatory developments produce discrete regime changes that conventional indicators do not anticipate. The 2017 China ban, the 2021 China mining ban, the 2023 US enforcement wave, the 2024 ETF approvals -- each shifted the regime in ways that pre-event metrics could not predict.

The discipline:

- Maintain a watch list of pending regulatory events (named agency, named jurisdiction, named expected date or window).
- When a regulatory event is within a position's holding window, the event is either the catalyst (in which case the position size assumes the binary outcome) or a non-catalyst (in which case position sizing reduces to account for the binary risk).
- Recommendations cannot ignore a pending regulatory event in the asset's jurisdiction. The event date is in the recommendation evidence section or the recommendation is downshifted.

## What invalidates a crypto strategy specifically

Beyond the general regime-shift triggers from `regime-awareness`:

- **Macro liquidity regime reverses against the thesis direction.** Long crypto thesis in a tightening regime needs the asset-specific catalyst to be strong enough to override; otherwise, halt.
- **Cycle-structure thesis takes longer than the historical window to materialize.** If a "post-halving rally" thesis requires the rally to occur within 6-18 months and 18 months have passed without it, the thesis is contradicted.
- **ETF flow direction reverses for a sustained period (multiple weeks) against the position.** Marginal buyer has become marginal seller.
- **Funding rates and open interest signal a positioning extreme aligned against the position.** Crowded trades on the wrong side of a cascade event.

These are not always exit triggers. They are reasons to re-run the devil's advocate pass and consider whether the position is now structurally exposed.

## Out-of-distribution honesty for crypto

The training window for any crypto strategy is short. Bitcoin is 16 years old; most alts are under 5. Few of the historical regimes have been seen multiple times. A backtest is silent on:

- A major stablecoin failure (UST is a single sample, the broader category has not been stress-tested).
- A sustained high-real-rate environment of multi-year duration.
- A coordinated regulatory crackdown across multiple major jurisdictions.
- A failure of a major exchange of Binance's scale.

When the current regime is out of distribution for the strategy's backtest, the strategy is silent. Halt or downsize to exploratory.
