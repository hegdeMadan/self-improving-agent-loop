# self-improving-agent-loop

A product team of Claude agents that carries each request from an inbox to a reviewed pull request, one feature at a time, and **rewrites its own rules after every feature** from what it measured.

A Claude Code plugin. It grew out of a real project, where it shipped more than a hundred specs end to end, and was extracted so any project can run it.

## The loop

```
owner's request ──► inbox ──► manager ──┬─ short path ─► brief ──────────────────────┐
                                        │                                            ▼
north-star slice ───────────────────────┴─ full path ─► pm-author ─► ui-designer ─► pm-validator
                                                          ▲  (answers blocks)          │
                                                          │                            ▼
                                                       engineer ◄──────────────── ready
                                                          │
                                                          ▼
                                              code-reviewer (up to 3 rounds)
                                                          │
                                                          ▼
                                       PR ─► health check + learning retro ─► check-in merges
                                                          │
                                         lessons into project.md, scored next time
```

| Agent | Does |
|---|---|
| `manager` | picks the next work; rules short path (writes the brief itself) or full path |
| `pm-author` | writes the PRD with an edge-case table; revises against findings; answers the engineer's blocks in the same run |
| `ui-designer` | draws every state at every width as PNGs (projects with a UI) |
| `pm-validator` | checks the PRD against the code: every finding cites a PRD line and a contradicting file line |
| `engineer` | claims, tests first, builds, runs the verify gate; **blocks rather than guesses** |
| `code-reviewer` | adversarial, read-only; reports only what it reproduced, ranked blocking / should-fix / nit |
| `retro` | health check of the live product after every feature; learning retro, only when something failed, that scores the last retro's changes, writes new rules and grades the loop itself |

| Skill | Does |
|---|---|
| `run-loop` | one pass of the loop: grade the last feature, then carry one piece of work to a reviewed PR |
| `check-in` | the monitor and the loop's only starter: review and merge PRs, start the loop after a merge, apply the retro's machinery changes, spot stalls, relay what the owner needs to see |
| `inbox` | record a request with a severity instead of editing code |
| `setup-loop` | create the loop's files in a project and fill in its settings |

## How it improves itself

- **Every retro change is a hypothesis.** It goes in `retro-changes.csv` with the metric that should move; the next retro scores it `helped`, `no_effect`, `hurt` or `untestable`.
- **Lessons are rules, not stories.** Each is one sentence in the right role's section of the project's `project.md`; the incident behind it goes to `history/lessons.md`.
- **A retro needs a reason.** It runs after a blocking finding, a repeat of a lesson already learned, a miss the owner reported, or a role section over budget; otherwise the journal records it as skipped. A retro with nothing to explain only adds rules.
- **Rules are pruned, not only added.** When a section passes its word budget, the retro merges duplicates and removes rules that scored `no_effect` or `hurt` twice.
- **Fixes are made, not filed.** A fix to how a role works goes into `project.md`; a fix to how runs start or merge is a `Machinery change` the check-in applies to the routine prompt. What holds for every project still comes here as a PR, written by a person.

## Principles

- **All state is in the repo.** Each run starts with no memory; the queue, the journal and the branch are the truth, so a run cut off resumes on the next one.
- **Never guess to keep moving.** A blocked item is a healthy outcome; a plausible invention is not.
- **One feature at a time** for the routine: one branch, one PR, merged, then the next. A claim line with a phase heartbeat keeps two runs off the same work. Small changes a session runs beside it are capped at three open PRs.
- **Retros never block a release.** A retro's findings never hold a merge; a product finding becomes its own inbox item.
- **The monitor is graded too.** The check-in journals what broke in how it ran the work; the next learning retro reads it.
- **History is out of the read path.** Finished work lives in `docs/product/history/`, searched only when a question is about the past.
- **Agents grade inputs, not accounts.** The retro and the reviewer never get the coordinator's summary of the run.

## Install

```
/plugin marketplace add <owner>/self-improving-agent-loop
/plugin install self-improving-agent-loop@self-improving-agent-loop
```

Then in your project: run the `setup-loop` skill. It creates `docs/product/`, fills in what it can from the repo, and asks for the rest.

## Updating

```
/plugin marketplace update self-improving-agent-loop
/plugin update self-improving-agent-loop@self-improving-agent-loop
/reload-plugins
```

Then run the `setup-loop` skill in each project that uses the loop: it adds only what the new version expects (settings rows, folders, read rules) and changes nothing you or the retro wrote. A project not yet upgraded still works: a missing setting takes the default in `skills/run-loop/process.md`.

## Settings that differ by project

`project.md` holds settings with defaults in `skills/run-loop/process.md`. Those that change how the loop runs, each defaulting to the strict choice:

| Setting | Default | The other choice |
|---|---|---|
| `Retro cadence` | `reason`: health check every feature, learning retro for a named reason | `checkpoint`: both together at a finished slice, every Nth feature, an overhaul, or on request |
| `Small change review` | `always`: the full review loop | `on behaviour change`: none for a trivial change, one round otherwise |
| `Small change tests` | `full gate` | `changed code`: typecheck, lint and the tests that import a changed file |
| `Merge gate` | `rerun`: the check-in runs the gate on every head | `engineer's report`: merge on the engineer's named head and counts |
| `Parallel tracks` | no | yes: two independent items at once, never two schema changes |

## Running it

- **By hand:** run the `run-loop` skill.
- **Unattended:** two routines: the loop (`Run the run-loop skill.`), with no schedule of its own, and an hourly check-in (`Run the check-in skill.`) that is its only starter, so two runs never take the same work. `setup-loop` explains the steps, and the run-loop skill's *In a cloud routine* covers routines where plugins do not load.

## In a project

```
docs/product/
  project.md        settings, data and deploy rules, health check, lessons per role
  constitution.md   the owner's few standing rules
  north-star.md     purpose, measure, slices
  inbox.md          open requests
  parked.md         items the owner parked, theirs alone
  queue/            work in flight, and NEXT
  metrics.csv       one row per run
  retro-changes.csv every retro change and its score
  upstream.md       proposed changes to this loop, written by a person
  history/          finished PRDs, journals, inbox-done, lessons
```

## Status

Early (0.3.0). Proven in its original project and run on two more. Not yet licensed for reuse.
