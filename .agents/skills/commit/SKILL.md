---
name: commit
description: "Handle git commits by splitting changes into separate conventional commits by type and scope. Use this when the user says 'commit', 'commit my changes', 'make a commit', 'split commits', 'commit by type', 'commit by scope', or wants to commit staged/unstaged changes following conventional commit format. Always invoke this skill whenever the user wants to commit code — even a simple 'commit this' — because it ensures commits are properly typed, scoped, and split into logical units rather than one big blob commit."
---

# Commit: Split Changes into Conventional Commits

Analyze all changes (staged and unstaged), group them by conventional commit type and scope, then create one focused commit per group.

**Announce at start:** "I'm using the commit skill to split and commit your changes."

## Conventional Commit Types

| Type | When to use |
|------|-------------|
| `feat` | New feature or capability added |
| `fix` | Bug fix or correction |
| `refactor` | Code restructured without behavior change |
| `docs` | Documentation only (README, comments, docstrings) |
| `test` | Tests added or modified |
| `chore` | Tooling, config, dependencies, build scripts |
| `style` | Formatting, whitespace, linting (no logic change) |
| `perf` | Performance improvement |

## Step 1: Understand the Full Changeset

Run these to get a complete picture:

```bash
git status
git diff HEAD
git diff --cached
```

Read through every changed file. For each, note:
- What changed (new feature, bug fix, config update, etc.)
- Which module or component it belongs to (the scope)

If the user has already described what they want committed, factor that into your analysis.

## Step 2: Group Changes by Type + Scope

Group files into logical commit units. Each group = one commit. The goal is that each commit, read in isolation, is coherent and complete.

**Splitting rules:**
- Changes with different types go in different commits (a fix and a feat are always separate)
- Changes in clearly different scopes can be split even within the same type, but only when it improves clarity — don't over-split
- Test files follow the code they test: a `test` commit for new tests, but if tests were added alongside a feature, they can go together as `feat`
- Config/dependency changes get their own `chore` commit unless they're a direct prerequisite for a specific feature (then bundle them)
- Don't split changes that are genuinely interdependent — a migration file and the code that uses it belong together

**Determining scope:**
- Use the directory name, module name, or component name: `auth`, `api`, `ui`, `db`, `config`
- For repo-level changes (CI, root config), omit scope or use `ci` / `root`
- Keep scope short (1-2 words), lowercase, hyphenated

**Example groupings:**

```
Changed files:
  src/auth/login.py       → fix(auth): ...
  src/auth/tests.py       → fix(auth): ... (bundle with above — same scope+type)
  src/api/routes.py       → feat(api): ...
  docs/README.md          → docs: ...
  .github/workflows/ci.yml → chore(ci): ...
```

## Step 3: Present the Plan

Before committing anything, show the user the proposed commit plan:

```
Proposed commits:

1. fix(auth): fix token expiry check
   Files: src/auth/login.py, src/auth/tests.py

2. feat(api): add user profile endpoint
   Files: src/api/routes.py, src/api/handlers.py

3. docs: update README with new endpoints
   Files: docs/README.md

4. chore(ci): add lint step to workflow
   Files: .github/workflows/ci.yml

Proceed? (or let me know if you want to adjust any grouping)
```

Wait for confirmation. If the user wants adjustments, revise and re-present. Don't commit until they approve.

## Step 4: Write Commit Messages

For each commit, write a message following conventional commit format:

```
type(scope): short imperative description

Optional body: explain WHY if it's not obvious from the title.
Only add a body when the change needs context a future reader would want.
```

**Good messages:**
- `fix(auth): correct token expiry comparison to use UTC`
- `feat(api): add GET /users/:id profile endpoint`
- `chore(deps): upgrade axios to 1.6.0 for security patch`

**Bad messages:**
- `fix: fixed stuff`
- `feat(api): added some things to the api routes file`
- `update files`

Keep the subject line under 72 characters. Use imperative mood ("add", "fix", "remove" — not "added", "fixes", "removed").

## Step 5: Stage and Commit Each Group

For each group in order:

```bash
# Stage exactly the files for this commit
git add <file1> <file2> ...

# Verify only the right files are staged
git diff --cached --name-only

# Commit
git commit -m "type(scope): description"
```

If a file has mixed changes (some belong in this commit, some in another), use `git add -p` to stage hunks selectively. Mention this to the user if it comes up — don't silently skip content.

Never use `git add .` or `git add -A` — always name specific files or use `-p` for partial staging.

## Step 6: Confirm and Report

After all commits are done:

```
Done! Created N commits:

  abc1234  fix(auth): correct token expiry comparison
  def5678  feat(api): add GET /users/:id profile endpoint
  ghi9012  docs: update README with new endpoints
  jkl3456  chore(ci): add lint step to workflow

To push: git push
```

Show the short SHA for each commit so the user can reference them.

## Edge Cases

**Nothing staged, nothing unstaged:** Tell the user there's nothing to commit.

**Only one logical change:** Still use conventional commit format. One commit is fine — don't split for the sake of splitting.

**Merge conflicts or detached HEAD:** Stop and explain the state. Don't commit in a broken repo state.

**User says "just commit everything as one":** Respect their preference — use one conventional commit that accurately describes the overall change. Suggest a type and let them confirm.

**Large refactor touching many files:** A single `refactor(scope): description` is often cleaner than 12 micro-commits. Use judgment — ask the user if unsure.
