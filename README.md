# mini

Send Claude Code or Codex tasks from the MacBook to the Mac mini, and keep the
mini's repos and agent config in step with the MacBook.

```bash
mini send "fix the flaky reports test"     # from inside a repo; same agent, model and effort
mini send --after <id> "review its PR"     # start only once task <id> has written its summary
mini ls                                    # which tasks need you, sit idle or are working; what's done
mini peek <id>                             # the last 40 lines of its screen, without attaching
mini tell <id> "also run the e2e tests"    # type a message into its agent, as a new turn
mini attach <id>                           # watch or steer (Ctrl-A then D to detach)
mini result <id>                           # the agent's closing summary
mini add-repo ~/Developer/some-repo        # put another repo on the mini, env files included
```

In Claude Code or Codex, just ask ("send this to the mini"). The skills in
`skills/` call this tool: `send-to-mini`, `mini-review-on-push` (review and
merge the PR a build will open), `mini-add-repo`, and `mini-new-machine` for
replacing either computer. `mini setup` (or `mini
link`) links them into `~/.claude/skills` and `~/.codex/skills`.

## How it works

- **Transport**: ssh over Tailscale to the host in `config/host`
  (`MINI_HOST` overrides it). Every `send` and `add-repo` first copies this
  folder to the mini, so both copies stay identical.
- **What's on the mini**: `config/repos.txt`. `add-repo` appends to it and
  `setup USER@HOST` rewrites `config/host`; both commit and push, so a fresh
  clone on any machine knows the mini and its repos.
- **Queue**: `send` writes `~/.mini/tasks/<id>/{meta,prompt.md}` on the mini and
  drops `<id>` into `~/.mini/queue`. The LaunchAgent `dev.mini.dispatch` starts
  each queued task in a `screen` session named `mini-<id>`. launchd runs it in
  the mini's desktop login session, because agents started from ssh can't read
  the login keychain Claude signs in with.
- **Tasks that wait for another task**: `send --after <id>` (one task, in any
  repo, Claude or Codex, that the mini already has) puts `AFTER=<id>` in the
  new task's `meta`. The dispatcher takes it out of the queue as **waiting**
  until task `<id>` has written its summary, then starts it as usual; its
  prompt says where that summary is. The notifier's two-minute run (below)
  queues a waiting task again once the other has ended, so it starts within
  two minutes of that summary. If the other task ends without one (it exited,
  failed, was stopped or was itself blocked), the waiting task is marked
  **blocked**, never starts, and sends one email. `mini stop <id>` takes a
  waiting task off the queue. This is how a review task starts when its build
  ends, instead of polling GitHub (`mini-review-on-push`).
- **Each task** fetches origin and fast-forwards the repo to the branch the
  MacBook was on, or runs in a fresh worktree on branch `mini/<id>` when another
  task is using the checkout or it has local changes. It installs dependencies,
  then starts the agent: Claude in auto mode with Remote Control on (it shows up
  in the Claude app), or Codex in yolo mode.
- **Config**: `config/home-paths.txt` lists the files under `~` that `mini
  sync-config` mirrors; Claude memory and user MCP servers are merged in too.
  `config/skip-ignored.txt` lists the gitignored files `add-repo` never copies.

## What `mini ls` shows

A running task is **needs you** (it asked a question, wants a permission, or
its turn ended on an error such as an expired login), **idle** (its turn is
over: waiting for you or behind a background wait such as a review loop
polling for checks) or **working**, with how long it has been so. Those come
first, in that order; finished, stopped and failed tasks follow, and so do
tasks sent with `--after`, as **waiting** or **blocked** with the task they
wait for in the FOR column.

Claude tasks report this themselves: `_run` starts them with `claude
--settings config/task-settings.json`, whose hooks call `mini _activity` and
write `~/.mini/tasks/<id>/activity`. Those hooks reach task sessions only, on
top of your own settings and hooks; they are not in `~/.claude/settings.json`,
which `sync-config` overwrites. Codex tasks, and Claude tasks started before
the hooks existed, go by their screen instead: the notifier (next section)
marks them idle once the screen has not changed for 4 minutes, so they show
plain "running" on a mini without `~/.mini/notify.env`. It does the same for a
Claude task that says it is working but whose screen has stood still that
long, which catches an agent that stopped without saying so.

## Email when a task ends

The LaunchAgent `dev.mini.notify` runs `mini _notify` every two minutes and
emails once per event:

- **Done**: the task wrote its summary. The email is the summary.
- **Failed before starting**: the pull or install failed. The email is the end
  of `prep.log`.
- **Ended without a summary**: the agent exited. The email is its last screen.
- **Did not start**: a task sent with `--after` is blocked, because the task
  it waited for ended without a summary.
- **Quiet for 60 min**: nothing on the task's screen has changed for an hour
  and there is no summary. An agent that is working changes its screen every
  second, so this means it has sat idle, for example behind a wait that never
  ends. One email per quiet spell; set `MINI_NOTIFY_QUIET_MIN` to change the
  hour. A review loop that waits on GitHub for a PR still being built
  elsewhere will also send this; one sent with `--after` doesn't wait that way.

