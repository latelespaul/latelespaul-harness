# The review gate: known traps and what to do

**Short answer.** The review gate is the no-mistakes pipeline. Most "failed" or "stuck" gate runs in
practice are not failures of the change. The pipeline checkout has no installed packages, a wait
timed out, the repo has no CI, or the local branch fell behind the pushed head. This file lists each
trap, how to see it, and the fix.

**Where it fits.** The vendored `no-mistakes` skill (`skills/no-mistakes/`) says how to drive the
pipeline. It must stay byte-identical to upstream, so harness notes go here instead.
[operating-model.md](operating-model.md) step 4 says when a change goes through the gate.
[master-session.md](master-session.md) says how the master session answers a parked gate.

**The whole flow**
```
 branch checkout ──axi run──► pipeline checkout (own copy, no node_modules)
                                 │ rebase onto default branch
                                 ▼
             review ► test ► document ► lint ► push ► PR ► CI
                │        │                              │
           every changed  fails on missing          waits forever
           file needs a   packages (trap 2)         with no CI (trap 4)
           verdict (trap 6)
                                 │
                    pushed head ≠ local branch (trap 5)
```

**Step by step: the traps**
1. **A wait that ends is not a failure.** `axi run` and `axi respond` wait up to 8 minutes
   (`--wait`). When the wait ends, the command can exit 1 while the pipeline keeps running. Run
   `no-mistakes axi status` from the branch checkout. Then run `axi run` again to reattach. Do not
   start a new run.
2. **The pipeline checkout has no packages.** `node_modules` is not tracked, so the copy that the
   pipeline makes does not have it. The test step fails with `ERR_MODULE_NOT_FOUND` or
   `Cannot find package`. Answer the gate with `axi respond --action fix` and tell it to run
   `npm ci` (or `npm install`) in its checkout. This changes no tracked file. A repo can also add the
   install to its test command in `.no-mistakes.yaml`.
3. **`respond --action fix` needs every finding.** It refuses unless each finding on the gate is in
   `--findings` or `--ignore`. List all of them. One exception: a finding that an earlier round of
   the same step already decided may be left out to keep that decision. A finding that round chose
   to fix cannot go in `--ignore`.
4. **A repo with no CI.** The CI step waits for checks that never register. For a repo with no CI,
   add `no_ci: true` to `.no-mistakes.yaml` on the default branch. Report the PR as ready only when
   the pipeline returns `checks-passed`. "No checks reported" alone is never green, because new CI
   workflows can look the same before they register.
5. **The pipeline rebases.** It rebases the commit onto the default branch before it pushes. The
   local branch then points at the old commit. Run `no-mistakes axi status` and follow
   `branch_sync.next_action` (usually `no-mistakes axi sync`). Do not reset, rebase or move the
   branch by hand.
6. **Every changed file needs a verdict.** A review result must list every changed file in
   `reviewed_paths`, including images such as screenshots. The pipeline treats a file that is not
   listed as unreviewed, not as clean, and asks for another pass.
7. **The run owns the branch.** When `axi run` says "pipeline head has moved but has not been
   successfully pushed", do not commit to that branch until the run ends.
8. **A detached HEAD.** `axi run` refuses to start on a detached HEAD. Run `no-mistakes axi status`
   and follow `branch_sync.next_action` (usually `no-mistakes axi sync`), or use the result of the
   earlier run.
9. **A run parked after a restart.** When the Mac restarts, the agent that drove a run dies. The run
   then shows `awaiting_agent: parked` and looks frozen. The gate belongs to one checkout, so run
   `axi status` from that checkout. [master-session.md](master-session.md) ("After a restart or a
   freeze") says who may answer it.
10. **Tests that fail only under load.** Timing tests (ports, brokers, schedulers) can fail when the
    machine is busy, and a different set fails on each run. Run the failing file alone. If it passes
    alone, record it as a load flake in the PR, not as a pass.
11. **CI is off for one run.** When the repo has GitHub Actions turned off and no `no_ci: true`, use
    `no-mistakes axi run --skip ci`. The outcome then covers only the local steps. Say so in the PR.
12. **The PR base changed during a run.** The PR step refuses to retarget a PR. First run
    `no-mistakes axi status` and follow `branch_sync.next_action` (usually `no-mistakes axi sync`),
    so that the gate-fix commits come to the local branch (trap 5). Then abort the run and start a
    new one against the new base.
13. **The pipeline rewrites the PR description.** Save any text that must stay before the run, and
    add it again after the run. Check the PR state first: the PR can merge while you edit its body.
14. **Fix info findings in the same run.** Info findings do not stop the gate, and a finished run
    takes no more fixes. Add them to a fix round before the run ends.
15. **A skipped check is not a pass.** A script can print "skipped" and still exit 0. This happens,
    for example, when the data it needs is missing. Read the printed result. The pipeline checkout
    can lack untracked data folders. Run data checks in the branch checkout and put the result in
    the PR.
16. **A fork PR has the wrong base.** Compare a fork's PR with the upstream branch that it came
    from. The fork's own default branch can be behind and makes the diff too large.

**Terms**
- **Pipeline checkout**: the separate copy of the repo where the pipeline runs its steps.
- **Gate**: a stop in the pipeline where it waits for an answer (`fix`, `approve`).
- **Reattach**: connect to a run that is still going, instead of starting a new one.
- **Load flake**: a test that fails because the machine is busy, not because of the change.

**Worked example.** A worker runs `no-mistakes axi run --intent "fix the picker"`. After 8 minutes
the command exits 1. `axi status` shows the test step failed on `Cannot find package 'js-yaml'`.
The worker sends `axi respond --action fix --findings <all ids> --instructions "run npm ci, then
re-run the tests"`. The test step passes. The default-branch `.no-mistakes.yaml` declares
`no_ci: true`, so the pipeline returns `checks-passed` and the worker reports "PR #12 ready". It
runs `axi status` and then `no-mistakes axi sync`, as `branch_sync.next_action` says.

**Warnings**
- Never install the CLI from npm: `no-mistakes` on npm is a different package. Use the installer in
  `skills/no-mistakes/UPSTREAM.md`.
- A cloud session can fail to download the installer when its network blocks the release host.
  Then run the gate on the Mac, on the PR's branch.
- Do not wrap the pipeline in an outside lock. It runs its own tests in its own checkout.

**Next.** When a gate stays parked for 15 minutes, the master session checks it
([master-session.md](master-session.md), "After a restart or a freeze").
