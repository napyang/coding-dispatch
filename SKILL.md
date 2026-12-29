---
name: coding-dispatch
description: >
  Split a complex task of any kind (coding, documents, research, data work, spreadsheets) into
  independently verifiable tasks and run them in order with subagents: one agent executes, a
  different agent verifies, and failures go through a fix-and-reverify loop of up to 5 verification
  rounds, moving on as soon as a task passes. Use this skill when a request clearly has 3 or more
  distinct steps whose results can each be checked on their own (e.g. "implement feature X which
  needs A, B and C", "research these vendors, build a comparison table, then write the proposal",
  "clean these files, merge them and produce a report"). Also use when the user says /dispatch or
  /coding-dispatch, or asks to split work into tasks, dispatch it to subagents, 拆任務, 派工, or have
  one agent do the work and another check it. Do NOT use for single-file edits, simple bug fixes,
  quick questions, step-by-step interactive work, or work a more specific skill already covers.
---

# Dispatch

Take a complex task, split it into tasks that can each be verified on their own, and run them one
at a time. Every task goes through the same loop:

```
execute (agent A) → verify (agent B) ─ PASS → next task, immediately
                        ↑      │
                        │     FAIL
                        └─ fix (agent C)          at most 5 verifications per task
```

**You are the dispatcher and arbiter.** You split the work, write prompts, judge disputes, make
design decisions, record state, and run the final acceptance. Subagents do the executing, the
per-task verifying and the fixing. The agent that verifies is never one that executed or fixed the
task: an author checking their own work repeats their own blind spots.

Keep your context small, because it has to last the whole run: ask for reports rather than full
output, and look at a specific excerpt only when you need it to settle something.

## Session Start: Check for Unfinished Dispatches

Whenever this skill activates, **first** read `~/.claude/dispatch/active_dispatches.json` if it
exists. If it lists an unfinished dispatch:

1. Read that entry's `tracking_file`.
2. Tell the user which task it was, how far it got (task, phase, round), when it was last touched,
   and what comes next.
3. Ask whether to resume it or start something new. Don't silently resume.

On resume, continue from the recorded phase and round. Never restart the round count.

## When to Use This

Use it for work with **3 or more distinct steps that can each be checked separately**:

- Code: a feature touching the model, the API and the frontend
- Research: collect facts on several options, compare them, write a recommendation
- Documents: gather source material, draft the sections, produce the final file
- Data: clean several files, merge them, compute the summary, build the report

Don't use it for small edits, quick questions, or work the user wants to steer step by step. Each
task costs at least two agents, so small work is cheaper done directly.

## Phase 0: Set Up Durable State

The session may hit a context limit or be interrupted, so progress lives on disk in two layers:

| Layer | Path | Job |
|-------|------|-----|
| **Index** | `~/.claude/dispatch/active_dispatches.json` | Fixed location, so any new session can find in-flight work |
| **Tracking file** | `<NAME>_TASKS.md`, next to the design doc or in the output folder | All the detail needed to continue |

Both are scaffolding, removed after acceptance (Phase 3). In a git repo, never commit the tracking
file; ignore it through `.git/info/exclude` so that no project file changes.

### The index

```json
{
  "dispatches": [
    {
      "task_id": "dispatch-20260731-1030",
      "display_name": "Vendor comparison report",
      "project_dir": "/absolute/path/to/folder",
      "tracking_file": "/absolute/path/to/folder/VENDOR_TASKS.md",
      "branch": null,
      "current_task": 3,
      "total_tasks": 5,
      "phase": "verifying",
      "round": 2,
      "created_at": "2026-07-31T10:30:00",
      "updated_at": "2026-07-31T12:05:00"
    }
  ]
}
```

- `phase` is `executing`, `verifying`, `fixing`, `accepting` (Phase 3) or `blocked`. `round` is the number of the current
  or most recent verification, and 0 before the first one.
- `branch` is only for git projects; otherwise `null`.
- It is an index, not a log. Other dispatches may be listed, so edit only your own entry.

### The tracking file

1. **Header**: the goal, the user's original request in their own words, progress line, and the
   contract. The contract is the design doc or spec if there is one. If there isn't, the request
   plus the acceptance criteria in this file are the contract.
2. **Task table**: number, name, output, executor, verifier, status (`pending`, `in_progress`,
   `completed`, `failed`), rounds used.
3. **Acceptance criteria** for every task (see Phase 1).
4. **Shared constraints**: written once, pasted into every prompt.
5. **Accumulated results**: what later tasks need from finished ones.
6. **Round log** for the current task: each round's verdict, blocking issues, and what the fix
   tried. Collapse it to one line when the task passes.
7. **Decision log**: deviations from the contract, disputes settled, criteria changed and why.
8. **Open questions** for the user.

**Update both files before every agent launch and after every verdict.** That way a crash costs at
most one agent run, and the round count survives. Mirror progress in the session's own task list.

