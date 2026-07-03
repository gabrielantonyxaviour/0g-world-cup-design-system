# Component Inventory

This describes the recurring UI patterns the product needs, by **purpose and behavior**, not by current code or layout. A new design system should feel free to solve each of these differently — the point is to make sure nothing gets missed.

## Foundation

Built on **shadcn/ui** (New York style, CSS-variable theming, Lucide icons — see `TOKENS.md`). Primitives in active use: Button, Badge, Dialog, Tabs, Select, ScrollArea, Table. A new design system can keep this foundation or propose a different one, as long as it's a real, accessible component library rather than fully custom one-off markup.

## Patterns unique to this product

### Proof / verification row ("receipt line")

A single line showing: a label, a value (often a hash, address, or short piece of data — frequently monospaced), a copy-to-clipboard action, and an optional "view on explorer" external link. Used everywhere the product needs to show "here is a specific, checkable fact." Should read like a bank statement or shipping-tracking line item — precise, scannable, trustworthy — not like a debug console dump. Multiple rows stack into a "receipt" or "ledger" block with a title and an overall status.

### Status indicator (live / blocked / pending)

A small, unmistakable visual state (not just text) showing whether something is independently verified/live, currently blocked/unavailable, or pending. Must be visually distinct across all three states, and must NEVER reuse the brand's primary crimson or gold accent colors (see `TOKENS.md` semantic color section) — this exact confusion was a real bug once. This indicator appears next to individual proof rows, whole proof sections, and integration/system-health summaries.

### Diagnostic/blocker explanation

When something can't be verified or completed (e.g. a compute layer is temporarily unreachable), the product needs to explain *why* in plain, short, scannable language — not a raw technical error dump. Each reason should be its own short line, not a single run-on paragraph of concatenated technical detail. This is a direct expression of the brand's honesty principle (see `BRAND.md`) — never hide or fake a result, always explain a block clearly and briefly.

### Player/roster card

Represents one drafted player. Needs to show: player name/identity, the historical squad/era they're from, and their role in the current squad (e.g. starting XI slot vs. substitute). Should feel a little like a collectible trading card given the "assemble a dream team across history" premise — this is one of the few places pure decorative flourish (foil/gradient sheen, etc.) is appropriate.

### Draft/roll flow

The core interaction: a squad "rolls" (is randomly presented), the user picks one player from it (or rerolls a limited number of times before picking), then the next squad rolls automatically. Needs a clear sense of progress (how many roster slots are filled vs. remaining) and clear affordances for "reroll" vs. "confirm pick." This is the single most-repeated interaction in the product — it deserves a genuinely considered, satisfying design, not a generic form.

### Match/tournament result reveal

Presenting a completed match or tournament outcome. This is a "moment" — the payoff of the whole core loop — and should be typographically and visually distinct from routine UI (see the Fraunces italic "moment" treatment in `TOKENS.md`). Needs to show: the two sides, the score/outcome, and a path into the underlying proof for that result.

### Local vs. verified data distinction

Some data shown in the product (e.g. an illustrative local leaderboard) is NOT independently verified on-chain, while other data is. These must be visually distinguishable at a glance — the verified data should read as more "real"/elevated, the illustrative data should read as clearly secondary/local — so a viewer never mistakes one for the other. This is another direct expression of the honesty principle.

### Mode/context selector with inline explanation

When a user is choosing between several distinct modes (e.g. free play vs. a token-wagered match vs. playing against an AI agent), each option needs a short, plain-language explanation of what that mode actually means/costs, shown inline as the option is selected — not buried in a separate help page.

### Room/lobby state

A shared space two or more participants join before a match starts. Needs to communicate, in plain language: who/what is in the room, what everyone is waiting on, and what happens if a participant goes idle (an automatic fallback keeps things moving rather than stalling indefinitely).
