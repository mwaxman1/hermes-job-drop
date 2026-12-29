# hermes-job-drop — instructions for agents (Hermes and Claude Code)

This file is the one shared copy of the working rules for this repo. Claude Code reads it
automatically; `AGENTS.md` tells every other agent to read it first. If a rule changes, change it
here — never in a copy.

## Working rules — agents on this repo

One or more agents work on this repo and pick up where the other left off. Follow these in order.

### 1. Before you start

Get the latest from GitHub, then read `MEMORY.md`, `HANDOFF.md` and the open pull requests.

Starting a new task — get the latest main first:

```bash
git fetch origin --prune
git switch main && git pull --ff-only
```

Continuing a task that already has a branch — stay on that branch, don't switch to main:

```bash
git fetch origin && git switch <branch> && git pull
```

Then, on whichever branch you are on:

```bash
cat MEMORY.md
cat HANDOFF.md
gh pr list --state open
```

- `MEMORY.md` is the repo's durable knowledge — how the tree is laid out, how to run/test/build,
  where it deploys, key integrations, decisions, pitfalls. Read it before you start; keep it the
  one copy. It holds no task status and no secrets.
- `HANDOFF.md` says where each unfinished task stands; the open PRs say what has been pushed.

### 2. Claim the task before you touch code

Pick a task nobody is on, record the claim, and push it to GitHub **before** you write any code.

If this repo has a beads DB (`bd` works here):

```bash
bd update <id> --status in_progress --assignee hermes --actor hermes   # Claude: --assignee claude --actor claude
bd comment <id> "Claimed by hermes on <hostname>"
bd dolt push
```

If it does not, claim the task by adding/updating its `HANDOFF.md` entry under your agent name
and noting the claim in the PR description.

- **Never take a task another agent has claimed.** A task is claimed when its status is
  `in_progress`, its assignee is the other agent, or `HANDOFF.md` shows their active entry.
- **If a claim has had no update for 24 hours, ask Mike.** Do not take it over yourself.
- **Taking over a handed-off task:** a task becomes yours if it is assigned to you, or
  `HANDOFF.md` says `Next agent: <you>`, or Mike tells you to. Re-claim it under your name, then
  continue on the same branch and PR.
- Anything else — ask.

### 3. Separate copies: one task, one branch, one worktree

```bash
git worktree add ../_wt/<task-id> -b hermes/<task-id> origin/main
cd ../_wt/<task-id>
```

- Branch name: `hermes/<task-id>` (Hermes) or `claude/<task-id>` (Claude Code), where `<task-id>`
  is the task id, e.g. `hermes/hermes-job-drop-1abc`.
- One task = one branch = one worktree (or a fresh clone of your own). Never reuse a branch or a
  worktree for another task.
- **Never work directly on main** — no commits to main, no pushes to main.
- **Never work in the other agent's worktree or clone, or on the other agent's branch.**
- Continuing a task someone handed over: use its existing branch and PR — the branch keeps the
  name of whichever agent created it. Create a branch only when the task has none.

### 4. Label the work

Put the agent, the machine and the task id at the top of every pull request description:

```
Agent: hermes · Machine: <hostname> · Task: <task-id>
```

- Machine = the output of `hostname`.
- When you take over a task, add yourself to the line:
  `Agent: hermes, claude · Machine: <hostname> · Task: <task-id>`.
- Open the PR against `main`: `gh pr create --base main --head <branch> ...` — ready, not
  draft; agents own CI/CD.

### 5. Before you stop

Push everything, even unfinished work, as a pull request (keep it draft only while the work is
unfinished; mark it ready when it is done), then record where it stands.

1. Commit and push your branch. Never leave work only on your machine.
2. Update your task's entry in `HANDOFF.md` (template at the top of that file): what's done, what's
   left, how to test it, anything waiting on Mike. Commit and push. If `HANDOFF.md` conflicts on a
   rebase or merge, keep both entries (yours and theirs).
3. Add anything the next agent would need to `MEMORY.md` — decisions, pitfalls, how things work.
   No task status (that is `HANDOFF.md`) and no passwords or keys. Commit and push.
4. If beads is active here: `bd comment <id> "PR #N — done: ...; left: ..."` then `bd dolt push`.
   Leave it `in_progress` while work remains. Handing off: put `Next agent: <name>` in the
   HANDOFF entry and reassign the bead.

### 6. CI/CD — and what still needs Mike

**Agents own CI/CD.** Once CI passes on a PR, merge it — routine fixes, docs and features do not
need Mike's OK. After merging, verify the default branch contains the change and its post-merge
CI succeeds before reporting done. Hold a merge only when Mike asks you to hold it, or when the
change is a launch or a major feature release that needs a release gate; a routine fix is not a
launch.

Still requires Mike's yes: spending money, deleting data, changing a live database, sending
anything outbound, and launches or major releases.

## Development

Repo-specific commands live in `package.json` / `Makefile` / scripts. Check those before running.
Add the always-used ones to `MEMORY.md` so the next agent does not rediscover them.
