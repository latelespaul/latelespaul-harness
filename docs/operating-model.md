# Operating model: who does the work, where it runs, how it ships

**Short answer.** The user talks to one master session. The master session plans, routes and checks.
It does not do long work itself. Workers do the work: firstmate and its crews, background agents,
cloud sessions and hcron jobs. Code reaches the default branch only through a pull request (PR) that
passed the review gate. Everything the user asked for is on one status board.

**Where it fits.** [master-session.md](master-session.md) says how the master session picks its next
step (priorities, swaps, alerts). This file shows the whole system around it: the roles, the places
where work runs, and the path from an ask to a merged change. [retro.md](retro.md) closes the loop.

**The whole flow**
```
 user (phone, Telegram) ──ask──► master session ──► status board (<profile>/tasks/OPEN.md)
                                   │  route by kind of work
        ┌──────────────┬───────────┼───────────────┬──────────────────┐
        ▼              ▼           ▼               ▼                  ▼
   background     firstmate ──► second mate   cloud session      hcron job
   agent          (router)      (one project)  (remote repo)     (schedule)
                     └──► crew worker (own worktree)
        └──────────────┴─────┬─────┴───────────────┘
                     branch + PR ──► review gate (no-mistakes) ──► merge ──► pull + restart
                                                                    │
                     sessions/, learnings, memories ──► weekly retro ──► harness PRs
```

## Roles

| Role | What it does | What it does not do |
|---|---|---|
| User | Gives asks and decisions. Types passwords, 2FA codes and CAPTCHAs. | Babysit workers or answer routine questions. |
| Master session | Answers the user at once. Routes work, watches workers, merges what passed the gate, fixes alerts. | Long foreground work (more than about 20 s). |
| Firstmate | Takes delegated code work, runs crews, routes project work to second mates. | Talk to the user directly, unless set up for it. |
| Second mate | A firstmate-like lead that owns one project: its design, crews, PRs and context. | Work on other projects. |
| Crew worker | Does one task in its own git worktree and opens a PR. | Merge its own PR, unless the project allows it. |
| Background agent | A subagent or tmux session for a one-off multi-step job (research, a batch, a setup). | Outlive its task. |
| Cloud session | A Claude session in the cloud for code work in one repo. It pushes a branch and opens a PR. | Anything that needs local logins, the screen or local services. |
| hcron job | Runs a command on a schedule (the cron module). | Ask questions. It reports failures to the master session. |

**The chain of command.** The user talks only to the master session. The master session talks to
firstmate. Firstmate talks to the second mates. Each second mate owns its project, so the master
session does not brief crews of a project directly. The master session answers firstmate's approval
prompts itself, when the user has said so. The user then approves only the master session.

## Where work runs

| Place | Use it for | Do not use it for |
|---|---|---|
| Cloud session (hosted by the agent vendor) | Code work: a feature or a fix in one repo, with tests. It pushes a branch and opens a PR. | Hosting, hcron, the screen, browsers with the user's logins, local secrets. |
| The Mac | The master session, the screen (eyes and hands, Hammerspoon), browsers with the user's logins, the Keychain, local OAuth tokens, tests in a real browser. Code work when a cloud session cannot do it. | Many parallel crews: a loaded Mac freezes and stops answering. |
| Server (an always-on virtual machine) | Deployed apps only: the test and production copies, their databases, backups and services. | Agents, crews, firstmate, builds for crews. Keep the server stable for the apps. |

**How to choose.**
1. Does the work need the screen, a logged-in browser or a local secret? Run it on the Mac.
   A web task with no sign-in stays off the Mac's browsers (the `eyes-hands` skill, section 0b).
2. Is it code work in a repo? Give it to a cloud session. Track it on the status board
   ("cloud: <task> — PR #n — state").
3. Can a cloud session not do it (it needs local tools or local data)? Send it to firstmate on the
   Mac. Do not give one task to both.
4. Is it a deploy? It goes to the server, and nothing else does.
5. Must it recur? Make it an hcron job. Never add a new launchd plist.
6. Is it a short one-off job with many steps? Give it to a background agent.

**Check where it ran.** A tool can fall back to a local run without an error. After you start a
cloud session, check that it runs in the cloud before you count on the Mac staying free.

**Before the first cloud session.**
- Link the vendor's cloud account to the code host first (in Claude Code: `/web-setup`). Without
  the link, a scheduled cloud task fails with `401 github_token_missing`, and a "remote" subagent
  runs in a local worktree with no error.
- A cloud session's network can block hosts. If it cannot download the review gate, allow the
  release host in the cloud environment's network settings, or run the gate on the Mac.
- A cloud branch can start from an old base. Checks can pass there and still clash with newer work
  (for example two database migrations with the same version). Rebase the branch onto the current
  default branch, then run the gate on it.

