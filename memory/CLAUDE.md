# Global preferences

Applies to every project. A repo's own CLAUDE.md wins where the two differ.

## Commits
- Prefer small, targeted commits: one logical change each, so history is easy to
  navigate, review, revert and bisect.
- Commit as you go, at each working step, rather than one big commit at the end.
- Keep refactors, formatting and dependency bumps in their own commits, apart
  from behaviour changes.
- Each commit should build and pass tests on its own, so `git bisect` and
  AI-assisted debugging can pin a regression to a single commit.
- Write a short imperative subject (≤ 72 chars) that says what changed, and a
  body that says why when it isn't obvious.