Set up unattended recovery (a scheduled agent that resumes from the index) only when the user
explicitly asks for it: it spends money with nobody watching. Remove it when the dispatch ends.

## Phase 1: Split the Work

1. **Understand the scope.** Read the relevant files, project rules (CLAUDE.md) and contract.
2. **Split into tasks.** Each task should:
   - produce a concrete result (a file, a table, a list of findings) that can be checked without
     waiting for a later task
   - be small enough for one agent, and clear enough for an agent with no background
   - leave things in a working state
3. **Write the acceptance criteria now, before anything runs.** Give each criterion a method that
   someone else can carry out. Criteria written afterwards tend to describe whatever was produced.

   | Kind of work | Example criterion | How it is checked |
   |---|---|---|
   | Code | Empty input returns `None` | Run the named test; run the earlier tests again |
   | Research | Every claim has a source that supports it | Open each cited source and compare |
   | Data | Totals match the original files | Recompute from the originals |
   | Document | Covers all required sections, no figure contradicts the source table | Section checklist; compare each figure |
   | Judgment (tone, clarity) | A new reader can state the decision and the reason | Read it cold and answer those questions |

   "High quality" is not a criterion. If you can't say how a task would be checked, split it
   differently or sharpen its goal.
4. **Order by dependency.** Tasks run strictly one after another.
5. **Pull out irreversible or outward-facing actions** (sending, publishing, deleting, paying,
   deploying). They can't sit inside a loop that retries. Subagents prepare the draft; you carry
   out the action after the work passes and the user has approved it.
6. **Show the plan**: each task with its output and how it will be verified. If the user already
   asked for dispatching, start right away; otherwise ask once before starting.

3-7 tasks is typical. Above 10, group related work.

## Phase 2: Run Each Task

### The loop

**A round is one completed verification. Each task gets at most 5 rounds, so at most 4 fixes.**

