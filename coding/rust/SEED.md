# Rust Stack Seed

Stack-specific capability for Rust projects: the Rust developer
persona plus the Rust toolchain rule. Everything else -- reviewer,
architect, AI architect, product, UX, facilitator, devil's advocate,
documentation, utility -- comes from `coding/common/` and is shared
across all coding stacks.

## Agents

- **Noah** -- Senior Rust Developer. Implements features, writes
  tests, refactors. Pushes back on incomplete designs before writing
  code. The hands-on builder for Rust projects.

## Rules

- **rust-developer** -- Rust toolchain conventions: cargo idioms,
  clippy expectations, rustfmt, edition, tokio patterns, error
  handling (`thiserror` / `color-eyre`), test layout. Pinned to the
  edition declared in `rust-toolchain.toml` of the consuming project.

## Conventions enforced by this seed

- Functional and procedural style preferred over OOP wrappers.
- Iterators and combinators over manual loops.
- `thiserror` for library errors, `color-eyre` for application errors.
- Small focused functions; module-internal organisation is the
  developer's call, system architecture is the architect's call.
- Tests next to code (`foo.rs` -> `foo_test` mod or `tests/`).
- Modern Rust idioms only -- no patterns retrofitted from other
  languages.

## When this seed should be active

- Any Rust project. Layer on top of `coding/common/` for the team
  personas and engineering rules; layer on top of a provider seed
  (`github/`) for issue and PR flows.
- The consuming project's `.kuro/` seed sits on top for any
  project-specific personas or rules (see `kuromaku` itself for the
  canonical example, where `Babis` is a project-specific architect).

## What this seed does NOT provide

- Cross-cutting personas (reviewer, architect, product, UX, ...) --
  those live in `coding/common/`.
- Generic engineering rules (clean-code, code-review, git-workflow,
  ...) -- those live in `coding/common/`.
- Provider flows (implement-issue, review-pr, ...) -- those live in
  `github/` (or a future `gitlab/`, `jira/`).
- Project-specific personas (e.g. `Babis` for kuromaku) -- those live
  in the project's `.kuro/` seed.