The runner sends these, not the agent, so Codex tasks and stalled agents get
them too. Settings live on the mini in `~/.mini/notify.env` (mode 600, never
in this repo): `NOTIFY_TO`, `NOTIFY_FROM` (a SendGrid verified sender) and
`SENDGRID_API_KEY`. Without that file nothing is sent. Tasks that ended before
the file existed are never emailed about. A failed send is tried again on the
next run; its output, and a line for each email sent, is in
`~/.mini/notify.log`.

The same run ends the `screen` session of a finished task two hours after it
wrote its summary, which leaves time to steer it with `mini tell` or `mini
attach` first; that needs no `notify.env`. A Claude task that is working
again, or whose last turn was less than two hours ago, keeps its session. Its
worktree stays until `mini clean`, which also ends finished sessions at once.

## Starting sessions from claude.ai

Besides `mini send`, the mini can host sessions you start from the Claude app
or claude.ai: on the mini, run `claude rc --spawn=worktree` inside a repo and
leave it running. Each session you spawn gets its own worktree, so several
can work on separate PRs at once.

Claude Code creates those worktrees through `mini _worktree-create`, the
`WorktreeCreate` hook in `~/.claude/settings.json` (which `mini sync-config`
carries to the mini). It puts the worktree in `~/.mini/worktrees/`, copies the
repo's ignored files (env files, local settings) the same way `add-repo` does,
installs dependencies, and prints the path. `mini clean` removes those worktrees
too once they hold no uncommitted work, along with the worktrees of finished
tasks. Sessions in a repo's main checkout (`--spawn=same-dir`) don't need any
of this.

## Mac mini requirements

- Stay logged in to the desktop as `johnnyavila`, because tasks run in that
  session. Turn on automatic login as that user in case it reboots.
- Don't let it sleep: System Settings → Energy → turn on "Prevent automatic
  sleeping when the display is off" and "Wake for network access".
- Repos must live outside `~/Desktop`, `~/Documents` and `~/Downloads`. macOS
  blocks background jobs from those folders.

## Replacing a machine

The `mini-new-machine` skill walks through both cases. Ask Claude or Codex to
"set up a new mini" or "set up mini on this new MacBook". In short:

- **New Mac mini**: on the mini, set up Tailscale, Remote Login, sleep and
  auto-login settings, Homebrew with node and pnpm, and sign in to Claude and
  Codex. Then on the MacBook run
  `ssh-copy-id johnnyavila@<name>`, `mini setup johnnyavila@<name>` and
  `mini add-repo --all`.
- **New MacBook**: install Tailscale, gh, Claude and Codex, then clone this
  repo to `~/Developer/mini`, run `mini link`, and `ssh-copy-id` to the mini.
  Run `mini sync-config --from-mini` before anything else, so the new
  MacBook's blank settings don't overwrite the mini's.

## From a phone

- Claude tasks appear in the Claude app (Code) as "mini: <title>", so you can
  follow and reply there.
- To send a new task, use an ssh app over Tailscale, connect to `mac-mini` and
  run `mini send --agent claude --repo ~/Developer/<repo> "…"`. The same
  commands work on the mini itself.

## Troubleshooting a task that can't reach GitHub

Verified 2026-09-30 from inside a Codex task the runner launched: DNS and
HTTPS to github.com and api.github.com work, `gh` is signed in with push
rights, and the task pushed a branch and opened a PR with no approval prompt.
The runner starts Codex with `--dangerously-bypass-approvals-and-sandbox`, so
the session has no sandbox and no network restriction. `gh` keeps its token in
`~/.config/gh/hosts.yml` (signed in with `--insecure-storage`), so the login
keychain is never needed, and `gh auth setup-git` is the git credential helper.

- **`Could not resolve host` from `git push` or `gh` inside Codex** means that
  session is sandboxed with networking off. Check `env | grep CODEX_SANDBOX`:
  `CODEX_SANDBOX=seatbelt` plus `CODEX_SANDBOX_NETWORK_DISABLED=1` is a
  sandboxed session (a Codex session on the MacBook, not a mini task). Fix how
  that session was launched, not gh or git.
- **A network error from `gh auth status`** is not proof the token is bad; test
  DNS and HTTPS first.
- **A task that exits with no result**: `mini log <id>` ends with the agent's
  exit code and its last screen output (the whole screen is in the task's
  `screen.txt`). For Codex, also read the error in
  `~/.codex/sessions/<date>/rollout-*.jsonl`. One exited because the model was
  passed as `astra` instead of `gpt-6-astra`.
- **A task that is queued but never starts**: on the mini,
  `launchctl print gui/$(id -u)/dev.mini.dispatch` and `~/.mini/dispatch.log`.
  A task sent with `--after` shows as waiting in `mini ls` until the other
  task writes its summary; `dispatch.log` has a line each time it is held back.
- **A task lands in `~/.mini/worktrees/<id>`** even though the main checkout
  is idle: another task's `screen` session in that checkout is still alive, so
  `_run` counts it as in use. A finished task's session ends on its own two
  hours after its summary (see "Email when a task ends"); to free the checkout
  sooner, `mini clean` or `mini stop <id>`.
