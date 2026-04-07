---
name: init
description: "Initialize base AI agent files for a project. Creates AGENTS.md with common agent rules, and generates docs/ai/rules/ARCHITECTURE.md and docs/ai/rules/CONVENTIONS.md based on the current state of the project. Use when the user says 'init', 'initialize agents', 'setup agents', 'create AGENTS.md', or wants to bootstrap AI agent configuration for a project."
---

# Init: Bootstrap AI Agent Files for Project

Analyze the current project and generate foundational AI agent documentation: `AGENTS.md`, `docs/ai/rules/ARCHITECTURE.md`, and `docs/ai/rules/CONVENTIONS.md`.

**Announce at start:** "I'm using the init skill to bootstrap AI agent files for this project."

## Step 1: Explore the Project

Read the project thoroughly before writing anything:

- Identify the root directory, package managers, and config files (`package.json`, `pyproject.toml`, `Cargo.toml`, `go.mod`, `Makefile`, etc.)
- Scan directory structure: `src/`, `app/`, `lib/`, `tests/`, `docs/`, `scripts/`, etc.
- Detect tech stack: languages, frameworks, databases, runtimes, build tools, test runners
- Read key source files to understand patterns: naming conventions, module structure, code style
- Check for existing linters/formatters: `.eslintrc`, `.prettierrc`, `ruff.toml`, `biome.json`, etc.
- Read existing docs if present: `README.md`, `CONTRIBUTING.md`, `docs/`, `CLAUDE.md`, `AGENTS.md`
- Skim recent git history if available (`git log --oneline -20`) to understand areas of active work

## Step 2: Generate `docs/ai/rules/ARCHITECTURE.md`

Create or update `docs/ai/rules/ARCHITECTURE.md` based on what you discovered. Tailor the content entirely to the actual project — do not invent sections for technology that isn't present.

Structure:

```markdown
# Architecture

> AI agents should read this file to understand the project's structure before making changes.

## Overview
[1-3 sentences: what this project is and does]

## Tech Stack
[Bullet list of languages, frameworks, runtimes, databases, build tools actually in use]

## Directory Structure
[Annotated tree of top-level directories and key subdirectories]

## Key Modules / Components
[For each major area: purpose, what it owns, what it does NOT own]

## Data Flow
[Only if meaningful: how data moves through the system — request lifecycle, event flow, etc.]

## External Dependencies
[Only if meaningful: external services, APIs, or infrastructure the project depends on]

## Constraints & Invariants
[Rules that must always hold — e.g., "all DB access goes through the repository layer"]
```

Omit any section that doesn't apply. Add sections the project actually needs.

## Step 3: Generate `docs/ai/rules/CONVENTIONS.md`

Create or update `docs/ai/rules/CONVENTIONS.md` based on actual code patterns found. Ground every rule in what exists — don't invent conventions that aren't practiced.

Structure:

```markdown
# Code Conventions

> AI agents must follow these conventions when reading or modifying code in this project.

## Naming
[Variables, functions, files, classes — with examples from the actual codebase]

## File & Module Organization
[Where new files go, how modules are split, import ordering]

## Code Style
[Formatting rules enforced by tools; indentation, line length, quote style, etc.]

## Testing
[Test location, naming pattern, test runner command, what must be tested]

## Error Handling
[How errors are represented and surfaced — exceptions, Result types, error codes, etc.]

## Comments & Documentation
[When to comment, docstring format, what NOT to document]

## Git & Commits
[Branch naming, commit message format, PR conventions — only if established]

## Language-Specific Rules
[Patterns specific to the detected language(s) — e.g., async/await usage, type annotations, etc.]
```

Omit sections that don't apply. Add sections for patterns that are strongly present.

## Step 4: Generate `AGENTS.md`

Create or update `AGENTS.md` at the project root. This is the agent's entry point — it must be concise and link to the deeper docs.

```markdown
# AGENTS.md

> Rules and context for AI agents working in this project.
> Read this file before making any changes.

## Start Here

1. Read [Architecture](docs/ai/rules/ARCHITECTURE.md) — understand the project structure
2. Read [Conventions](docs/ai/rules/CONVENTIONS.md) — follow the established code patterns

## Core Rules

- **Understand before changing.** Read relevant files before editing. Do not guess at structure.
- **Follow existing patterns.** Match the style, structure, and conventions already in the codebase. Do not introduce new patterns without discussion.
- **Minimal footprint.** Only change what is needed to complete the task. Do not refactor, rename, or reorganize beyond the scope of the request.
- **No speculative code.** Do not add features, abstractions, or configurations for hypothetical future needs. Build only what was asked.
- **Verify before committing.** Run tests and linters before marking work complete. Do not commit broken code.
- **Respect boundaries.** Each module has a defined responsibility. Do not reach across boundaries or bypass established interfaces.
- **Ask, don't guess.** If a requirement is ambiguous or a decision could go multiple ways, ask rather than assuming.

## Working in This Codebase

- Tests: [describe how to run tests — fill in after reading project]
- Lint/Format: [describe lint/format commands — fill in after reading project]
- Build: [describe build command — fill in after reading project]

## What AI Agents Should NOT Do

- Modify CI/CD pipelines, deployment configs, or infrastructure without explicit instruction
- Add dependencies without discussing trade-offs first
- Push to `main` or `master` directly
- Delete files or directories without confirmation
- Commit secrets, credentials, or environment-specific values
```

After writing: replace the bracketed placeholders in the "Working in This Codebase" section with real commands from what you discovered in Step 1.

## Step 5: Self-Review

After writing all three files, review them together:

1. **Accuracy** — does ARCHITECTURE.md reflect what you actually found in the code?
2. **Convention grounding** — are CONVENTIONS.md rules based on observed patterns, not invented ones?
3. **Link integrity** — do the links in AGENTS.md point to the correct file paths?
4. **Placeholder check** — remove all `[fill in after reading project]` brackets; replace with real values or omit the line
5. **Redundancy** — each file should be self-contained; don't copy large blocks between files

## Step 6: Report

Tell the user what was created and what they should review:

> **Init complete.** Created/updated:
> - `AGENTS.md` — agent entry point with core rules
> - `docs/ai/rules/ARCHITECTURE.md` — project architecture overview
> - `docs/ai/rules/CONVENTIONS.md` — code conventions
>
> **Review recommended:** Verify the "Working in This Codebase" commands and any architecture decisions I may have inferred incorrectly from the code.

## Principles

- Ground every claim in what you actually read — never invent conventions or architecture
- Omit sections that don't apply; a short accurate doc beats a long padded one
- AGENTS.md is an entry point, not an encyclopedia — keep it scannable
- If files already exist, update them rather than overwriting wholesale — preserve sections that are accurate
