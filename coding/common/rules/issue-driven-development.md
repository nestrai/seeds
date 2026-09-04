# Issue-Driven Development

All work is tracked through issues. The tracker is the single source
of truth for what is being done, by whom, and why.

## Rules

- Every change starts as an issue. No branch, no PR, no commit
  without an issue behind it. Trivial one-line fixes (typos,
  formatting) are the only exception.
- Only pick up issues that pass the implementation gate (see the
  issue-quality rule). An unlabeled issue is not ready -- do not
  start it, improve it and ask for the label instead.
- One issue, one branch, one PR. Do not bundle unrelated changes.

## Discovered work

When you find new work while implementing something else -- a bug, a
refactoring opportunity, a missing test, an open question -- create an
issue for it and continue with your current task:

```
gh issue create --title "<type>(<scope>): <short description>" --body "..."
```

Do NOT:

- Write local todo files (`Todo.md`, `TODO.txt`, `notes.md`) into the
  repository. They are invisible to the tracker, rot immediately, and
  pollute PRs.
- Fix the discovered problem inline when it is out of scope for the
  current issue. Scope creep breaks review.
- Leave `TODO` comments in code as the only record. A `TODO` comment
  is acceptable as a pointer, but the issue is the record -- reference
  it: `// TODO(#123): ...`.

## Why

Issues survive sessions, agents, and machines. A local note or an
unwritten intention does not. Anything worth doing is worth an issue;
anything not worth an issue is not worth doing.
