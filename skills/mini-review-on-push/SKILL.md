---
name: mini-review-on-push
description: Queue a task on the Mac mini that takes a pull request that does not exist yet (the one a Linear story or branch will get) through /pr-review-loop and merges it, starting when the mini task building it ends, or waiting on GitHub for a build that runs elsewhere. Use when asked to "run a review loop on the PR once it's pushed", "make sure SAL-1234's PR gets reviewed when it's up", "review loop for it on the mini when the PR lands", or right after sending a build task to the mini when the user wants its PR reviewed and merged without coming back.
user-invocable: true
argument-hint: "<story id, branch or PR number> [model] [effort] [--no-merge]"
---

# /mini-review-on-push — review loop for a PR that isn't open yet

A build task is running somewhere (usually another mini task) and will end in
a pull request. This sends a second, separate task to the mini that runs
`/pr-review-loop` on that PR. When the build is a mini task, the review task
is sent with `mini send --after <build id>`: the mini starts it only once the
build has written its summary, so by then the PR is open and no agent sits
polling GitHub. For a build that runs elsewhere, the review task waits for
the PR on GitHub instead. Either way the wait lives on the mini, so it does
not depend on this session staying open.

It is its own task, not a line added to the build task's brief, because the
review loop runs at a different effort than the build and starts from a clean
read of the PR.

## 1. Work out what to wait for

First, the build. **It is a mini task** when you sent it in this
conversation (its id is on the `sent to the mini as <id>` line), the user
gives its id, or `mini ls` shows it by its title. Then send the review with
`--after <build id>` and the brief's "should be open" section. **It runs
elsewhere** (a phone session, another machine, the user's own work) when
there is no such task: no `--after`, and the brief's "does not exist yet"
section, which waits on GitHub. If `mini ls` shows the build as exited,
failed or stopped, it ended without a summary: say so instead of sending,
since a task sent after it would never start.

Then the PR:

- **A Linear story** (the usual case): read it with the linear tools for its
  id, title and URL. The PR is the open one whose title, description or branch
  names the story id; the branch is `sal-<number>-…`.
- **A branch name**: wait for an open PR whose head is that branch.
- **A PR number**: nothing to wait for. Send the same brief without the wait.

Check first: `gh pr list --state all --search "<story id>" --json number,title,headRefName,state`.
An open PR means the brief needs no wait for it (still pass `--after` when
its build is a mini task that has not finished, so the review starts on the
finished PR); a merged one means there is nothing to do, so say that instead
of sending.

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
section that does not apply. This is the brief for a build that is a mini
task; for one that runs elsewhere, drop `--after` and use the section after
this block in place of "The PR should be open by now".

```bash
mini send --agent <claude|codex> --model <model id> --effort medium --title "<story id> review loop" --after <build id> - <<'TASK'
Take the pull request for <story id> "<story title>" (<story url>) through /pr-review-loop until a round comes back clean, then merge it into <base>.

## The PR should be open by now
Another session built it and has finished. It is a PR to <base> from a branch named <branch pattern>, with <story id> in its title or description; the build's summary, if the note at the top of this prompt points to one, names it too.

1. Find it: gh pr list --state open --base <base> --search "<story id>" --json number,title,headRefName
   If nothing is listed, check once a minute in a background wait (the until ... do sleep 60; done loop the /pr-review-loop skill uses is the allowed shape) for at most 30 minutes; if no PR has appeared by then, stop and say so.
2. Run /pr-review-loop <number> on it and follow that skill.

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

For a build that runs elsewhere, the PR section is:

```text
## The PR does not exist yet
Another session is building it now. It will be a PR to <base> from a branch named <branch pattern>, with <story id> in its title or description.

1. Wait for it. Check with: gh pr list --state open --base <base> --search "<story id>" --json number,title,headRefName
   If nothing is listed, run a background wait that checks once a minute and exits when a PR appears (the until ... do sleep 60; done loop the /pr-review-loop skill uses is the allowed shape). Keep waiting for up to 12 hours; if no PR has appeared by then, stop and say so.
2. When the PR is open, give its author a few minutes to finish pushing: wait until the head commit has not changed for 5 minutes.
3. Run /pr-review-loop <number> on it and follow that skill.
```

A wait that stalls is caught by the mini itself: `mini ls` shows the task as
idle and for how long, and after an hour with no change on its screen the
user gets the "Quiet" email (README, "Email when a task ends"). So the brief
asks for no fallback check of its own.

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

Give the task id and what it waits for: the build task (it starts when that
task writes its summary, shows as waiting in `mini ls` until then, and is
marked blocked with one email if the build ends without a summary), or the
PR on GitHub for up to 12 hours. Say plainly that it will merge to the base
branch (and may apply a migration to the shared database) without checking
back, with `mini stop <id>` as the way to hold it, waiting or running.
Then the usual commands: `mini ls`, `mini attach <id>`, `mini result <id>`.
