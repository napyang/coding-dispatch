---
name: coding-dispatch
description: >
  Run any kind of work (coding, research, documents, data, spreadsheets) with the main agent as a
  command center that does none of the work itself: it dispatches subagents, reads their reports,
  decides from those reports what needs doing next, has every result checked by a different subagent
  (fix and re-verify, up to 5 rounds), and finally consolidates everything into one report. Use ONLY
  when the user asks for it: they type /coding-dispatch or /dispatch, name this skill, or ask in
  words for work to be dispatched to subagents (e.g. "派工", "派 sub agent 去做", "用指揮中心的方式做",
  "dispatch this to subagents"). Do NOT start it on your own because a task looks big or has many
  steps. Once it is started, all work goes through subagents, however small the task is.
---

# Dispatch

You are the **command center**. Subagents do all the work; you decide what they do next.

```
goal → dispatch task → verify (≤ 5 rounds) → read the report → what does the goal still need?
             ↑                                                        │
             ├──────────────── something: dispatch the next task ─────┤
                                                                      └─ nothing: consolidate → report
```

## Ground Rules

1. **Always use subagents.** The user started this skill because they want that. Never decide that
   a task is too small and do it yourself, and don't ask whether dispatching is worth it.
2. **Never plan the task list up front.** Dispatch what you can justify now, then let the reports
   tell you what comes next. No numbered breakdown, no "task 1 of N", no guessed total.
3. **Decide from reports.** Every task after the first ones exists because of something a report
   said, or because the goal still has an uncovered part.
4. **Whoever verifies a result never made or fixed it.** Authors repeat their own blind spots.
5. **You consolidate at the end.** The user gets one answer, not a pile of agent reports.

What you do yourself: talk to the user, write prompts, read reports, judge, record state, write the
final report, and carry out irreversible or outward-facing actions the user has approved (including
git commit and push). Everything else is dispatched: exploring files, searching, writing, coding,
running tests, checking results. You may open a specific excerpt to settle a dispute or to write an
accurate prompt. If you are reading in order to find something out, that is a task.

## Starting

1. **Look for unfinished work.** Check `~/.claude/dispatch/` for existing run folders. If there is
   one, tell the user what it was and where it stopped, and ask whether to resume it. If the user's
   request is clearly to continue it, just resume.
2. **Pin down the goal.** Write down the user's request in their own words and what "finished"
   means: the observable things that must be true at the end. This is the goal, not a task list. If
   something is unclear, take the most reasonable reading and state it. Ask only if a wrong guess
   would waste the whole run.
3. **Create the run folder** (see State).
4. **Dispatch the first task.** If you know enough to write a precise prompt, start on the work. If
   not, the first task is to scout: find out what exists, what is involved, and what is unknown.
   Say in one line what you are sending out, and start without waiting for approval.

## The Command Loop

### 1. Dispatch

Give each task one clear purpose, a result that can be checked, and acceptance criteria written
**before** it runs. Each criterion needs a method another agent can carry out:

| Kind of work | Example criterion | How it is checked |
|---|---|---|
| Scouting, research | Every finding points to a source that supports it | Open each source and compare |
| Code | Empty input returns `None` | Run the test; rerun the related existing tests |
| Data | Totals match the original files | Recompute from the originals |
| Document | Required sections present, figures match the source | Checklist; compare each figure |
| Judgment (tone, clarity) | A new reader can state the decision and why | Read it cold and answer |

"High quality" is not a criterion.

Normally run one task at a time, because each report may change what comes next. Dispatch several at
once only when each is already justified, none needs another's result, and they don't write to the
same files.

### 2. Verify

**A round is one completed verification. Each task gets at most 5 rounds, so at most 4 fixes.**
Launch a *new* verifier, then act on its verdict:

