---
name: design-systems
description: Use pre-built DESIGN.md files (Stripe, Linear, Notion, Apple, Airbnb, Figma style) to generate UI in a recognizable brand style. Activate when building or redesigning a frontend and you want a coherent visual system without designing from scratch.
---

# Design Systems via DESIGN.md

Inspired by [VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md) — a
collection of 55+ ready-made `DESIGN.md` files distilling the visual systems of companies like
**Stripe, Linear, Notion, Apple, Airbnb, Figma, Spotify, Uber**.

## Why this works

UI-generation quality from LLMs is bottlenecked by design intent. A `DESIGN.md` file gives
the agent a compact, explicit visual system: color palette, typography scale, spacing rhythm,
radius/shadow tokens, component patterns. With it, generated UI becomes coherent and
brand-adjacent instead of generic.

## Workflow

### 1. Pick a starting design system

Browse <https://github.com/VoltAgent/awesome-design-md>. Each folder contains:
- `DESIGN.md` — the system specification (tokens, rules, do's/don'ts).
- `preview.html` / `preview-dark.html` — visual reference.

Popular starting points:
- **Linear** — clean, monochromatic, subtle motion.
- **Stripe** — vibrant gradients, rounded surfaces, high-contrast CTAs.
- **Notion** — neutral, typographic, generous whitespace.
- **Apple** — SF-like typography, glass surfaces, restrained color.

### 2. Drop it into the project

```bash
curl -L -o DESIGN.md \
  https://raw.githubusercontent.com/VoltAgent/awesome-design-md/main/design-md/<vendor>/DESIGN.md
```

Commit it at the repo root or under `docs/`.

### 3. Reference it in the agent's context

Before any UI task, the agent should:
- Read `DESIGN.md` in full.
- Treat tokens (colors, spacing, radii) as canonical — do not introduce ad-hoc values.
- Match component patterns shown in `DESIGN.md` rather than inventing new ones.

### 4. Generate UI

When prompting for UI work, include:

```
Follow the design system in DESIGN.md exactly.
- Use only colors, spacings, and radii defined there.
- If a pattern isn't covered, follow the nearest analogous pattern in DESIGN.md.
- Ask before introducing a new token.
```

## Customizing the system

- Start from the closest vendor to your brand.
- Rename tokens to your product's vocabulary (e.g. `--brand-500` instead of `--stripe-indigo-500`).
- Trim patterns you won't use. A focused `DESIGN.md` works better than a kitchen-sink one.
- Keep the file under ~300 lines. Beyond that, agents start missing rules.

## Extracting a system from an existing site

If you love a site's look that isn't in the repo:
1. Screenshot the key screens (list, detail, form, empty state).
2. Feed the screenshots to a multimodal model and ask for a `DESIGN.md` in the style of the
   awesome-design-md entries.
3. Iterate — the first draft usually misses edge cases (error states, focus rings, disabled
   styles). Ask the model to fill them in.

## Anti-patterns

- **Mixing two design systems** — you get visual incoherence, not "best of both".
- **Letting the agent invent colors per screen** — leads to drift; enforce tokens.
- **Overriding the system for "just this one button"** — once started, never stops.
