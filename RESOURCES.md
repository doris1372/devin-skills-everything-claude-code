# Community Resources — Claude Code Ecosystem

Curated catalog of upstream resources adapted or referenced in this repo. Some are fully
adapted into `.agents/skills/`; others are linked because they're not directly portable to
Devin (e.g. Claude Code plugins that depend on Claude-Code-specific hooks).

## 1 — Philosophy & Commands

### claude-code-best-practice
- **Repo:** <https://github.com/shanraisshan/claude-code-best-practice>
- **Alt:** <https://github.com/awattar/claude-code-best-practices>
- Practical guide to agentic coding — prompt design, `CLAUDE.md` setup, hooks, testing,
  git workflows, safety.
- **Adapted to:** [`best-practices`](.agents/skills/best-practices/SKILL.md) skill.

### Get Shit Done
- **Repo:** <https://github.com/gsd-build/get-shit-done>
- Meta-prompting, context engineering, and spec-driven development for Claude Code, Codex,
  Cursor, Windsurf, Gemini CLI, etc. Fights "context rot".
- **Adapted to:** [`spec-driven-development`](.agents/skills/spec-driven-development/SKILL.md) skill.

## 2 — Memory & Context

### claude-mem
- **Repo:** <https://github.com/thedotmack/claude-mem>
- Claude Code plugin that gives Claude persistent memory via SQLite + Chroma + lifecycle hooks.
- **Not adapted** — tightly coupled to Claude Code's hook system. Devin has a built-in
  equivalent: it automatically suggests creating/updating `SKILL.md` files and Knowledge
  notes when it learns something new. See
  <https://docs.devin.ai/product-guides/skills#devin-suggests-skills-automatically>.

### Karpathy-Inspired Claude Code Guidelines
- **Repo:** <https://github.com/ddesmond/andrej-karpathy-skills>
- Four principles derived from [Andrej Karpathy's observations](https://x.com/karpathy/status/2015883857489522876)
  on LLM coding pitfalls (wrong assumptions, overcomplication, collateral edits, weak goals).
- **Adapted to:** [`karpathy-principles`](.agents/skills/karpathy-principles/SKILL.md) skill.

## 3 — Tools

### Superpowers
- **Repo:** <https://github.com/obra/superpowers>
- Agentic skills framework + full SDLC methodology (brainstorm → design → plan →
  subagent-driven execution → TDD → review). Installable as a plugin for Claude Code,
  Cursor, Codex, Gemini CLI, Copilot.
- **Adapted to:** [`agentic-methodology`](.agents/skills/agentic-methodology/SKILL.md) skill
  (methodology portion).

### Repomix
- **Repo:** <https://github.com/yamadashy/repomix>
- **Site:** <https://repomix.com/>
- CLI that packs a whole codebase into one AI-friendly file (XML/Markdown/plain). Git-aware,
  Secretlint-scanned, token-counting, tree-sitter compression.
- **Adapted to:** [`repomix-usage`](.agents/skills/repomix-usage/SKILL.md) skill (how to use it).

### Prompt Engineering Guide (claude-code-handbook / ClaudeForge)
- **Repo:** <https://github.com/ThamJiaHe/claude-prompt-engineering-guide>
- **Live app:** <https://claudeforge.vercel.app>
- Comprehensive guide for writing Claude prompts with MCP, Skills, and Superpowers
  integration. Auto-updated weekly by an AI agent.
- **Adapted to:** [`prompt-engineering`](.agents/skills/prompt-engineering/SKILL.md) skill.

## 4 — Collections & Catalogs

### Awesome Claude Code
- **Repo:** <https://github.com/hesreallyhim/awesome-claude-code>
- Curated list of skills, hooks, slash-commands, agent orchestrators, applications, and
  plugins for Claude Code. The main entry point for discovery.
- **Not adapted** (it's a link catalog). Reference directly when exploring.

### Agent Skills by Anthropic
- **Repo:** <https://github.com/anthropics/skills>
- **Spec:** <https://agentskills.io> / <https://github.com/agentskills/agentskills>
- Official Anthropic repository of Agent Skills — the open standard this repo follows.
  Contains reference `SKILL.md` files for creative, technical, and enterprise workflows.
- **Not adapted** — instead, the skills in this repo conform to the same spec, so they're
  portable between any tool that implements Agent Skills.

### Awesome Claude Code Subagents
- **Repo:** <https://github.com/VoltAgent/awesome-claude-code-subagents>
- 100+ specialized Claude Code subagents for specific development use cases.
- **Not adapted** — Devin doesn't have a 1:1 equivalent of Claude Code subagents. Useful as
  inspiration when designing your own subagent-like workflows via skills + parallel child
  sessions.

### Awesome DESIGN.md
- **Repo:** <https://github.com/VoltAgent/awesome-design-md>
- 55+ ready-made `DESIGN.md` files distilling the visual systems of Stripe, Linear, Notion,
  Apple, Airbnb, Figma, Spotify, Uber, etc.
- **Adapted to:** [`design-systems`](.agents/skills/design-systems/SKILL.md) skill
  (how to use DESIGN.md files in a project).

---

## Adaptation summary

| Upstream resource | Adapted skill |
|---|---|
| claude-code-best-practice | [`best-practices`](.agents/skills/best-practices/SKILL.md) |
| Get Shit Done | [`spec-driven-development`](.agents/skills/spec-driven-development/SKILL.md) |
| Karpathy Guidelines | [`karpathy-principles`](.agents/skills/karpathy-principles/SKILL.md) |
| Superpowers | [`agentic-methodology`](.agents/skills/agentic-methodology/SKILL.md) |
| Repomix | [`repomix-usage`](.agents/skills/repomix-usage/SKILL.md) |
| Prompt Engineering Guide | [`prompt-engineering`](.agents/skills/prompt-engineering/SKILL.md) |
| Awesome DESIGN.md | [`design-systems`](.agents/skills/design-systems/SKILL.md) |
| claude-mem | — (not portable to Devin) |
| Awesome Claude Code | — (link catalog) |
| Anthropic `skills` | — (reference format; this repo conforms to the spec) |
| Awesome Claude Code Subagents | — (inspiration only) |

Plus the 8 skills already adapted from
[worldflowai/everything-claude-code](https://github.com/worldflowai/everything-claude-code) —
see [README.md](README.md).
