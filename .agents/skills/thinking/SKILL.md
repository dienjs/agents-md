---
name: thinking
description: "Explores user intent, requirements, and design through dialogue, producing a reviewed spec file. Use this when the user explicitly invokes /thinking, asks for a spec or design doc, or wants to think through a non-trivial change before any implementation begins."
---

# Thinking Through Ideas Into Designs

Turn ideas into fully formed designs through collaborative dialogue before writing any code.

This skill produces one thing: a reviewed, approved spec file. It does not write code, scaffold projects, or invoke implementation steps. The spec is the output — full stop.

## Steps

1. **Explore project context** — read files, docs, recent commits to understand what exists
2. **Ask clarifying questions** — one at a time. Understand purpose, constraints, and success criteria. Prefer multiple-choice questions. If the idea spans multiple independent subsystems, flag this early: identify the independent pieces, how they relate, and what order to build them in. Then focus the rest of this process on the first sub-project only.
3. **Propose 2-3 approaches** — with trade-offs and your recommendation
4. **Present design** — section by section, scaled to complexity. Check in after each section. Cover what's relevant — at minimum the approach and key decisions; add architecture, data flow, error handling, or testing sections only where the complexity warrants it.
5. **Write design doc** — save to `docs/specs/<topic>-design.md`
6. **Spec self-review** — scan for placeholders, contradictions, ambiguity, scope creep. Fix inline.
7. **User review gate** — ask the user to review the spec. The spec is the final deliverable. Stop here.

## Principles

- One question per message — don't stack questions
- Always propose alternatives before recommending one path
- YAGNI: strip unnecessary features from every design
- Design for isolation: each component has one clear purpose, communicates through well-defined interfaces, and can be understood and tested independently
- In existing codebases: follow existing patterns; improve code you're touching only when it directly serves the current goal
