---
name: spec-driven-development
description: Meta-prompting and context-engineering workflow that fights "context rot". Use when tackling any non-trivial feature — extract a clear spec first, produce a plan, then execute, rather than diving straight into code.
---

# Spec-Driven Development (GSD-style)

Adapted from [gsd-build/get-shit-done](https://github.com/gsd-build/get-shit-done) — a
light-weight meta-prompting and context-engineering system that "solves context rot: the
quality degradation that happens as the context window fills up".

## The core idea

Other spec-driven tools (BMAD, SpecKit, Taskmaster) often add enterprise ceremony — sprint
points, stakeholder syncs. GSD pushes the complexity into the *system* instead of the workflow.
You describe what you want; the system extracts a spec, plans, and executes with verification.

## When to use

Activate this skill whenever a task is:
- Non-trivial (more than a single-file tweak).
- Likely to span multiple edit/verify rounds.
- Ambiguous in requirements.

Skip for truly trivial fixes (typos, single-line changes).

## Workflow

### 1. Extract a spec *before* writing code

Ask the user clarifying questions until you can answer:
- **What** needs to exist when this is done?
- **Why** — what user problem does it solve?
- **Constraints** — stack, performance, compatibility, deadlines.
- **Out of scope** — what we're explicitly NOT doing.

Present the spec back in chunks short enough to digest. Get approval before planning.

### 2. Produce a plan, not code

Break the spec into tasks that are:
- **Bite-sized** (2-5 minutes of focused work each).
- **Verifiable** — each task has an explicit success check.
- **Ordered** — later tasks depend on earlier ones, not the reverse.

Example task entry:

```
Task: Add input validation to POST /api/users
Files: src/routes/users.ts, src/validators/user.ts
Verify: curl with invalid email returns 400 with error details
```

### 3. Execute with verification loops

For each task:
1. Implement the minimum needed.
2. Run the verification check.
3. If it fails, analyze — don't blindly retry. Ask if stuck.
4. Commit, then move to the next task.

### 4. Fight context rot proactively

Long sessions degrade. Mitigate:
- Keep a running plan document — re-read it when context feels fuzzy.
- Summarize completed work into a short progress note before moving on.
- Resist adding scope mid-implementation. New ideas → back to step 1.

## Quality gates

GSD emphasizes built-in gates that catch real problems:
- **Schema/contract checks** — API shapes, DB types match the spec.
- **Test-first where it pays off** — bugs get a repro test; features get acceptance criteria.
- **Scope check** — every change traces to a task in the plan.

## Anti-patterns to avoid

- **"Vibecoding"**: describing vaguely, hoping AI fills the gaps. Produces garbage that falls apart at scale.
- **Enterprise roleplay**: fake sprint ceremonies, story points. Adds ritual, not quality.
- **Planning in the agent's head**: write the plan down; re-reading the plan is how you fight context rot.
