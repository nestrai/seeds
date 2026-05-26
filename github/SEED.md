# GitHub Seed

Provider-specific flows for GitHub as the issue tracker, code host,
and review surface. Contains no language or toolchain assumptions --
the flows drive the lifecycle (fetch issue, open PR, request review,
merge), the stack seeds bind which personas and rules apply at each
step.

This is the first provider seed. Future siblings: `gitlab/`, `jira/`,
each mirroring the same flow shapes with provider-specific CLIs.

## Flows

- **implement-issue** -- graph flow. Fetches a GitHub issue, drives
  precheck -> design -> implement -> review -> verify -> pr. Uses
  `gh issue view` for the ticket and `gh pr create` for the result.
  Review state can route back to design or implement based on what
  was found.
- **review-pr** -- review an open PR against the linked issue's
  acceptance criteria. Uses `gh pr view`, `gh pr review`. Produces a
  PASS / FAIL verdict and structured feedback.
- **rework-pr** -- act on review feedback. Reads `gh pr view --comments`,
  resolves the named issues, pushes follow-up commits, replies to the
  review.
- **plan-feature** -- expand a vague feature request into an
  implementable issue. Uses `gh issue view` for context and `gh issue
  edit` (or comment) to commit the plan.

## How roles bind

Flows declare role slots (developer, reviewer, architect, facilitator,
fetcher), not concrete personas. The project's `.kuro/config.yaml`
binds those slots to personas from the active stack seed.

Default bindings (overridable per project):

- `developer` -- the stack's senior developer persona (e.g. `Noah`
  from `rust/`, `Wim` from `web/`).
- `reviewer` -- the stack's reviewer persona (`Bella` from `rust/`).
- `architect` -- the stack's architect persona (`Levi` from `rust/`).
- `facilitator` -- typically `Mika` from `rust/` (currently common in
  practice, will move to `common/` once the agent audit lands).
- `fetcher` -- typically `Minion` (utility persona for `gh` calls).

## Conventions enforced by this seed

- One issue, one branch, one PR. Conventional Commits in the branch
  name (`feat/short-slug-42`).
- Issue body is the source of truth; the PR description links back.
- `FINAL_VERDICT: PASS | FAIL` line in reviews is the routing signal --
  not implicit thumbs-up.
- All GitHub state changes go through `gh`, never raw `curl` to the
  REST API. Predictable auth, predictable failure modes.

## When this seed should be active

- Any project where GitHub is the canonical ticket tracker AND code
  host. The two coupled together is the assumption -- the flows
  expect to find an issue referenced from the PR and vice versa.
- Solo developers running `kuro run github::implement-issue id=42`
  on their own repo.
- Teams using a graph-driven implement / review / rework loop where a
  reviewer should be able to route back to the implementer rather
  than just thumbs-up or thumbs-down.

## What this seed does NOT provide

- Personas or stack-specific rules -- bind those from a stack seed.
- Non-GitHub providers (GitLab MRs, Jira tickets, Bitbucket PRs).
  Those will be their own seeds.
- Self-hosted GitHub Enterprise customisation -- the flows assume
  `gh` works against whatever host it's configured for, but no
  enterprise-specific extensions are layered in.
