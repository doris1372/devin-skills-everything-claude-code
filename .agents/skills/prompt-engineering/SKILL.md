---
name: prompt-engineering
description: Practical prompt-engineering patterns for Claude and other LLMs — structured prompts, XML delimiters, few-shot examples, chain-of-thought, and integration with MCP/Skills. Use when designing agent behavior, writing system prompts, or building LLM-facing features.
---

# Prompt Engineering

Adapted from [ThamJiaHe/claude-code-handbook](https://github.com/ThamJiaHe/claude-prompt-engineering-guide)
and Anthropic's official prompt-engineering guidance.

## When to activate

- Writing system prompts for an agent or product feature.
- Designing LLM-facing tool descriptions.
- Integrating with MCP servers or Skills — the structure of the prompt affects tool selection.
- Debugging unreliable LLM behavior — the root cause is usually the prompt, not the model.

## Core principles

### 1. Structure with XML delimiters

Claude (and most LLMs) parse XML-like tags reliably. Use them to separate:

```xml
<task>
  Summarize the meeting notes below.
</task>

<input>
  {{notes}}
</input>

<output_format>
  - One-sentence summary
  - 3 action items with owners
  - Open questions
</output_format>
```

Nesting is fine. Tag names are arbitrary; pick ones that describe the content.

### 2. Be specific about the output

Ambiguous instructions → ambiguous output. Specify:
- Format (JSON, markdown, plain text).
- Length (one sentence, under 200 words).
- Audience (technical, executive, end-user).
- What to do when uncertain (ask, guess, refuse).

### 3. Few-shot examples beat descriptions

When the desired output is non-obvious, show 2-3 examples of input → output. Keep them
representative of the real range, including edge cases.

### 4. Think step-by-step (chain of thought)

For reasoning-heavy tasks, ask the model to think through steps before answering:

```
Before giving your final answer, think through the steps in <scratchpad>.
Then give the final answer in <answer>.
```

This reliably improves accuracy on multi-step reasoning at a small latency cost.

### 5. Explicit refusal conditions

If the model should refuse some inputs, tell it when and how:

```
If the request involves X, respond with exactly: "I can't help with that."
Do not explain further.
```

Without this, models often hallucinate a workaround.

## MCP / Skills integration

When your prompt has access to tools (MCP servers, Agent Skills):

- **Describe tool purpose in plain language** — the model picks tools by matching user intent
  to tool descriptions, not by name.
- **Document when NOT to use a tool** — "Use this only when the user explicitly asks for X."
- **Keep tool names consistent** — if a tool can read and write, don't split into `read_foo`
  and `write_foo` unless permissions genuinely differ.

## Debugging unreliable prompts

If the model misbehaves:

1. **Read the prompt literally.** If a human reader would be confused, so is the model.
2. **Check for contradictions.** "Be concise" + "include all details" pull opposite directions.
3. **Add one example** of the correct behavior before adding more instructions.
4. **Test with adversarial inputs.** If the prompt breaks on empty/garbage input, it's fragile.

## Anti-patterns

- **Vague "be helpful" instructions** — doesn't constrain behavior.
- **Long lists of DOs and DON'Ts without priority** — the model can't tell which wins on conflict.
- **Hiding the task in a long preamble** — put the actual ask near the top or clearly tagged.
- **"You are an expert ..." without specifying the expertise** — this is filler, not signal.