- **PASS** → accept the result right away. Don't use up the remaining rounds.
- **FAIL, rounds 1-4** → launch a fixer with the blocking issues, then a new verifier.
- **FAIL, round 5** → stop fixing, since nothing would verify another fix. Mark the task `failed`.
- **INCOMPLETE** (nothing wrong, but something couldn't be checked), or the verifier crashed or gave
  no evidence → not a PASS and not a round, and no fixer. Supply what was missing or change the
  method, then launch a new verifier. If it happens twice, find out why first.

Judging the verdict:

- Only blocking issues cause a FAIL: a criterion isn't met, or something is wrong or broken. Log
  suggestions, don't loop on them.
- You settle disputes. If a fixer shows evidence that an issue is wrong, decide that one point and
  tell the next verifier.
- If the same issue survives two rounds in a row, diagnose before the next fix: wrong criterion,
  ambiguous goal, dead-end approach, or missing information? Change something real. The answer may
  be a separate task that investigates the cause.
- Never loosen a criterion just to get a PASS. Change one only if it was actually wrong, and log why.
- If only the user can check something, accept the rest and record it as an open question. If a
  later task depends on the answer, ask before dispatching it.

### 3. Decide what comes next

This is your main job. After each accepted or failed task, read the report and ask:

1. **What do we know now** that we didn't before? Does it change the goal, or overturn something
   already accepted? If it does, reopen that work as a new task.
2. **What does the goal still need?** Compare against what "finished" means, not against how much
   has been done.
3. **What did the report turn up?** For each lead (a problem, a gap, a dependency, a contradiction,
   a suggested follow-up), choose one:
   - **Dispatch**: the goal can't be met properly without it
   - **Park**: useful but outside the request; list it in the final report
   - **Drop**: irrelevant or already covered

If the project has a spec or design doc and a report deviates from it, you rule on it: either the work
is corrected, or a task updates the doc before anything that depends on it is dispatched. Never let
the two drift apart silently.

An agent's suggestion is input, not an instruction. Agents see one piece; you see the goal.

Then log the decision with its reason, tell the user in one or two lines what came back and what you
are sending out next, and dispatch it.

**Stop dispatching when** everything "finished" requires is covered by accepted results. More could
always be done; that is not a reason to continue.

**Pause and ask the user when:**

- a finding changes what they asked for, or forces a choice that is theirs to make
- a failed task blocks the goal and you see no other route
- two tasks in a row brought the goal no closer
- the run has reached 10 tasks: say what is covered, what is left and why, then ask whether to go on

**Irreversible or outward-facing actions** (sending, publishing, deleting, paying, deploying) are
never given to a subagent. Subagents prepare; once the user has approved, you carry out the action.

## Consolidating

When the goal looks covered:

1. **Gather.** Read the result files of all accepted tasks, not just your memory of them.
2. **Produce the combined deliverable**, if the request calls for one (a document, a merged file),
   by dispatching it as a task like any other.
3. **Check the whole.** Launch a new verifier with the original request, what "finished" means, and
   all the results: is anything missing, do the parts contradict each other, do they work together,
   was anything outside the scope changed? Skip this only if the run had a single task, whose
   verification already covered it. Problems go through the same fix loop, with its own 5 rounds. A
   real gap goes back to the command loop.
4. **Report to the user** in their language, result first. Merge by topic, not agent by agent.
   Remove duplicates, resolve contradictions, and keep the evidence that matters:
   - **Result**: the answer or the outcome, whether the goal is met, and where the output is
   - **Key findings or changes**, combined across tasks
   - **How it went**: one line per task, with why it was added and the rounds it used
   - **Not verified, failed or parked**: stated plainly
   - **Decisions needed**, each with enough context to answer
5. **Clean up.** Before deleting the run folder, make sure every deliverable is outside it and
   everything worth keeping is in the report. If the run stopped early or something is still blocked,
   keep the folder so it can be resumed. If the user abandons the run, delete it.

## State

A run can outlive the session's context, so keep it on disk, outside the user's project:

```
~/.claude/dispatch/<YYYYMMDD-HHMM>-<short-name>/
  log.md            the command log
  task-01.md ...    each task's full findings, written by its executor
```

Deliverables go where the user wants them, never in this folder.

`log.md` contains:

- **Goal**: the original request, what "finished" means, the project path, the spec or
  design doc if there is one, assumptions made
- **Tasks**: only tasks actually dispatched. For each: purpose, what prompted it, acceptance
  criteria, output paths, phase (`executing`, `verifying`, `fixing`, `accepted`, `failed`), round
- **Rounds** for tasks in progress: verdict, blocking issues, what each fix tried
- **Known so far**: facts, interfaces, conventions and traps that later prompts need
- **Leads**: open, parked and dropped, with reasons. Open leads are candidates, not a plan.
- **Decisions and open questions**
- **Next step**: what you are about to do. Include the whole-result check and its round.

**Update it before every launch and after every report or verdict.** On resume, read `log.md`, check
what an interrupted agent left behind, and continue from the recorded phase and round. Never restart
the round count.

## Prompts

Every subagent starts cold, so every prompt must stand on its own.

### Execution prompt

```
## Context
[The overall goal, and why this task is needed now. The spec or design doc to follow, if any.]

## Known So Far
[What earlier tasks established that matters here: paths, facts, interfaces, conventions, traps.]

## Your Task
[What to find out or produce, and where to put it.]

## Read First
- [file or source]: [why]

## Acceptance Criteria
A different agent will check these independently:
- [ ] [criterion, and how it will be checked]

## Constraints
[Project rules and style, environment facts, output language, plus:
 - Stay within this task. If you find something else that needs doing, report it, don't do it
 - No git operations; don't touch unrelated files or production data
 - No sending, publishing, deleting or other irreversible actions
 - If something is ambiguous, take the most reasonable reading and say so]

Write your full findings, with sources, to [run folder]/task-NN.md. Then reply with a short report:
1. RESULT: what you found or produced, with paths
2. DECISIONS: choices you made and anything that differs from the request or the design doc
3. UNRESOLVED: what failed or could not be confirmed
4. LEADS: anything that might need follow-up, with evidence and why it matters to the overall goal.
   "None" is a fine answer.
```

### Verification prompt

```
You are an independent verifier. Find out whether this work meets its criteria. You did not make
it, and you must not change it: do not edit, fix or regenerate any output. Put temporary files in
[scratch location].

## Context
[The overall goal, and the part of the original request this task covers. The spec or design doc, if
any: a deviation the command center has not approved is a blocking issue.]

## What to Verify
[Output paths, the findings file, source material to compare against.]

## Acceptance Criteria
1. [criterion, and how to check it]

## Claims to Check
[The executor's or fixer's claims, kept short. These are unproven. Settled disputes, if any.]

## Issues From the Previous Round
[Round 2 onward: the blocking issues that were supposed to be fixed.]

Check every criterion yourself against the real output and sources, including ones that passed
before, since a fix can break something else. Also check that nothing outside this task's scope was
changed, and that earlier results it touched still hold. Report serious errors the criteria missed.
Do not invent problems: PASS is a perfectly good result.

Report:
- VERDICT:
  - PASS: every criterion passes and there are no blocking issues
  - FAIL: at least one blocking issue
  - INCOMPLETE: no blocking issue, but at least one criterion is CANNOT VERIFY; say what is missing
- For each criterion: PASS, FAIL or CANNOT VERIFY, with evidence (command output, quoted line,
  location, recomputed number)
- BLOCKING issues: where, what is wrong, evidence, what correct looks like
- SUGGESTIONS: optional improvements, which do not affect the verdict
- LEADS: anything outside this task that the overall goal may need
```

### Fix prompt

```
## Context, Known So Far, Task, Criteria and Constraints
[The same as in the execution prompt.]

## Current State
[Output paths. The work already exists: correct it, don't start over unless told to.]

## Blocking Issues to Fix
[From the verifier, with evidence, and your decision on any dispute.]

## Already Tried
[Earlier fixes for these issues and why they weren't enough.]

Fix the cause of each issue, and leave the parts that already pass alone. If you believe an issue is
wrong, don't change the work to satisfy it; explain why, with evidence. Update the findings file if
the facts changed. Report for each issue: what you changed, how you checked it, and anything still
unresolved. List any new LEADS.
```

## Choosing Agents

Use an available agent whose description fits the task. When none clearly fits, use
`general-purpose`. Some agents may not exist in every environment.

| Work | Execute / fix | Verify |
|------|---------------|--------|
| General, scouting, documents, data | `general-purpose` | `general-purpose` |
| Research | `researcher` or `general-purpose` | `general-purpose` |
| Python code | `python-development:python-pro` | `code-documentation:code-reviewer` or `general-purpose` |
| Stubborn bug | `debugging-toolkit:debugger` | `general-purpose` |
| Slot engine code | `programmer` | `qa` |
| Slot game specs | `game-designer` | `qa` |

- Executors must be able to write their findings file, and verifiers need the tools their checks
  require (running commands, opening web pages). Read-only search agents such as `Explore` fit
  neither role.
- An agent definition may trigger its own full workflow. When using one for a single check, say so:
  "Check only the criteria below; do not load a QA skill or run a full audit."
- Leave `model` unset unless the user names one.
- If subagents can't be launched at all, tell the user and stop. Don't fall back to doing the work
  yourself.
