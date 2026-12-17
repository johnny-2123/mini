---
name: mini-review-on-push
description: Queue a task on the Mac mini that waits for a pull request that does not exist yet (the one a Linear story or branch will get), then takes it through /pr-review-loop and merges it. Use when asked to "run a review loop on the PR once it's pushed", "make sure SAL-1234's PR gets reviewed when it's up", "review loop for it on the mini when the PR lands", or right after sending a build task to the mini when the user wants its PR reviewed and merged without coming back.
user-invocable: true
argument-hint: "<story id, branch or PR number> [model] [effort] [--no-merge]"
---

# /mini-review-on-push — review loop for a PR that isn't open yet

A build task is running somewhere (usually another mini task) and will end in
a pull request. This sends a second, separate task to the mini that waits for
that PR and then runs `/pr-review-loop` on it. The wait lives on the mini, so
it does not depend on this session staying open.

It is its own task, not a line added to the build task's brief, because the
review loop runs at a different effort than the build and starts from a clean
read of the PR.

## 1. Work out what to wait for

- **A Linear story** (the usual case): read it with the linear tools for its
  id, title and URL. The PR is the open one whose title, description or branch
  names the story id; the branch is `sal-<number>-…`.
- **A branch name**: wait for an open PR whose head is that branch.
- **A PR number**: nothing to wait for. Send the same brief without the wait.

Check first: `gh pr list --state all --search "<story id>" --json number,title,headRefName,state`.
An open PR means skip the wait; a merged one means there is nothing to do, so
say that instead of sending.

Find the repo's base branch from its `CLAUDE.md` (in salesably-app it is
`dev`).

## 2. Model and effort

- **Agent**: the one you are.
- **Model**: the one the user names; otherwise the model of the previous
  `mini send` in this conversation; otherwise your own.
- **Effort**: `medium` unless the user names another. A review loop does not
  inherit the build task's effort.

## 3. Send it

Run from the repo the PR is in. Fill in the angle brackets, and drop any
section that does not apply.

```bash
mini send --agent <claude|codex> --model <model id> --effort medium --title "<story id> review loop" - <<'TASK'
Take the pull request for <story id> "<story title>" (<story url>) through /pr-review-loop until a round comes back clean, then merge it into <base>.

## The PR does not exist yet
Another session is building it now. It will be a PR to <base> from a branch named <branch pattern>, with <story id> in its title or description.

1. Wait for it. Check with: gh pr list --state open --base <base> --search "<story id>" --json number,title,headRefName
   If nothing is listed, run a background wait that checks once a minute and exits when a PR appears (the until ... do sleep 60; done loop the /pr-review-loop skill uses is the allowed shape), with a 20 minute fallback check of your own so a quiet wait is noticed. Keep waiting for up to 12 hours; if no PR has appeared by then, stop and say so.
2. When the PR is open, give its author a few minutes to finish pushing: wait until the head commit has not changed for 5 minutes.
3. Run /pr-review-loop <number> on it and follow that skill.

## If the PR carries an unapplied migration
The PR description will say so. Dev and production share one database. Do these steps only after a clean review round and immediately before merging:
- Name the host Prisma Migrate will reach, from prisma.config.ts.
- npx prisma migrate status must show only this PR's migration pending, and no drift.
- Read the migration's SQL and confirm it is additive.
- Apply with npx prisma migrate deploy (pending only, never a reset).
- Check status again, then merge at once.
Stop without applying, and leave the PR unmerged, on any other pending migration, drift, non-additive SQL or an offer to reset.

## Constraints
- Follow CLAUDE.md. Every commit you add carries the story's ref link, taken from the story itself with the linear tools.
- Stay inside this PR: address review comments and failing checks, nothing else.
- When done, check out <base>.
TASK
```

Notes on the brief:

- **`--no-merge`**: pass it through (`/pr-review-loop <number> --no-merge`),
  change the first line to end "then stop and report, without merging", and
  drop the migration section's apply steps: an unmerged PR keeps its migration
  unapplied.
- **The migration section** is for repos whose dev and production share a
  database (salesably-app). Keep it whenever the build might add a migration;
  leave it out for a repo with no database.
- **Several PRs from one story**: say so in the first line and let
  `/pr-review-loop` take the numbers together.
- The brief never mentions the mini, and tells the agent nothing the user did
  not ask for.

## 4. Tell the user

Give the task id, what it waits for and for how long, and say plainly that it
will merge to the base branch (and may apply a migration to the shared
database) without checking back, with `mini stop <id>` as the way to hold it.
Then the usual commands: `mini ls`, `mini attach <id>`, `mini result <id>`.
