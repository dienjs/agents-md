---
name: planning
description: "Write a comprehensive implementation plan from a spec file. Use this immediately after the thinking skill produces a spec, when the user says 'write a plan', 'create an implementation plan', 'plan this out', 'turn the spec into a plan', or when a spec file exists and the user wants to move toward implementation. Always invoke this skill when the user has a design doc or spec and needs concrete implementation steps — even if they just say 'ok, let's plan it' or 'next step'."
---

# Planning: Spec → Implementation Plan

Turn a reviewed spec into a concrete, step-by-step implementation plan that any skilled developer can follow without getting stuck.

**Announce at start:** "I'm using the planning skill to write the implementation plan."

This skill picks up where the `thinking` skill leaves off. The spec is already written and approved — your job is to translate it into actionable tasks with real code, real commands, and zero ambiguity.

## Step 1: Read the Spec

Find and read the spec file. It's usually in `docs/specs/<topic>-design.md` (produced by the thinking skill). If the user doesn't specify which spec, ask — don't guess.

Understand the full scope before touching the plan structure. If the spec covers multiple independent subsystems that weren't already broken apart, flag this now: suggest separate plans, one per subsystem, each producing working testable software on its own. Focus this plan on the first subsystem only.

## Step 2: Explore the Codebase

Before planning, understand what already exists:
- Read relevant existing files — don't plan from scratch when patterns already exist
- Check how tests are structured and run
- Note the tech stack, conventions, and directory layout in use
- Follow established patterns; don't unilaterally restructure unless the plan explicitly calls for it

## Step 3: Map File Structure

Before writing tasks, map every file that will be created or modified:

```
Files affected:
- Create: `src/feature/handler.py` — processes incoming requests
- Modify: `src/router.py:45-60` — register new routes
- Create: `tests/feature/test_handler.py` — unit tests for handler
```

Each file should have one clear responsibility. Files that change together live together. Split by responsibility, not technical layer. This structure drives the task decomposition — each task should produce self-contained, independently testable changes.

## Step 4: Write Bite-Sized Tasks

Each task covers one logical component. Each step within a task is one action (2-5 minutes):

````markdown
### Task N: [Component Name]

**Files:**
- Create: `src/feature/handler.js`
- Modify: `src/router.js:45-60`
- Test: `src/feature/handler.test.js`

- [ ] **Step 1: Write the failing test**

```js
import { handler } from './handler.js'

test('returns expected result', () => {
  expect(handler(input)).toBe(expected)
})
```

- [ ] **Step 2: Run test to verify it fails**

Run: `npx jest src/feature/handler.test.js --no-coverage`
Expected: FAIL — `Cannot find module './handler.js'`

- [ ] **Step 3: Write minimal implementation**

```js
export function handler(input) {
  return expected
}
```

- [ ] **Step 4: Run test to verify it passes**

Run: `npx jest src/feature/handler.test.js --no-coverage`
Expected: PASS — 1 test passed

- [ ] **Step 5: Commit**

```bash
git add src/feature/handler.js src/feature/handler.test.js
git commit -m "feat: add specific feature"
```
````

Follow TDD: write the test first, make it fail, then implement. Commit after each working increment.

## Step 5: Plan Document Header

Every plan must start with this exact header:

```markdown
# [Feature Name] Implementation Plan

> **For agentic workers:** Use the `executing-plans` skill to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** [One sentence — what this builds]

**Architecture:** [2-3 sentences — the approach]

**Tech Stack:** [Key technologies and libraries]

---
```

## Step 6: No Placeholders Rule

Every step must contain what the engineer actually needs. These are **plan failures** — never write them:
- "TBD", "TODO", "implement later", "fill in details"
- "Add appropriate error handling" / "handle edge cases" (without showing the code)
- "Write tests for the above" (without actual test code)
- "Similar to Task N" (repeat the actual code — engineer may read out of order)
- Steps that describe what to do without showing how
- References to types or functions defined nowhere in the plan

## Step 7: Save the Plan

Save to: `docs/plans/<feature-name>.md`

If the user specifies a different location, use that instead.

## Step 8: Self-Review

After writing the full plan, check it with fresh eyes:

1. **Spec coverage** — skim each requirement in the spec. Point to the task that implements it. List any gaps.
2. **Placeholder scan** — search for anything from the "No Placeholders" list above. Fix every instance.
3. **Type consistency** — do method signatures and property names match across tasks? A function called `clearLayers()` in Task 3 but `clearFullLayers()` in Task 7 is a bug waiting to happen.

Fix issues inline. Don't re-review — just fix and move on.

## Step 9: Execution Handoff

After saving the plan, present the execution options:

> **Plan complete and saved to `docs/plans/<feature-name>.md`. Ready to implement?**
>
> **Option 1: Inline execution** — run tasks in this session using the `executing` skill
>
> **Option 2: Manual** — you execute the plan yourself, checking off steps as you go
>
> Which approach?

## Principles

- DRY, YAGNI, TDD, frequent commits
- Exact file paths always — never relative or approximate
- Complete code in every step — if a step changes code, show the full change
- Exact commands with expected output
- An engineer with zero context on this codebase should be able to follow the plan without getting stuck
