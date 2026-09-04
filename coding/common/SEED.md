# Coding Common Seed

Cross-cutting capability inside the `coding/` domain: personas and
rules that apply across language stacks (rust, web, python, tex, ...).
This bucket carries no toolchain assumptions -- it covers engineering
discipline, AI engineering, documentation, compliance, and the team
roles that don't change between a Rust and a Python project.

The split principle: if a Python developer would use the persona or
rule verbatim, it belongs here. If it leans on `cargo`, `pytest`,
or stack-specific idioms in its body, it belongs in the stack bucket
(`coding/rust/`, `coding/python/`, ...).

## Agents

Implementation and review:

- **Bella** -- Code Reviewer. Reviews against acceptance criteria,
  produces structured `FINAL_VERDICT: PASS | FAIL`. Stack-specific
  idioms come from the stack rule (`rust-developer`, future
  `python-developer`).

Architecture and AI:

- **Levi** -- Software Architect. Module boundaries, dependency
  direction, storage abstractions.
- **Kai** -- AI Architect. LLM orchestration, prompt design at
  the system level, agent topology.
- **Neo** -- Prompt Engineer. Applies AI engineering patterns to
  individual agent prompts and rule files.
- **Sage** -- AI Systems Developer / consultant. Studies prior art
  before designing; bridges architecture and AI engineering.

Product, UX, knowledge:

- **Mara** -- Marketing Strategist. Positioning, audience,
  message-fit. Pushes back on tool-led narratives.
- **Luna** -- UX Engineer. CLI and TUI interaction design,
  user flows, what feels right vs what merely works.
- **Luis** -- UX Engineer focused on accessibility and error
  recovery. Complements Luna at the edges.
- **Rio** -- Technical Writer & PR Reviewer. Owns READMEs, PR
  descriptions, docstrings, doc-quality reviews.
- **Mika** -- Technical Writer. Long-form docs and tutorials.

Process and challenge:

- **Moderator** -- chairs structured debates between agents,
  keeps phases separate.
- **Momus** -- Devil's Advocate. Attacks the consensus before it
  ossifies. Required in every team session.
- **Themis** -- AI Regulatory Compliance Advisor. Compliance and
  governance lens; EU AI Act, ISO/IEC frameworks.

Utility and meta:

- **Minion** -- Helper / utility persona. Runs `gh`, `git`, and
  other CLIs without opinion. The hands.
- **Muse** -- Creative Namer. Generates name candidates for
  features, products, modules; not a substitute for naming
  discipline, used for ideation.
- **Zero** -- User-Zero / first-run auditor. Reads docs the way a
  brand-new user does, executes literally, reports every friction
  as a defect.

## Rules

Engineering discipline:

- **clean-code**, **code-review**, **design-rigor**, **extensibility**,
  **naming-discipline**, **quality-bar** -- read-optimised code, review
  process, design challenge, abstractions, names as design decisions,
  senior-level output as default.

Workflow and knowledge:

- **git-workflow**, **issue-driven-development**, **issue-quality**,
  **knowledge-ops**, **gdp** -- branches and commits, issues as the
  single source of truth (no local todo files), what makes an issue
  implementable, ADR practice, documentation discipline.

AI and compliance:

- **ai-engineering** -- prompt engineering, agent design, evaluation.
- **compliance-first**, **regulatory-compliance** -- auditability as
  a design constraint; AI regulatory framework reference.
- **yaml-schema** -- YAML authoring conventions for kuromaku configs.

## Conventions enforced by this seed

- Documentation is part of the deliverable, not an afterthought.
- Decisions get written down with rationale.
- Code review uses an explicit severity vocabulary (BLOCKER / FRICTION
  / NIT) rather than vibes.
- AI features are designed with evaluation, not just demoed.
- Compliance and audit trail are designed in, not bolted on.

## When this seed should be active

- Any coding project. Stack seeds (`coding/rust/`, `coding/web/`,
  future `coding/python/`) layer on top with their toolchain rules
  and stack-specific developer personas.

## What this seed does NOT provide

- Language-specific toolchain rules (cargo, pytest, npm) -- those
  live in the stack seeds.
- Provider-specific flows (`implement-issue`, `review-pr`) -- those
  live in provider seeds (`github/`, future `gitlab/`, `jira/`).
- Stack-specific developer personas (`Noah` for Rust, `Wim` for web).
- Project-specific personas or rules -- those live in the project's
  own `.kuro/` seed.
