# kuromaku seeds

Shared seed library for [kuromaku](https://github.com/nestrai/kuromaku).
Reusable agent personas, rules, and flows that projects **reference**
(not copy) through the seed cascade in their `.kuro/config.yaml`.

A project never duplicates a persona or a rule. It points at the seeds
it wants, binds role slots to concrete personas, and layers its own
project-specific `.kuro/` on top. Change a rule here, every project that
references it picks up the change on its next resolve.

## How seeds are organised

Seeds are split along three orthogonal axes. A bucket lives on exactly
one axis -- this is what keeps the library from collapsing back into a
single "everything" folder.

| Axis | Question it answers | Buckets |
|------|---------------------|---------|
| **domain** | what kind of work? | `coding/` |
| **stack** | which toolchain? | `coding/rust/`, `coding/web/`, `coding/tex/`, future `coding/python/` |
| **provider** | which issue tracker / code host? | `github/`, future `gitlab/`, `jira/` |

Within a domain, `common/` carries everything that does not depend on a
specific stack -- the cross-cutting personas (reviewer, architect, AI
architect, product, UX, devil's advocate, ...) and the engineering rules
(clean-code, code-review, git-workflow, ...). A stack bucket carries only
what is genuinely stack-specific: the developer persona and the toolchain
rule. Provider buckets carry only flows -- the lifecycle of fetch issue,
implement, review, merge -- with no language assumptions.

```
coding/
  common/   cross-cutting personas + engineering rules (no toolchain)
  rust/     Noah + rust-developer rule
  web/      Wim + frontend rules
  tex/      Tycho
github/     provider flows: implement-issue, review-pr, rework-pr, plan-feature
```

Each bucket has a `SEED.md` describing exactly what it contributes and
what it deliberately does not. Read those before adding to a bucket.

## How a project consumes seeds

A consuming repo lists the buckets it wants in `.kuro/config.yaml`. Order
matters: entries listed earlier take precedence, and the project's own
`.kuro/` shadows any seed artifact of the same name.

```yaml
# .kuro/config.yaml in a Rust project hosted on GitHub
seeds:
  - path: .kuro/                              # project-specific, wins on conflict
  - path: ~/code/nestrai/seeds/coding/rust/   # stack: Noah + rust-developer
  - path: ~/code/nestrai/seeds/github/        # provider: implement-issue, review-pr, ...
  - path: ~/code/nestrai/seeds/coding/common/ # cross-cutting personas + rules

roles:
  developer: { agent: Noah }
  reviewer:  { agent: Bella }
  architect: { agent: Levi }
```

Run `kuro context` in the consuming repo to see the fully resolved
cascade -- which agents, rules, and flows are active and which bucket
each came from.

## Versioning

Today seeds are referenced by local filesystem path, which means a
restructure here can break a consumer silently. Remote, ref-pinned
sourcing (`git:` source + resolved commit + lock file) is tracked in
[kuromaku#227](https://github.com/nestrai/kuromaku/issues/227). Until
that lands, this repo is the single source of truth and the disk content
is authoritative.

## Adding to the library

1. Decide the axis. A new persona that any stack would use -> `coding/common/agents/`.
   A persona that leans on `cargo`/`pytest`/stack idioms -> the stack bucket.
   A flow that drives a tracker/code-host lifecycle -> the provider bucket.
2. Update the bucket's `SEED.md` so the contribution is documented.
3. A persona or rule that hardcodes a specific project name does not belong
   in a seed -- that is project-specific and lives in the project's `.kuro/`.
