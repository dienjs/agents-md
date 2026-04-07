---
name: executing
description: "Execute an implementation plan task-by-task, tracking progress with checkboxes and TodoWrite. Use this immediately after the planning skill produces a plan, when the user says 'execute the plan', 'implement this', 'start coding', 'run the plan', 'let's build it', 'go ahead and implement', or when a plan file in docs/plans/ exists and the user wants it implemented. Always invoke when a plan doc or checklist exists and the user is ready to move to implementation — even if they just say 'ok let's go' or 'start'."
---

# Executing: Plan → Working Code

Turn a written implementation plan into working, committed code — task by task, step by step.

**Announce at start:** "I'm using the executing skill to implement this plan."

This skill picks up where the `planning` skill leaves off. The plan is already written — your job is to follow it faithfully, verify each step, and stop when something doesn't add up.

## Step 1: Load the Plan

Find and read the plan file. It's usually in `docs/plans/<feature-name>.md` (produced by the planning skill). If the user doesn't specify which plan, list available plans in `docs/plans/` and ask — don't guess.

Read the whole plan before writing a single line of code. Understand the full scope: the goal, architecture, tech stack, and all tasks.

## Step 2: Review Critically

After reading, pause and assess before starting:

- Are any steps ambiguous or incomplete? (Missing code, unclear commands, undefined types)
- Does the order of tasks make sense? Would Task 3 fail because Task 5 hasn't run yet?
- Are there dependencies or environment requirements that aren't met?
- Is the plan missing a step that you know will be needed?

**If you have concerns:** Raise them with the user now, before writing any code. Be specific — quote the plan step, explain the issue, and propose a resolution. Don't start and then get stuck halfway.

**If the plan looks solid:** Proceed directly to Step 3.

## Step 3: Set Up Your Workspace

Before touching any code:

- Confirm you're **not on `main` or `master`**. If you are, stop and ask the user which branch to work on — never start implementation on a protected branch without explicit consent.
- Verify the environment is ready: dependencies installed, build tools available, tests runnable.

## Step 4: Create a Task List

Use TodoWrite to create one entry per top-level task from the plan. This gives the user visibility into overall progress and ensures nothing gets dropped.

Mark the first task as `in_progress` before starting it. Keep exactly one task in_progress at a time.

## Step 5: Execute Tasks

For each task, work through its steps one at a time:

### Following steps exactly

The plan's steps are authoritative — follow them in order. Each step was written with a specific reason; don't skip steps because they seem obvious, and don't reorder them.

When a step says to write code, write exactly that code (or functionally equivalent code if the plan's snippet is a sketch). When a step says to run a command, run it and check the output against the expected result.

### TDD steps

Plans typically follow a test-first sequence:

1. Write the test
2. Run it — expect it to **fail** (if it passes, something is wrong; stop and investigate)
3. Write the implementation
4. Run the test again — expect it to **pass**
5. Commit

Don't skip the failing-test step. Seeing a test fail first proves the test is actually testing something real.

### Verifying commands

When a step includes `Expected:` output, compare the actual output carefully. If the actual output differs from expected:

- Minor differences (whitespace, version numbers, timestamps) are usually fine
- Substantive differences (wrong exit code, test counts off, different error message) mean something went wrong — stop and diagnose before continuing

### Committing

Commit after each task as the plan specifies. Small, frequent commits make it easy to bisect problems. Use the commit message the plan provides (or an equivalent that accurately describes the change).

### Updating checkboxes

As you complete each step in the plan, update `- [ ]` to `- [x]` in the plan file. This gives the user a live progress view and makes it easy to resume if the session is interrupted.

## Step 6: When to Stop and Ask

**Stop immediately and ask for help when:**

- A test fails repeatedly and you can't figure out why
- A command produces an error that the plan doesn't address
- A file or dependency referenced in the plan doesn't exist
- An instruction is ambiguous enough that you'd be guessing
- The environment is missing something the plan assumes is present

**Don't push through blockers by guessing.** A wrong guess mid-plan can corrupt state that's hard to undo. Stop, describe what you tried, quote the exact error, and ask.

**Don't ask about things the plan clearly specifies.** If the plan says to use a particular API or pattern, use it — don't ask for permission.

## Step 7: Finish Up

When all tasks are done and all tests pass:

1. Run the full test suite one final time to confirm nothing regressed
2. Do a quick review: does the implementation match the plan's stated goal?
3. Report to the user:

> **Implementation complete.**
>
> All N tasks done. Test suite passing. Changes committed on `<branch-name>`.
>
> **What was built:** [one sentence summary of what was implemented]
>
> **Next steps:** [merge to main, open PR, deploy, or whatever the plan's context suggests]

## Principles

- Follow the plan steps in order — don't improvise or skip
- Verify every command output against expected results
- Commit after each working increment, not at the end
- Stop and ask rather than guess when blocked
- Keep one task in_progress at a time in TodoWrite
- Update plan checkboxes as you go
- Never implement on main/master without explicit user consent
