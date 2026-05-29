# Investing Crypto Common Seed

Crypto-specific capability inside the `investing/` domain: personas,
rules, and background knowledge for evidence-based spot-only crypto
trading research. This bucket carries the crypto-specific microstructure,
on-chain analysis, tokenomics literacy, social-phase awareness, and
custody discipline that the cross-asset `investing/common/` bucket
cannot specialize for.

The split principle: if a research process for spot crypto trading would
use the persona, rule, or rag chunk verbatim, it belongs here. If it
generalizes to equities, fixed income, or commodities, it belongs in
`investing/common/`. If it requires leverage, futures, or derivatives, it
belongs in a future bucket -- this seed is spot only by design.

## Inherits from investing/common/

This bucket is layered on top of `investing/common/`. Cascade order:
`investing/common/` first (cross-asset discipline), then this bucket
(crypto specialization).

Inherited from `investing/common/`:

- **Hera** -- Investment Research Analyst. Reviews recommendations from
  this seed against the global risk budget and the cross-asset discipline.
  Output format: structured recommendation, same shape as Hermes.
- Cross-asset rules: `evidence-based-thesis`, `backtest-discipline`,
  `execution-realism`, `llm-output-discipline`, `regime-awareness`,
  `risk-and-position-sizing`, `thesis-falsification`.

This bucket does not redefine any of those. It assumes them and adds the
crypto-specific layer on top.

## Agents

Research and recommendation:

- **Hermes** -- Crypto Spot Trading Analyst. Produces structured spot-only
  recommendations with explicit entry, position size, hard stop, thesis
  kill, time horizon, evidence trail, and devil's advocate pass. Output
  is either a complete `## RECOMMENDATION` block or a `## NO_ACTION`
  block with reason -- never a bare "buy" or "sell" call. Spot only. No
  leverage, no perps, no options, no yield farming. Inherits Hera's seven
  discipline rules and applies seven additional crypto-specific rules.

## Rules

Spot discipline:

- **spot-only-discipline** -- no leverage, position-size caps (5% per
  asset, 30% total crypto, 1% per-trade risk), stop placement as a thesis
  statement, stablecoin exposure as a separate category, escalation ladder
  from paper-trade (Tier 0) through Tier 3.

Crypto fundamentals:

- **tokenomics-and-supply-dynamics** -- supply schedule literacy, NVT and
  realized-cap framing, pre-mine and founder-allocation as a risk signal,
  halving cycles as a sizing input, dilution math for unlock events.
- **on-chain-signal-discipline** -- MVRV, SOPR, exchange net flow,
  realized cap, active addresses, hash rate as regime indicators rather
  than entry triggers; whale-flow misreading patterns; source-attribution
  hygiene.

Market dynamics:

- **social-signal-extraction** -- Mackay-Wu reflexivity, Reddit as
  lagging retail thermometer, Twitter as faster-and-noisier-and-gameable,
  Shiller "this time is different" filter, phase classification before
  acting on sentiment.
- **crypto-regime-awareness** -- macro liquidity (DXY, real yields,
  central bank balance sheets), Bitcoin halving cycle position, ETF
  flow regime, funding-rate and open-interest as read-only regime input,
  regulatory event axis, out-of-distribution honesty.
- **mania-pattern-recognition** -- Kindleberger-Shiller stages,
  late-stage crypto-specific markers (parabolic-on-declining-breadth,
  product proliferation, mainstream saturation, old-coin movement,
  realized profit spikes), capitulation-stage mirror markers, Soros
  reflexivity at high leverage.

Operations:

- **exchange-and-custody-risk** -- Mt. Gox / FTX as a category not
  outliers, three custody tiers (exchange, hot wallet, hardware), exchange
  selection criteria, diversification with limits, pre-failure warning
  signals, stablecoin counterparty as a separate exposure.

## Background knowledge (rag/chunks/)

Seven codex-reviewed chapters distilled from a manifest of nine source
texts (Antonopoulos *Mastering Bitcoin*; Burniske *Cryptoassets*;
Kahneman *Thinking, Fast and Slow*; Mackay *Extraordinary Popular
Delusions*; Shiller *Irrational Exuberance*; Soros *The Alchemy of
Finance*; Taleb *Fooled by Randomness*; Wu *The Attention Factory*;
Alden *Broken Money*). The chunks are background knowledge for Hermes
and any future crypto persona -- they are not rules to enforce, they are
the conceptual grounding that the rules apply on top of.

- **01-monetary-foundations** -- the monetary thesis for crypto, Cantillon,
  long-term debt cycle, Bitcoin as response.
- **02-bitcoin-mechanics** -- UTXO model, mining, proof-of-work,
  blockchain security model, fork mechanics.
- **03-crypto-asset-landscape** -- blockchain trade-off space,
  proof-of-work vs proof-of-stake, stablecoin risk structure, altcoin
  evaluation by incentive structure, practical categorization.
- **04-market-structure-and-onchain-data** -- settlement layer
  difference, fragmented 24/7 liquidity, on-chain signal source,
  microstructure research, signal-from-noise selection.
- **05-risk-randomness-and-cognitive-traps** -- nonlinear dynamics,
  survivorship bias, induction traps, illusion of knowledge, correlation
  under stress, sizing for the true distribution.
- **06-custody-keys-and-operational-security** -- private key as
  ownership, three custody models, attack surfaces by model, multisig,
  operational practice.
- **07-transaction-mechanics-and-settlement** -- UTXO mechanics, fee
  market auctions, probabilistic finality, layer 2 trust assumptions,
  settlement layer choice.

## Conventions enforced by this seed

- Recommendations from Hermes use the `## RECOMMENDATION` or
  `## NO_ACTION` structure, never a free-form opinion.
- Position size never exceeds the caps in `spot-only-discipline.md`:
  5% per asset, 30% total crypto, 1% per-trade risk. These are invariants,
  not parameters.
- Leverage is out of scope. No perpetuals, no dated futures, no options,
  no margin, no leveraged tokens, no recursive lending.
- Every numerical claim carries a provider and a timestamp, or is
  labelled SPECULATION and avoided.
- On-chain metrics are regime indicators, not entry triggers. Cite the
  provider, the metric definition, and the timestamp.
- Social sentiment is phase-conditional. The same reading is bullish in
  one phase and bearish in another. The phase classification is
  load-bearing.
- The escalation ladder is operational. Tier 0 (paper trade) is the
  default and the gate -- no real capital until the measured criteria
  are met.

## When this seed should be active

- Projects where the user wants spot crypto trading recommendations
  with explicit risk discipline.
- A paper-trade ledger phase before any real-capital deployment in
  crypto.
- Sessions evaluating whether a crypto-trading system shows measured
  edge worth escalating across tiers.

## What this seed does NOT provide

- Leveraged-product strategies of any kind. Out of scope by design.
- Real-time market data, quotes, on-chain prints, or exchange order
  book depth -- Hermes refuses to invent these and will say so.
- Microcap or NFT recommendations -- liquidity, custody, and rug-pull
  risk profiles do not fit this seed's calibration.
- Tax treatment of crypto transactions -- Hermes names the question and
  refers out.
- Specific exchange API integration or order routing -- Hermes names the
  custody and execution constraints, does not specify broker mechanics.
- Long-term cross-asset portfolio construction -- that is the layer above
  this seed.
- Tier-3 (larger capital) sizing assumptions -- those require a separate
  review process beyond the recommendation flow.
