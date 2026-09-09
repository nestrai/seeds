# Git Workflow Rules
<!-- Derived from ~/.claude/rules/workflow.md -- keep in sync on major updates -->

## Branches

- Feature branches only. Never commit directly to main.
- Always start from the current remote main: `git fetch origin &&
  git checkout -b <branch> origin/main`. Never branch from whatever
  happens to be checked out.
- Naming: `<type>/<short-slug>-<issue>` (e.g. `feat/flow-parser-12`).
  One issue, one branch, one PR.

## Commits

- Conventional Commits: `<type>(<scope>): <description>`. Short
  description, no bullet lists in the body.
- **Small and focused: one concern per commit.** A commit that mixes
  unrelated files or concerns is a defect, even if the code is
  correct -- split it. A reviewer must be able to say what a commit
  does from its message alone.
- Plain text only: no emojis, no AI-attribution trailers
  (no Co-Authored-By or similar), no tool advertisements.

## Review fixes

When implementing changes requested in a code review, use fixup
commits:

```
git commit --fixup=<original-commit-sha>
```

One fixup per addressed finding. Never amend, never squash, never
force-push during review -- reviewers must see what changed. History
cleanup (autosquash or squash-merge) is the maintainer's call at merge
time, not the implementer's.

## Pull requests

- Open as draft with `Closes #<issue>` in the body.
- The PR delivers exactly the issue's scope: no drive-by fixes, no
  "while I'm here" refactors. Discovered work is captured, not done.
