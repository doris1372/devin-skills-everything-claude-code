---
name: agentic-methodology
description: Full agentic software-development methodology — brainstorm → design → plan → subagent-driven execution → TDD → review. Use for any multi-hour feature where you want the agent to work autonomously without deviating from intent.
---

# Agentic Development Methodology (Superpowers-style)

Adapted from [obra/superpowers](https://github.com/obra/superpowers) — "a complete software
development methodology for coding agents, built on composable skills".

## Core principle

When the agent sees you want to build something, **it doesn't jump into code**. It steps back
and teases out a spec first. Then design, then plan, then execute. Skills trigger automatically
at each phase.

## The 7-phase workflow

### 1. Brainstorming (before any code)

- Refine rough ideas through clarifying questions.
- Explore alternatives — don't lock in the first option.
- Present the design in sections short enough to validate.
- Save the approved design as a document.

### 2. Use git worktrees (isolated workspace)

After design approval:
- Create an isolated workspace on a new branch (git worktree).
- Run project setup (install, migrations).
- Verify a clean test baseline before adding anything.

### 3. Write a plan

Break work into **bite-sized tasks (2-5 minutes each)**. Every task has:
- Exact file paths to edit.
- Complete code or diff-level intent.
- Explicit verification steps.

The plan must be clear enough for *"an enthusiastic junior engineer with poor taste, no
judgement, no project context, and an aversion to testing"* to follow.

### 4. Subagent-driven execution

Dispatch a **fresh subagent per task** with two-stage review:
1. **Spec compliance** — did the task do exactly what the plan said?
2. **Code quality** — is it clean, tested, idiomatic?

Fresh subagents per task prevents context rot from bleeding between tasks.

### 5. Test-Driven Development (RED-GREEN-REFACTOR)

Strict enforcement:
- Write failing test first. Watch it fail.
- Write minimum code to pass. Watch it pass.
- Refactor with tests green.
- **Delete code written before tests** — it wasn't driven by a test.

### 6. Code review between tasks

Review against the plan. Report issues by severity:
- **Critical** — block progress until fixed.
- **Major** — fix before merge.
- **Minor** — noted, can ship.

### 7. Finishing the branch

When tasks complete:
- Verify full test suite passes.
- Present options: merge / open PR / keep for more work / discard.
- Clean up the worktree.

## Principles enforced throughout

- **True red/green TDD** — no "tests written after" cheating.
- **YAGNI** — You Aren't Gonna Need It. Don't build speculatively.
- **DRY** — but only once you see the second instance; don't abstract prematurely.

## When to use this skill

- Multi-hour or multi-day features.
- When you want the agent to work autonomously for long stretches.
- Refactors with non-trivial blast radius.

Skip for small fixes or trivial changes where the overhead isn't worth it.

## Related skills

- `tdd-workflow` — the RED-GREEN-REFACTOR specifics.
- `spec-driven-development` — spec-extraction layer.
- `karpathy-principles` — surgical-change discipline during execution.
