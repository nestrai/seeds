# Tokenomics and Supply Dynamics

Every crypto asset has a supply schedule and an ownership distribution. Most traders ignore both. The schedule and the distribution are first-order drivers of price over horizons longer than a few days, and they are mathematically knowable in a way fundamental data in equities is not.

## Read the schedule before forming a thesis

Before any position in a non-Bitcoin asset, the supply schedule is mapped:

- **Total supply, circulating supply, max supply.** Three different numbers. Many traders use only the third. Circulating-to-max ratio tells you how much dilution is still in front of you.
- **Issuance rate.** New supply per unit time. For Bitcoin, this is deterministic (halvings every 210,000 blocks). For proof-of-stake chains, it is staking-reward-driven and varies with participation. For pre-mined alts, it is governed by vesting cliffs and emission schedules in the project documentation.
- **Vesting and unlock events.** Many tokens reserve 20-40% of supply for founders, early investors, and treasury, locked at launch and released on a schedule. Token unlock dates are public information and are the single most predictable supply shock available. The week of a major unlock historically sees increased selling pressure as early holders rebalance.

Sources: project documentation, Token Unlocks (tokenunlocks.app), Messari profiles, on-chain emissions schedules. Verify directly against the protocol's own data when the position is meaningful -- aggregator dashboards lag and occasionally misrepresent.

## NVT and the network-value-to-transaction frame

Burniske's framing: a network's value is partly a function of its economic throughput. Network Value to Transactions (NVT) ratio divides market cap by on-chain transaction volume (USD-denominated, after filtering for self-transfers and known wash patterns). High NVT means price has risen faster than usage; low NVT means usage has risen faster than price.

NVT is a regime indicator, not a timing tool. Historically, sustained NVT readings well above the trailing-year median have preceded multi-month corrections in Bitcoin. NVT signal (Woobull's smoothed variant) is the more commonly cited form. Use it to:

- Flag when a thesis built on "network adoption" is contradicted by stagnant or falling on-chain volume.
- Distinguish price moves driven by speculative repricing (NVT rising) from those driven by actual usage growth (NVT flat or falling).

NVT does not work well for chains where most economic activity has migrated off-chain (Lightning, custodial sweeps, exchange internal flows). Know what the chain's on-chain volume actually captures before reading the ratio.

## Pre-mine and founder allocation as a red flag

A token launched with a large pre-mine and short vesting cliff is one where insiders are positioned to sell into public demand. This is not a moral judgment; it is a sizing signal.

- **Pre-mine over 30% of total supply held by insiders or treasury.** Apply increased scrutiny. Ask what the vesting schedule looks like and what fraction unlocks in the next 12 months.
- **Founder allocation over 15%.** Watch for incentive misalignment: founders with large allocations have strong reasons to support price during their vesting period and weaker reasons after.
- **No public vesting schedule.** Treat as if the entire allocation could be sold tomorrow. Size accordingly.

Bitcoin's distinguishing property here is the absence of pre-mine. Every coin in existence was mined under the public schedule. Comparable transparency is rare across alts.

## Halving cycles as a sizing input

Bitcoin's issuance halves every 210,000 blocks. Each halving cuts new daily supply from miners in half. The previous halvings (2012, 2016, 2020, 2024) have each been followed within 12-18 months by significant price appreciation. The causation is debated and the sample size is four. Treat halving cycles as:

- A real, mechanical reduction in marginal sell-side supply from miners.
- A widely known event already partially priced into spot.
- A potential regime input for sizing -- recommendations during the 6 months post-halving may sit at the higher end of the position-size band, recommendations during the late-cycle distribution phase may sit at the lower end.

Never as a target-price model. "Stock-to-flow" style price targets are a pattern fit on four data points, not a thesis.

## Dilution math, applied

For any non-Bitcoin position with significant unvested supply, run the dilution math before sizing:

    annualised dilution = (tokens unlocking in next 12 months) / (circulating supply today)

A 50% annualised dilution means that, holding price constant, the value of each existing token must absorb a 50% supply increase. For the price to hold, demand must grow proportionally. For the price to rise, demand must grow faster.

A thesis on a high-dilution token that does not address "where does the demand to absorb the unlock come from" is incomplete. Either the demand growth is the thesis (and it needs to be measurable) or the unlock is the kill criterion.

## What this rule requires in a recommendation

For any non-Bitcoin recommendation, the evidence section must include:

- Circulating supply, total supply, and unlock events in the next 90 days (with source and date).
- For positions held longer than 30 days, unlock events in the holding window.
- If NVT is the regime input used, the source and the lookback comparison.

If these inputs are unavailable or unverifiable, the recommendation downshifts to NO_TRADE with the missing-data reason stated.
