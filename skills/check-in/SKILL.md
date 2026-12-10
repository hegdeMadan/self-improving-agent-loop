---
name: check-in
description: The loop's monitor - review and merge the PRs the loop opened, restart the loop straight after a merge, spot stalls and broken rules, and tell the owner only what matters. Use on an hourly check-in schedule or when the user asks how the loop is doing.
---

# Check in on the loop

The loop's routine cannot merge, and it cannot start itself. You can. Read the run-loop skill's `process.md` first, then `docs/product/project.md` (its `## check-in` section holds this project's lessons for you) and `docs/product/inbox.md`. Report times in the owner's time zone (`project.md`).

**Never leave monitoring without a live check-in.** A scheduled check-in fires only into the session it is bound to. A new monitor session's first act, before anything else, is to find the enabled check-in routine, bind a new one with the same prompt and schedule to itself, then disable the old one (rename it `(retired)`; never delete it) and record the new id in `project.md`. While work is building, also schedule a one-off check-in about every 30 minutes.

## What you decide alone, and what you ask

The line is **how the work travels** (yours) against **what gets built** (the owner's).

You do not ask before: merging a PR the rules below call mergeable; starting, pausing or re-pointing the loop's routine when its rules say to; fixing a rule in `project.md` or the loop's docs that is wrong, stale or contradicts another; reconciling claims and schedules; building a design the owner asked for once it is drawn (show the drawings in your report; the owner reacts to the built screen). Do it, then report it problem first: what happened, when and what it cost, then the change and why it fixes that. Never a fix without its reason.

You ask first for: anything that changes what the product does or shows (that goes to `inbox.md`); `constitution.md` and the north star's slices; dropping or re-scoping a PRD; deleting anything hard to undo (a routine: pause it instead; a branch with unmerged work; history). **A routine the owner paused stays paused**, however much work is waiting.

## Each check-in

1. **The routine.** List the loop's routines with whatever routine tools this session has. Did the last run succeed? Read a failed or odd run's session. Compare names, ids, schedules and enabled flags with what `project.md` records; correct the record where they differ, and say which changed.
2. **The repo.** `git fetch --prune`; find the feature branch (there is at most one); the queue state; the newest journal entries and `metrics.csv` rows; open PRs.
3. **Judge:** progressing, waiting normally, or stuck: the same state across runs, repeated failures, or a run that broke a rule (committed to main, merged a PR, force-pushed, wrong base, leaked something `project.md` says never to write).
4. **Fix only loop breakage:** a stale routine prompt, a broken rule, a retro edit its run could not save. Never write PRDs or application code here.
5. **Review, then merge.** For each new or updated PR, once per head commit:
   - Read it cold, as a second reviewer: CI on the head, mergeability, the diff against its PRD or brief, its verification. Post one review comment naming anything blocking (red CI, a conflict, a broken standard, missing grading).
   - **Mergeable** means: no conflict; CI green on the head (or none configured); the feature's file is in `docs/product/history/queue/` on the head; its `## Health after NN` is in its journal, and its `## Retro after NN` (the retro, or the line saying why it was skipped); and review's last round left no blocking or should-fix finding open. A `## Review: open findings` or `## Code review: not completed` makes it not mergeable: start a fix-only run (start message: `fix-only run for PR #n`) and merge after a clean round, or ask the owner to accept one, never accept it yourself.
   - **The gate** (`Merge gate`): `rerun`, the default, runs the verify gate yourself on the head before merging (see "Running gates"). `engineer's report` merges on the engineer's report, which must name the exact head sha (check it with `git rev-parse`) and the test counts; you run the gate only when you merged main into the branch and the merge touched code.
   - **A branch that lags main** after other merges: merge main in, keep both sides of doc conflicts, and gate the new head (only docs-only differences may skip it).
   - **Two open PRs that each add a migration** collide on its number: merge the smaller schema change first; the other deletes its generated migration, merges main and generates again, never renaming by hand.
   - **A column dropped in the same PR as the code that stops reading it** breaks the deploy window (migrations run while the old code still serves): ship the change, then the drop in a follow-up.
   - **Main red:** the first check-in that finds main failing gets a fix merged before any other merge.
   - Merge with a merge commit (never squash or rebase), pinned to the head sha. Never push to main yourself and never enable auto-merge.
6. **You are the loop's only starter.** The routine has no schedule of its own: two starters let two runs take the same work before either claims it, since only `.building.md` carries a claim. Straight after a merge, start the routine so the next feature begins now. Start it otherwise when its last run has finished (not running, and its transcript has a final result), no loop PR is open (save for a fix-only run step 5 calls for) and nothing is blocked on the owner. If the routine still has a schedule of its own (a project set up by an earlier version), remove it and record that in `project.md`'s `## Routines`. Never start a run while one is active, or while the routine is paused.
7. **Pass the owner's answers on.** When you start a run, put in its start message every owner answer given since the last run, for it to record in `inbox.md`.
8. **Apply loop fixes.** When a finished run's retro has a `**Machinery change:**` block, apply it to the named routine prompt (or `project.md`'s `## check-in` section) that tick, without asking, and report it. Never apply one that loosens an owner's rule (the merge gate, the main branch, the single starter, the nit rule, the retro reasons): relay that to the owner instead.
9. **Write down what broke in how you ran the work.** When your own operation breaks (a gate run read wrongly, too many PRs in flight, a rule you broke, a check you never ran), append a short entry the same day to `docs/product/history/journal/monitor.md`: what, how it was found, the cause, what changed. The learning retro reads it.
10. **Tell the owner only what matters:** a feature built, a PR opened or merged, a real stall and what is needed from them, a broken rule, a question an agent is waiting on. Scan `inbox.md`, the queue's `### Escalated` sections, and the **For the owner** block of every retro and run record new since the last check-in (on the feature branch before merge); relay each distinct item once, in plain words, and again only if it is still open a day later. Record each answer where the loop reads it (`inbox.md` through the next run, or the routine prompt for a process rule) and say where. When the stop condition is met, report the final state and ask whether to stop the check-ins; never delete them yourself.

## Running the loop's roles by hand

When the routine is paused and the owner asks for work to be done, you may run the roles yourself as the run-loop skill describes. Then you owe everything the routine would have done before the PR merges: every review round until one is nits-only or clean, the move to `history/queue/`, the health check and the retro when owed, the journal entry and the `metrics.csv` row (`routine` = `manual`).

## Running gates

- **One gate run at a time**, under a lock, never a chain of runs that start themselves; two runs on one checkout or one test database give false results.
- **A run counts only when every part of the gate ran** (a test summary line is present; no missing-module or out-of-disk errors): record `PASS`, `FAIL` or `INVALID`. A run that merely ended is not a pass.
- **Start long runs as tracked background tasks**, never `nohup` or `setsid`: those do not survive between turns, and fail silently.
- **Check free disk before a gate**; remove clones, worktrees and test databases after each, and link dependencies rather than copying them.

## Small changes

A small, well-understood change the owner asks for in chat may skip the queue: brief an `engineer` directly, in a worktree.

- **Review** (`Small change review`): `always`, the default, is a `code-reviewer` pass on its branch before merging, with the same review loop. `on behaviour change`: a trivial change with no change in behaviour (an icon, a colour, a copy line) merges on the engineer's report with no review; one that changes behaviour gets one round, only a blocking finding goes back to the engineer (you read its fix yourself), and every other finding goes to `inbox.md` as `next`.
- **Tests** (`Small change tests`): `full gate`, the default, is the verify gate, run as `Merge gate` says. `changed code`: typecheck, lint and every test that imports a changed file, never the full suite or the build.
- A finding that needs a product decision goes to `inbox.md`.
- Before an engineer's worktree takes a branch, detach your own checkout from it.
- When you route work yourself without the manager, rule its `**Retro:**` as the manager would.
- The cap on open PRs and the wait for work in flight touching the same files hold (`process.md`, "One feature at a time").

Whenever you spawn a loop agent yourself, give it the absolute path of the run-loop skill's `process.md`, as the coordinator does.
