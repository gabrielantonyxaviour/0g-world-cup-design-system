# 0G World Cup — Design System Source

This repository contains **only** the design system, brand identity, content requirements, and visual assets for 0G World Cup. It deliberately contains **no frontend implementation code** — no JSX, no CSS, no component source — so that a design tool can generate a UI from first principles without inheriting or getting anchored to an existing (and currently unsatisfying) implementation.

Use this repo as the single source of truth when generating a new design system and page designs for 0G World Cup.

## What's in here

- [`BRAND.md`](./BRAND.md) — what the product is, who it's for, why it exists, voice and tone
- [`TOKENS.md`](./TOKENS.md) — the current color palette, typography, spacing, and radius system (starting point, not gospel — a genuine redesign may revise these)
- [`COMPONENT-INVENTORY.md`](./COMPONENT-INVENTORY.md) — the shadcn/ui setup and the recurring UI patterns the product needs, described by purpose and behavior, not by code
- [`PAGES.md`](./PAGES.md) — every route in the product, its job, and the content/data it must present
- [`assets/`](./assets) — logo and real product photography/screenshots to ground visual generation in the actual subject matter (football, stadiums, squads)

## What's deliberately NOT in here

- No React/TypeScript/JSX component code
- No CSS/Tailwind config files
- No current page layouts or copy verbatim from the live app
- No backend, blockchain, or game-logic code

The goal is to describe the **problem** (brand, content, information architecture) without pre-supplying the **solution** (the current visual layout), so a design tool can propose its own layout rather than copy the existing one.

## How to use this with a design-generation tool

1. Point the tool at this repo as its only code/design reference.
2. Read `BRAND.md` first — it explains what the product actually is and the tone it needs to hit.
3. Use `TOKENS.md` as a starting palette/type system — treat it as "here's what exists today," open to genuine improvement, not a constraint to preserve exactly.
4. Use `PAGES.md` to know what each screen needs to contain and accomplish.
5. Use the images in `assets/` for visual grounding (this is a football product — real pitches, real squads, a trophy aesthetic — not generic SaaS abstraction).
