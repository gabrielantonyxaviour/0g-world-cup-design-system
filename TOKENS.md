# Current Design Tokens ("Stadium Premium")

This is the token system in place today. Treat it as **a starting point and a signal of intended mood**, not a constraint to reproduce exactly — if the new design system arrives at a better palette or type system that still hits the same brand mood (see `BRAND.md`), that's a genuine improvement, not a deviation to avoid.

## Intended visual mood

A Champions-League-broadcast-package feel: black + crimson + gold trophy accent. Prestigious, cinematic, premium sports broadcast — not a flat dark-mode SaaS dashboard, not a neon cyberpunk aesthetic, not a playful/rounded consumer app.

## Color palette

Dark mode is the primary (effectively only) mode today.

| Role | Hex | Usage |
|---|---|---|
| Background | `#0A0908` | Page base — near-black, warm-toned, not blue-black |
| Card / elevated surface | `#121011` | Panels, modals, elevated content blocks |
| Popover | `#121011` | Dropdowns, tooltips, floating menus |
| Primary (brand crimson) | `#C8102E` | CTAs, brand marks, primary buttons — used deliberately sparingly, not as a background wash |
| Primary foreground | `#F5EFE6` | Text/icons placed on the crimson primary |
| Secondary surface | `#1A1717` | Secondary buttons, secondary panel backgrounds, "less important than the main content" surfaces |
| Muted background | `#221D1D` | Muted UI chrome |
| Muted foreground (secondary text) | `#B8ACA0` | Captions, de-emphasized copy, secondary metadata |
| Accent (gold) | `#D4AF37` | Premium/"trophy" highlight — champion moments, focus rings. Used sparingly — this is a special-occasion color, not a general accent |
| Accent foreground | `#0A0908` | Text/icons placed on the gold accent |
| Foreground (primary text) | `#F5EFE6` | Body text — warm bone/cream, deliberately not pure white |
| Border / input outline | `#2A2422` | Hairlines, dividers, input borders |
| Destructive | `#E24C3F` | Errors, destructive actions — a distinct orange-red, must stay visually distinguishable from the crimson primary |
| Faint text | `#7A6F68` | The most de-emphasized text tier (timestamps, tertiary labels) |

### Semantic proof/status colors — kept deliberately separate from brand colors

This separation exists because of a real bug that shipped once: reusing brand colors for status states made "verified" and "blocked" visually indistinguishable. **Any new design system must keep status colors visually distinct from both the primary brand color and each other.**

| Role | Hex (background) | Hex (soft background) | Usage |
|---|---|---|---|
| Success / live / verified | `#2F9E52` | `#0F2A1D` | Something has been independently verified and is real (e.g. a transaction confirmed on-chain) |
| Warning / blocked / pending | `#D97706` | `#2A1B08` | Something is not yet available, blocked, or pending — must read as clearly distinct from the gold accent, since gold means "premium," not "warning" |

## Typography

- **Display face:** Fraunces (a serif with real character — warm, editorial, not a generic sans). Used for headings and any "moment" declaration.
  - **Two treatments:** regular weight/upright for standard section headings ("How it works," "Recent verdicts"), and **italic + heavier weight** reserved specifically for "moment" declarations — the hero headline and match-result headlines (e.g. "Brazil '70 defeat Argentina '22, 3–2"). The italic treatment is a deliberate, occasional accent — not the default for every heading. This distinction matters: a viewer should be able to tell "this is a real, final result" apart from "this is a section title" by typography alone.
- **Body/UI face:** Geist — clean, modern, non-generic sans-serif for all body copy, labels, and UI chrome.
- **Data/proof/mono face:** Geist Mono — used specifically for transaction hashes, scores, timestamps, and any tabular/numeric data where fixed-width alignment matters.

## Radius scale

| Token | Value |
|---|---|
| Base radius | `0.5rem` (8px) |
| Small | `0.25rem` (4px) |
| Medium | `0.375rem` (6px) |
| Large | `0.5rem` (8px) — same as base |
| Extra large | `0.75rem` (12px) |

## shadcn/ui configuration

- **Style:** New York (tighter, more editorial than the Default style — fits a premium/broadcast mood better than a rounded/friendly Default)
- **Base color:** neutral, then customized on top with the palette above (not the stock "Red" preset used as-is)
- **Icon library:** Lucide
- **CSS variables:** yes (theming via CSS custom properties, not Tailwind config-only)

## Recurring surface treatments (current implementation details worth knowing)

These are visual textures already in use that contribute to the "premium/cinematic" feel rather than a flat dark UI — worth preserving the *spirit* of even if the exact CSS changes:

- **Elevated panels** use a subtle diagonal gradient wash (barely-there white highlight fading into a hint of crimson) layered over the card background, plus a soft drop shadow and a 1px inner highlight — giving panels a slight "lit from above" quality rather than a flat fill.
- **The page background** has a soft radial crimson glow anchored top-left and a fainter gold glow top-right, fading into the near-black base — the page never feels like a flat single color.
- **A decorative grid pattern** (faint gold hairlines, masked to fade out radially) is used behind some hero/atmosphere sections to add texture without competing with content.
- Cards representing a "player" or "roster slot" get a subtle diagonal crimson-to-transparent gradient plus a thin diagonal light-sweep highlight, giving them a bit of a trading-card/foil quality appropriate to a "collect real historical players" mechanic.

## Motion/interaction notes

Nothing heavy today — the current build is largely static. A meaningfully improved design system has real room to introduce considered motion for state changes (e.g. a draft pick resolving, a match result revealing, a proof status flipping from pending to verified) as long as it stays "broadcast graphics package" in spirit rather than playful/bouncy.
