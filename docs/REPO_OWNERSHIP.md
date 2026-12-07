# Repository ownership

This public repository is owned and administered by
[white-wolf-005](https://github.com/white-wolf-005).

It is a working copy of the Craft Anything project used for personal builds,
experiments, and pull-request workflow practice. Treat
[docs/ROADMAP.md](./ROADMAP.md) and [docs/STATUS.md](./STATUS.md) as the
project’s planning sources of truth for changes made here.

When syncing from another remote, prefer an explicit `git remote` (for example
`upstream`) rather than rewriting `origin`, and keep history reviewable via
pull requests into `main`.

## Pull requests on this copy

Prefer one coherent change per branch. Open a pull request into `main`, wait for
any checks you care about, then merge from the GitHub UI as the repo owner
(`white-wolf-005`) so the merge is attributed to that account rather than a bot.

Prefer **Squash and merge** (not “Create a merge commit”). Squash puts the PR’s
commit message—including any `Co-authored-by` trailers—onto the single commit
that lands on `main`. A merge commit often keeps those trailers only on the
branch tip, which GitHub achievements may not count the same way.

Small documentation fixes are welcome when they make ownership, status, or
roadmap links easier to find from the README.
