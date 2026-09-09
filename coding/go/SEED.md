# Coding Go Seed

Stack bucket for Go projects. Layers on top of `coding/common` (which
carries the stack-agnostic personas: Bella the reviewer, Levi the
architect, Mika, Minion, ...) and beside provider seeds (`github/`).

## Agents

- **Rob** -- Senior Go Developer. Hands-on builder; pushes back on
  incomplete designs (BLOCKED pattern), allergic to ceremony and to
  hardcoded knowledge of the outside world. Rules: go-developer plus
  the common engineering discipline set.

## Rules

- **go-developer** -- errcheck discipline, modern stdlib idioms
  (slices/maps/slog), accept-interfaces-return-structs, table-driven
  tests with t.TempDir(), library/client output boundary,
  self-verification before done.

## When this seed should be active

Any Go project. Pair with `github/` for issue-driven flows and
`coding/common` for reviewers, architects and process rules.

## What this seed does NOT provide

- Flows -- provider seeds own those.
- Project-specific architecture rules (e.g. an engine/client split) --
  those live in the project's own `.kuro/`.
