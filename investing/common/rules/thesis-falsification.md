# Thesis Falsification

A thesis without a kill criterion is not a thesis. It is hope dressed as analysis. The kill criterion is the specific observation that proves the thesis wrong. Without it, every observation can be rationalised and no observation can change the conclusion.

## The kill criterion

A kill criterion is a single, observable, time-bounded condition. Examples that qualify:

- Two consecutive quarters of segment revenue decline year-over-year.
- Gross margin compression below 65% on a trailing four-quarter basis.
- A named competitor announces a product crossing a specified capability threshold (latency under X ms, model size above Y parameters, price below Z per unit).
- Net new customer additions below a stated floor for three consecutive quarters.
- A regulatory action of a stated type (DOJ filing, EU AI Act enforcement, FDA non-approval) lands.

Examples that do not qualify:

- "If it does not work, exit." Tautological.
- "If the story changes." Subjective.
- "If I lose confidence." Self-referential.
- "If the stock drops 30%." Price-driven, not thesis-driven -- this is a stop-loss, which is a separate discipline.

The kill criterion is written down before the position is taken. Not after, when narrative drift will retrofit the criterion to avoid acknowledging the thesis failed.

## Pre-commitment

Write the thesis, the kill criteria, and the maximum drawdown before the position is taken. File it somewhere durable -- a decision journal, an ADR-style record, anywhere you cannot quietly edit it later.

When the kill criterion fires, exit. The pre-commitment is a device against the post-hoc rationalisation that will happen otherwise. Under loss, narrative reconstruction is automatic and convincing. The pre-committed criterion is what cuts through it.

This is the same dynamic that makes Ulysses tie himself to the mast. The kill criterion is the rope.

## Decision journal hygiene

For every non-trivial decision -- enter a position, exit a position, adjust sizing, kill a strategy -- record in a durable format:

- **Date and context.** What was the market doing. What was the user state (calm, stressed, drawdown).
- **The thesis as stated.** One paragraph. What you believe to be true.
- **The evidence.** Sources for the load-bearing claims, with dates.
- **The kill criteria.** Specific and observable.
- **The size and the drawdown bound.** What fraction of capital, what maximum drawdown you commit to before reassessing.
- **The expected outcome distribution.** Rough probabilities. Not a forecast, a calibration.

Review the journal periodically. Where were the kill criteria right? Where were they too tight, too loose, or aimed at the wrong metric? This is the only honest feedback loop on a discretionary process.

Without the journal, every decision is remembered as having been correct ex-post, regardless of outcome. Memory is a flatterer.

## Distinguish kill criteria from stop-losses

A stop-loss is a price-based risk management tool. It says: if the position loses more than X, exit, regardless of the thesis. Useful as a discipline, but not a kill criterion.

A kill criterion is thesis-based. It says: if the underlying claim that justified the position is contradicted by new information, exit, regardless of price.

The two can disagree. The stock can be flat while the thesis falsifies. The stock can crater while the thesis remains intact. A serious process uses both: the stop-loss caps loss when the thesis takes longer to falsify than the position can fund, the kill criterion exits the position the moment the underlying claim is contradicted.

## What invalidates a thesis vs what calls for reassessment

Not every contradictory data point invalidates a thesis. A single quarter of weak numbers might be noise. The discipline:

- Pre-specify the magnitude and duration of evidence that constitutes invalidation.
- Distinguish "kill criterion fired" from "thesis needs re-examination." The first is mechanical exit; the second is a journal entry and a renewed devil's advocate pass.
- If you find yourself moving the goalposts -- "the kill criterion was wrong, here is the new one" -- the position should be smaller or closed while you rebuild the thesis.

Moving goalposts under loss is the most common path from a thesis-driven process to a hope-driven one. The pre-commitment is what prevents it.

## The averaging-down trap

When a position moves against you, the temptation is to buy more at the lower price. Sometimes this is correct (the thesis is intact, the market is offering a better entry). Often it is the failure mode.

The discipline:

- Pre-commit, in writing, whether you will average down at all. Many strategies should not.
- If you do, define the price levels at which you will add, before the position is taken.
- Cap the total exposure to the name. The amount you would add on a drawdown is part of the initial sizing decision, not an excuse to grow the position without bound.
- If the thesis falsifies during a drawdown, exit, do not average. Averaging into a falsified thesis is how accounts go to zero.

## The opposite failure: cutting too early

Falsification discipline can degenerate into trigger-happy exits where every quiver in the data is treated as a kill signal. The defence: the kill criterion is specific and time-bounded. A single weak data point that does not meet the criterion is a reason to monitor, not to exit. Pre-commitment cuts both ways -- it prevents averaging into a broken thesis and prevents abandoning an intact one in a normal drawdown.