1. **Execute.** Launch an executor with the execution prompt.
2. **Verify.** Launch a *new* verifier with the verification prompt. This is round 1.
3. **Read the verdict:**
   - **PASS** → close the task and start the next one immediately. Don't use up remaining rounds.
   - **FAIL, rounds 1-4** → launch a fixer with the blocking issues, then launch another *new*
     verifier. That is the next round.
   - **FAIL, round 5** → stop. Don't launch another fix, since nothing would verify it. Go to
     "When a task fails".
   - **INCOMPLETE** (nothing is wrong, but something couldn't be checked) → not a round, and no
     fixer. Supply what was missing or change the method, then launch a new verifier.

Launch agents one at a time and wait for each result.

### Judging the verdict

- **A PASS needs evidence for every criterion.** If the verifier skipped a criterion or only says
  "looks good", the verification is incomplete.
  Treat it as INCOMPLETE.
- **A crashed or INCOMPLETE verification is not a PASS and not a round.** If it happens twice, find
  out why before trying a third time.
- **Only blocking issues cause a FAIL.** Blocking means a criterion isn't met, the contract is
  violated, or something is factually wrong or broken. Preferences and polish are suggestions: log
  them, don't loop on them.
- **If only the user can check a criterion** and everything else passes, close the task, record it
  as an open question, and list it as unverified in the final report. If a later task depends on the
  answer, ask the user before starting that task.
- **You settle disputes.** If a fixer shows evidence that an issue is wrong, check that one point.
  If the fixer is right, record the decision and pass it to the next verifier.
- **If the same issue survives two rounds in a row, stop and diagnose** before launching another
  fix. Is the criterion wrong, the contract ambiguous, the approach a dead end, or the task too
  big? Change something real in the next prompt. If only the user can answer, ask.
- **Never loosen a criterion just to get a PASS.** Change one only when it was actually wrong, and
  log the reason.

### Closing a task

1. Settle any deviation from the contract. If the contract was wrong or ambiguous, update it now,
   because later tasks will read it.
2. Append to the accumulated results what later tasks need: output paths, interfaces, formats,
   terms and conventions, key findings, traps. Not a narrative, and not a copy of the output.
3. Update the task table (including rounds used) and the index, then start the next task.

### When a task fails

After round 5, mark the task `failed` and record the remaining issues.

- **If later tasks depend on it**, stop, set the index phase to `blocked`, and keep both state files.
- **If nothing depends on it**, continue and list it as outstanding in the final report.

Report to the user: what still fails, what each fix tried, what you think the cause is, which tasks
are finished, and the decision you need. Run more rounds only if the user agrees.

## Prompts

Every subagent starts cold, so every prompt must stand on its own.

### Execution prompt

```
## Context
[What the overall effort is and why. Name the contract; deviations must be reported.]

## Prior Results
[From the accumulated results: exact paths, interfaces, formats, conventions, traps.]

## Your Task: [name]
[What to produce and where to put it.]

## Read First
- [file or source]: [why]

## Acceptance Criteria
A different agent will check these independently:
- [ ] [criterion, and how it will be checked]

## Constraints
[The shared constraints block: project rules and style, environment facts, output language, plus:
 - Stay within this task; don't do the work of other tasks
 - No git operations; don't touch unrelated files or production data
 - No sending, publishing, deleting or other irreversible actions
 - If something is ambiguous, take the most reasonable reading and say so in the report]

Check your own work against the criteria before reporting. Then report: what you produced (paths),
the decisions you made, anything that differs from the contract, and what you could not do or
confirm. Report failures as they are.
```

### Verification prompt

```
You are an independent verifier. Find out whether this work meets its criteria. You did not make
it, and you must not change it: do not edit, fix or regenerate any output. Put temporary files in
[scratch location].

## Context and Contract
[The goal, the contract, and the part of the user's original request this task covers.]

## What to Verify
[Task name, output paths, source material to compare against.]

## Acceptance Criteria
1. [criterion, and how to check it]

## Claims to Check
[The executor's or fixer's claims, kept short. These are unproven. Settled disputes, if any.]

## Issues From the Previous Round
[Round 2 onward: the blocking issues that were supposed to be fixed.]

Check every criterion yourself against the real output and sources, including ones that passed
before, since a fix can break something else. Also report any serious error the criteria missed.
Also check that nothing outside this task's scope was changed, and that earlier results this task
touched or depends on still hold (for code, rerun the earlier tests). Do not invent problems: PASS
is a perfectly good result.

Report:
- VERDICT:
  - PASS: every criterion passes and there are no blocking issues
  - FAIL: at least one blocking issue
  - INCOMPLETE: no blocking issue, but at least one criterion is CANNOT VERIFY; say what is missing
- For each criterion: PASS, FAIL or CANNOT VERIFY, with evidence (command output, quoted line,
  location, recomputed number)
- BLOCKING issues: where, what is wrong, evidence, what correct looks like
- SUGGESTIONS: optional improvements, which do not affect the verdict
```

### Fix prompt

```
## Context, Task, Criteria and Constraints
[The same as in the execution prompt.]

## Current State
[Output paths. The work already exists: correct it, don't start over unless told to.]

## Blocking Issues to Fix
[From the verifier, with evidence, and your decision on any dispute.]

## Already Tried
[Earlier fixes for these issues and why they weren't enough.]

Fix the cause of each issue, and leave the parts that already pass alone. If you believe an issue is
wrong, don't change the work to satisfy it; explain why, with evidence. Report for each issue: what
you changed, how you checked it, and anything still unresolved.
```

## Choosing Agents

Use an available agent whose description fits the task. When none clearly fits, use
`general-purpose`. Some agents may not exist in every environment.

| Work | Execute / fix | Verify |
|------|---------------|--------|
| General, documents, data | `general-purpose` | `general-purpose` |
| Research | `researcher` or `general-purpose` | `general-purpose` |
| Python code | `python-development:python-pro` | `code-documentation:code-reviewer` or `general-purpose` |
| Stubborn bug | `debugging-toolkit:debugger` | `general-purpose` |
| Slot engine code | `programmer` | `qa` |
| Slot game specs | `game-designer` | `qa` |

- The verifier needs the tools its checks require (running commands, opening web pages). Don't use
  search-only agents such as `Explore` for verification.
- An agent definition may trigger its own full workflow. When using one to check a single task, say
  so: "Check only the criteria below; do not load a QA skill or run a full audit."
- Leave `model` unset unless the user names one.

## Phase 3: Final Acceptance and Report

Each task has passed on its own. What nobody has checked yet is whether the pieces fit together, so
do that yourself:

- Compare the whole result with the user's original request. Is anything missing?
- Check across tasks: consistent numbers, terms and interfaces, no contradictions. For code, run the
  whole test suite, and try real data if that has no side effects.
- Check that nothing changed outside the scope and no stray files are left (`git status --short` in
  a repo).
- If you find a problem, send it to a fixer and then a new verifier. Your own
  first pass is round 1, and the 5-round limit applies to the acceptance as a whole.

**Clean up only after acceptance passes:**

1. Move anything worth keeping to a permanent place: decisions into the contract if it is a real
   document, open questions into the report.
2. Delete the tracking file, its ignore entry and any temporary verification files.
3. Remove this dispatch's entry from the index (not the whole file), and any recovery schedule.

If a task failed or the run stopped early, keep both state files so it can be resumed. If the user
abandons the work, clean up.

Then report in the user's language, short, result first. It must stand alone, because the tracking
file is gone:

- **Result**: finished or not, and where the output is
- **Tasks**: one line each, with rounds used (e.g. "passed in round 2") and what the fixes corrected
- **Final check**: what you ran or compared, and the outcome
- **Not verified or outstanding**: anything failed, skipped or unconfirmed
- **Decisions needed**: open questions, with enough context to answer
