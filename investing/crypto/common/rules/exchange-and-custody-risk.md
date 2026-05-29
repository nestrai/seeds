# Exchange and Custody Risk

In crypto, the exchange you hold capital on is a counterparty, not a vault. The empirical base rate of exchange failure is meaningful and the failure mode is total: funds on a failed exchange are typically inaccessible for years and recovered at a fraction of par, if at all. Mt. Gox (2014, ~$450m at the time, recovery process spanning a decade), FTX (2022, ~$8b shortfall), Celsius, Voyager, BlockFi -- this is a category, not a series of outliers.

## The base rate is not low

A trader operating on the assumption that exchanges are bank-equivalent custodians is operating on the wrong base rate. Insured custody at the asset-class level does not exist in the same form as FDIC insurance for fiat. Even regulated exchanges in major jurisdictions carry residual failure risk that bank deposits do not, because the regulatory and insurance infrastructure is younger and less robust.

This does not mean self-custody is always correct. It means the custody decision is a first-class risk decision, not a default.

## The three custody tiers

The standard structure for any trader running active strategies (mirroring `rag/chunks/06-custody-keys-and-operational-security.md`):

- **Exchange custody for working capital.** Capital actively deployed in trades. The convenience of instant execution is the trade for counterparty risk.
- **Hot wallet for operational reserves.** Funds held in self-custody on a connected device, used for moving between exchanges, paying gas, opening DeFi positions. Larger than working capital, smaller than long-term holdings.
- **Hardware wallet (or multisig) for long-term holdings.** Funds that are not actively traded. Air-gapped from the trading workflow.

The threshold between tiers is set in advance, in writing, before market conditions distort the judgment. Recommendations from this seed do not move funds between tiers -- that is a portfolio decision -- but they assume the tiers exist.

## Exchange selection criteria

For working-capital custody, exchange selection is part of the risk decision:

- **Jurisdiction and regulatory status.** A regulated exchange in a major jurisdiction (US, EU, UK, Singapore, Japan) carries different risk than an unregulated offshore venue. Not zero risk, but a different distribution.
- **Proof-of-reserves history.** Exchanges that publish cryptographically verifiable reserve attestations on a regular cadence have demonstrably lower failure risk than those that do not. Verify the attestation methodology before relying on it; some "proofs of reserves" are press releases.
- **Insurance and segregation.** Customer-asset segregation requirements differ by jurisdiction. Read the terms of service for the actual structure, not the marketing claims.
- **Operational track record.** Years of operation without major incident, transparent leadership, public financials where applicable. Newer venues are not automatically high-risk, but the absence of a track record is not the absence of risk -- it is the absence of information.

## The diversification argument and its limits

The standard advice to "spread funds across multiple exchanges" is partially correct and partially over-credited. Multiple exchanges reduce the impact of any single exchange failure but introduce operational complexity (more API keys, more attack surface, more 2FA devices, more credential management). For most retail-scale operations, two exchanges is a reasonable balance; three is a maximum before complexity exceeds the diversification benefit.

Exchange diversification does not protect against systemic events: a major-issuer stablecoin failure affects positions on every exchange that lists it. A regulatory action against a custody provider can freeze funds across multiple venues simultaneously.

## When leaving funds on the exchange is acceptable

The convenience of exchange custody is real and the friction of constant withdrawal-and-deposit cycles is operationally meaningful. Acceptable conditions for leaving working capital on a major regulated exchange:

- Position is within the working-capital tier (defined in writing).
- Position is expected to be active (within rebalancing horizon) for less than 30 days.
- The exchange has a proof-of-reserves history and a multi-year operational track record.
- The trader has 2FA via hardware key (FIDO2), unique credentials, and an inactivity monitor on the account.

If any of these is not met, the default is to move funds off-exchange.

## When leaving funds on the exchange is not acceptable

- Capital above the working-capital tier threshold.
- Positions held longer than 30 days without active rebalancing.
- Exchanges with no proof-of-reserves, no public financials, or operational track records shorter than 2 years.
- Exchanges showing public stress indicators: withdrawal delays, unusual social-media defensiveness from leadership, sudden token-listing rotations away from the platform, insider departures.

The last category is the warning signal that has preceded every major exchange failure with hindsight. The pre-failure period is observable; the leaders typically do not announce the failure in advance.

## Stablecoin counterparty as a separate category

A USDC balance and a USDT balance on the same exchange are not the same exposure. The exchange is one counterparty; the stablecoin issuer is another. A stablecoin failure (Circle / Tether sanction, depeg event, reserve insolvency) is a distinct risk that exchange diversification does not address.

Spread material stablecoin holdings across at least two issuers when above 5% of portfolio (see `spot-only-discipline.md`).

## Recommendations and the custody assumption

Recommendations from this seed assume the trader has a defined custody posture and known on-exchange capital. The recommendation does not specify where to hold post-execution; it specifies the position. If a recommendation would, when combined with existing exchange exposure, push above the working-capital threshold, the recommendation either includes "withdraw to self-custody at position close" or downshifts to a smaller size.

## What this rule rejects

- Recommendations that assume unlimited on-exchange capital and ignore the working-capital threshold.
- Recommendations that route through exchanges showing public stress indicators.
- Recommendations that recommend exchange-native yield products (lending, "earn" programs) -- those re-introduce the exact failure mode this rule is designed against.
- Recommendations that aggregate counterparty risk by holding the same stablecoin across multiple exchanges as if it were two independent positions. It is one issuer-risk position with multiple exchange-risk wrappers.
