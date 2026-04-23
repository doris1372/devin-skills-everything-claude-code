---
name: best-practices
description: Consolidated best practices for agentic coding — prompt design, CLAUDE.md setup, hooks, safety, and git workflows. Use as a quick reference when onboarding a new project or reviewing an agent's workflow.
---

# Agentic Coding Best Practices

Distilled from [shanraisshan/claude-code-best-practice](https://github.com/shanraisshan/claude-code-best-practice)
and [awattar/claude-code-best-practices](https://github.com/awattar/claude-code-best-practices).

Most items generalize to any agentic coding tool (Claude Code, Devin, Cursor, Codex, Copilot).

## Project setup

### 1. Maintain a `CLAUDE.md` / `AGENTS.md` at the repo root

Preload project context the agent needs every session:
- Tech stack and major dependencies.
- How to install, run dev server, run tests.
- Repo conventions (branching, commit format, review process).
- Known gotchas and things to avoid.

Keep it under 200 lines. Longer files dilute signal.

### 2. Use skills / subagents, not monolithic prompts

Split reusable procedures into `SKILL.md` files under `.agents/skills/`. Each skill:
- Has one clear purpose.
- Has a `description` specific enough that the agent can tell when to activate.
- Is self-contained — no "see XYZ.md" without inlining the critical parts.

### 3. Hooks for enforcement

Lint, format, typecheck, secret-scan on `PreToolUse` / `PostToolUse` (or the equivalent
pre-commit hooks). Catch violations mechanically so the agent doesn't have to remember.

## Prompting

### 4. State the goal, not the solution

Bad: "Open `users.ts`, add a `validateEmail` function that..."
Good: "Users are seeing cryptic 500s on invalid emails. Add validation and return a clear 400."

The agent can find the file. Give it the *why*.

### 5. Constrain the blast radius

Say what the agent may and may not touch. "Only modify `src/auth/`" beats letting it roam.

### 6. Demand verifiable success criteria

Every non-trivial task needs a clear "done" check — a test, a curl command, a visual check.
Without it, the agent can't know when to stop.

## Testing & debugging

### 7. Test-first for bug fixes

- Write a failing test that reproduces the bug.
- Fix until green.
- Commit test + fix together.

### 8. Run tests from the terminal, not just CI

Fast feedback loops beat waiting for remote CI. Make `npm test` / `pytest` work locally in
under 30s for the unit suite.

### 9. When stuck, read the error output literally

Don't paraphrase errors to the agent. Paste the full stack trace. Most "mystery bugs" are
right there in line 3 of the trace.

## Git workflow

### 10. Atomic commits

Each commit does one thing. Mixing unrelated changes makes review, bisect, and revert miserable.

### 11. Commit message format

Pick a convention (Conventional Commits, simple `type: subject`) and enforce it via hook.
The agent will follow whatever it sees in `git log`.

### 12. Never `--force-push` shared branches

Rebase is fine on your own branches. On `main` or shared feature branches, it silently
destroys other people's work.

## Safety & control

### 13. Read-only mode by default for exploration

When asking the agent to investigate a codebase, constrain it to read/grep/list. Prevents
speculative edits that poison the session.

### 14. Review diffs before committing

Agents can reliably produce 500 lines of plausible code that's subtly wrong. A 30-second
diff review catches most issues.

### 15. Keep secrets out of prompts

`.env*` in `.gitignore`. Use the platform's secret management. Never paste credentials into
an agent conversation.

## Anti-patterns

- **Vibing without specs** — see `spec-driven-development` skill.
- **Over-reliance on the agent's memory** — assume it forgot; write things down.
- **Rejecting agent pushback** — when the agent says "this seems overcomplicated", listen.
  See `karpathy-principles`.
