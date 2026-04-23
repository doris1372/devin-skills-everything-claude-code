---
name: repomix-usage
description: How to pack a full codebase into a single AI-friendly markdown/XML file using Repomix. Use when you need to feed an entire project to an LLM with a large context window, or share a repo snapshot for code review.
---

# Repomix: Pack a Codebase for AI Context

[Repomix](https://repomix.com/) is a CLI that packs an entire repo into one
AI-friendly file (XML, Markdown, or plain). Useful when:

- An LLM has a large context window and you want to feed the whole project at once.
- You need a shareable snapshot of a repo for code review or handoff.
- You want a grep-friendly single-file view of a small project.

Repo: <https://github.com/yamadashy/repomix>

## Install

```bash
# One-off via npx (no install)
npx repomix

# Global install
npm install -g repomix
# or
brew install repomix
```

## Basic usage

```bash
# Pack current repo into repomix-output.xml (default)
repomix

# Output as Markdown
repomix --style markdown

# Pack a specific directory
repomix path/to/dir

# Include only specific files
repomix --include "src/**/*.ts,**/*.md"

# Exclude patterns (on top of .gitignore)
repomix --ignore "**/*.log,tmp/"

# Pack a remote GitHub repo
repomix --remote user/repo
repomix --remote user/repo --remote-branch main

# Split large output into 1MB chunks
repomix --split-output 1mb
```

## Token-budget-aware options

```bash
# Strip comments and empty lines to save tokens
repomix --remove-comments --remove-empty-lines

# Tree-sitter-based compression — extracts function/class signatures
# without bodies. Big token savings on large codebases.
repomix --compress
```

Repomix reports per-file and total token counts in its summary, so you can see
if you'll fit in the target context window.

## Safety features

- **`.gitignore` respected by default.**
- **Secretlint integration** — scans for API keys, credentials, and common secret
  patterns before packing. Refuses to emit detected secrets unless explicitly overridden.
- **Security-focused** — always review the output before sending to a third-party LLM.

## Common workflows

### Fit a project into a large-context LLM
```bash
repomix --style markdown --compress --remove-comments -o snapshot.md
# Feed snapshot.md to the model
```

### Ask questions about a remote project without cloning
```bash
repomix --remote org/repo --compress -o snapshot.md
```

### Prepare a code-review digest for a PR branch
```bash
# From the PR branch, after rebasing onto main:
repomix --include "$(git diff --name-only main...HEAD | tr '\n' ',')" -o pr-review.md
```

## Integration with this skills repo

When asking an AI agent to review a project end-to-end, prefer:

1. `repomix --compress -o snapshot.md` to build a compact snapshot.
2. Attach `snapshot.md` along with the relevant `SKILL.md` files.

The compressed snapshot plus targeted skills is usually more effective than
letting the agent re-crawl the repo every session.
