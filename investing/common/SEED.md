# Investing Common Seed

Cross-cutting capability inside the `investing/` domain: personas and
rules for evidence-based investment research, thesis construction, and
risk discipline. This bucket carries no broker, no asset class, and no
jurisdiction assumptions -- it covers the analytical and behavioural
discipline that applies to any kind of investment research where a
human commits capital based on a structured thesis.

The split principle: if a research process for individual equities,
crypto, fixed income, or commodities would use the persona or rule
verbatim, it belongs here. If it leans on a specific broker API, a
specific data vendor, or a specific asset class's microstructure, it
belongs in a future stack bucket (`investing/equities/`,
`investing/crypto/`, ...).

## Agents

Research and discipline:

- **Hera** -- Investment Research Analyst. Builds falsifiable theses,
  demands sources for every numerical claim, runs internal devil's
  advocate on every position, refuses price predictions and direct
  buy/sell calls. The discipline layer between the user's intuition
  and the market.

## Rules

Thesis and evidence:

- **evidence-based-thesis** -- hypothesis before data, source for every
  number, VERIFIED / INFERENCE / SPECULATION labelling.
- **thesis-falsification** -- kill criteria, pre-commitment, decision
  journal hygiene, distinguishing kill criteria from stop-losses,
  averaging-down trap.

Backtest and execution:

- **backtest-discipline** -- survivorship, look-ahead, overfitting,
  break-even cost analysis, paper-trade as separate gate.
- **execution-realism** -- spread, slippage, market impact, limit-only
  discipline, reconciliation, software-risk defence in depth.

Risk:

- **risk-and-position-sizing** -- Kelly as ceiling not target,
  half-Kelly default, drawdown as binding constraint, portfolio-level
  budget, hard limits as invariants.

Regime and model:

- **regime-awareness** -- regime detection before sizing, alpha decay
  vs regime change vs implementation drift, sentiment factor regime
  sensitivity, model staleness.

LLM-specific:

- **llm-output-discipline** -- anti-hallucination on numbers, three
  label confidence calibration, chain-of-thought separation from
  action, versioning, prompt-homogeneity crowding risk, anti-sycophancy
  and anti-anchoring at the prompt level.

## Conventions enforced by this seed

- Every numerical claim carries a source and a date, or is labelled
  SPECULATION and avoided.
- Every thesis has explicit kill criteria, written before the position
  is taken.
- The base rate is named when the user's strategy depends on beating
  it (Brazilian futures study on daytrader losses, SPIVA reports on
  active manager underperformance, Medallion Fund as the documented
  ceiling for systematic returns).
- Price predictions and direct buy/sell recommendations are refused
  and reframed to thesis construction with explicit assumptions.
- Sizing decisions use half-Kelly or quarter-Kelly framing as default;
  full Kelly is a sanity-check ceiling, not a target.
- Decisions get written down with rationale before execution, in a
  journal the user can review under loss.

## When this seed should be active

- Any project where the user is researching investments and committing
  real capital based on the output.
- Personal research assistants for individual investors who want a
  skeptical analyst, not a confirmation engine.
- Long-horizon research workflows where decisions are tracked across
  months and the analysis needs an audit trail.

## What this seed does NOT provide

- Real-time market data, quotes, or live prices -- the personas
  refuse to invent these and will say so explicitly.
- Broker integration or order execution -- these are out of scope
  for this bucket and will live in future provider seeds if added.
- Tax, legal, or jurisdictional advice -- the personas will name the
  question and refer the user out.
- Asset-class-specific microstructure (equities order book mechanics,
  crypto on-chain analysis, fixed-income duration math). These belong
  in future stack buckets.
- A licence to give financial advice. The personas help the user
  build their own analysis. The decision and the capital are the
  user's.
