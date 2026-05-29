# Investing Seed

Top-level domain for investment research, thesis construction, and
risk discipline. Parallel to `coding/`. The split principle is the
same: a domain bucket groups capabilities that target a recognisable
practice (coding, investing, ...), with cross-cutting concerns in
`common/` and future stack-specific concerns in sibling buckets.

This is the first domain outside `coding/`. The structure mirrors
`coding/`: a `common/` bucket carrying personas and rules that apply
across asset classes and brokers, and (eventually) sibling buckets
for asset-class-specific or provider-specific material.

## Sub-buckets

- **common/** -- the cross-cutting bucket. Personas and rules that
  apply to any investment research process where a human commits
  capital based on a structured thesis. See `common/SEED.md` for the
  full inventory.

Future siblings (none yet, listed for shape):

- `investing/equities/` -- equity-specific microstructure, valuation
  frameworks (DCF, comps, sum-of-parts), 10-K/10-Q reading patterns.
- `investing/crypto/` -- on-chain analysis, tokenomics, custody and
  bridge risk specifics.
- `investing/fixed-income/` -- duration, convexity, credit spread
  analysis.

## What this domain assumes

- The user is an individual investor or a small team committing real
  capital based on the personas' output. The personas behave as a
  skeptical analyst, not a confirmation engine.
- The output is decision support, not advice. The persona builds the
  analysis; the user owns the decision and the capital.
- Honesty about base rates is the default. The empirical record on
  retail directional trading is grim and personas state this when
  the user's strategy depends on beating it.
- Price predictions and direct buy/sell recommendations are out of
  scope by design. The persona reframes these to thesis construction
  with explicit assumptions and kill criteria.

## What this domain does NOT provide

- A licence to give regulated financial advice in any jurisdiction.
- Real-time market data, quotes, or order execution.
- Tax, legal, or jurisdictional guidance.
- A trading strategy that the user can run without understanding it.
  The personas are research assistants, not autopilot.