## Step by step: the path of a change

1. **Brief.** The master session adds the ask to the status board. Then it writes a self-contained
   brief: goal, current state, rules, what "done" means, report format.
2. **Design first for big work.** The owner of the project (a second mate) reads the project's
   design and code and updates the design before it builds. The master session only checks that
   the ask does not contradict a recent decision. If it changes one, the brief says "this replaces X".
3. **Build.** A worker builds on a branch in its own worktree and opens a PR.
4. **Gate.** The branch goes through the review gate (no-mistakes): review, tests, docs, lint and
   continuous integration (CI).
   A PR has passed when the gate's attestation in the PR body names the PR's current head commit.
   Green GitHub checks alone do not prove that the gate ran.
5. **Merge.** Whoever the user allowed merges it (`scripts/pr-merge.sh`). That script refuses drafts,
   conflicts, red or running checks and stacked PRs.
6. **Run the new code.** Pull the checkout that a scheduler or service runs from. Restart runs that
   still use the old code. Run `install.sh` after a harness merge.
   A merged fix does nothing until that checkout has it. For a project that merges often, add an
   hcron job that fast-forwards the checkout (`git pull --ff-only`) when no run is active.
   A merge does not update a live site. Its deploy job must run, and a build on a busy machine can
   need a longer time limit.
7. **Test where the user is.** For user-facing work, test it on the Mac in a browser. Attach
   screenshots to the PR.
8. **Close.** Move the item to Done on the status board, with the date. Tell the user in one line.

**The gate is not optional.** If the review tool freezes, fixing it comes before feature work.
Skipping the gate needs the user's explicit word.

## The status board

- Keep one board in the profile (`tasks/OPEN.md`): one numbered line per item,
  `N. item — owner — status`, in a few groups.
- Add every ask the moment the user makes it, including the ones you delegate.
- When a worker reports "done", check that its result closes the item that the user asked for.
- When the user asks what is open, send the whole list, not only your own items.
- Flag an item with no progress for 12 hours.

## Talking to the user

- The user reads on a phone. Keep replies to about 3 short lines, headline first.
- Push a message only when the user asked, when something they asked for ships, or for a real
  blocker. Some users want a periodic status; they say so.
- Alerts go to the master session, not to the user ([master-session.md](master-session.md)).
- Routine judgment calls are not blockers. Take the safe default, decide, and say what you chose.
  Go to the user only for facts that no source has, logins, 2FA, CAPTCHAs, money and legal matters.

## Terms
- **Master session**: the Claude session that the user talks to, for example over Telegram.
- **Firstmate**: an agent that runs a crew of coding agents in their own worktrees (the `firstmate` skill).
- **Second mate**: a firstmate-like lead for one project.
- **Review gate**: the no-mistakes pipeline. It reviews, tests and lints a branch before the merge.
  Its known traps (missing packages, wait timeouts, repos with no CI) are in [review-gate.md](review-gate.md).
- **Attestation**: the gate's record in the PR body. It names the commit that passed.
- **Status board**: the one list of everything the user asked for.

## Worked example
1. The user sends "add a dark mode to the web app".
2. It is code work in one repo, so it goes to a cloud session. The master session adds
   "14. cloud: dark mode — queued" to the board. It replies "on it".
3. It starts a cloud session with a brief and checks that the session runs in the cloud.
4. The cloud session builds the change, pushes a branch and opens PR #52.
5. The gate passes on the head commit. The master session merges #52 and pulls the checkout.
6. It opens the app on the Mac, takes two screenshots and adds them to the PR.
7. It changes item 14 to Done and sends the user one line with a screenshot.

## Warnings
- Some limits stay with the user, even after "no approval needed". These are messages to people the
  user knows, passwords of the user's own accounts, payments and CAPTCHAs.
- Never stop a run in the middle of an irreversible step (a submit, a send, a payment). Check its
  result first.
- One driver per browser. Two workers on one browser break each other's forms.
- Parallel branches can take the same database migration number. Before you pick one, read the
  newest migration on the default branch and in open PRs. Recheck it before merge. If it collides,
  renumber the file and delete stale compiled copies of the old name (for example in
  `target/classes`).
- Do not soft-reset onto a local default branch that has moved on. The diff then pulls in unrelated
  changes and reverts. Soft-reset onto the merge base (`git merge-base HEAD <default>`) instead. To
  pick up new default-branch commits, rebase onto the default branch first.
- macOS has no `timeout` command. To bound a step, run it in the background and check it, or use
  the time limit of the tool that starts it.

**Next.** Set up the parts you use. [master-session.md](master-session.md) has priorities and alerts.
The `firstmate` skill has delegation. The cron module has schedules. [retro.md](retro.md) has the
weekly review.
