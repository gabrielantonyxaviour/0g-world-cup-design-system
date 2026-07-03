# Pages

Every route the product needs, described by **purpose and required content**, not current layout or copy. A new design system should propose its own layout and information architecture for each of these — the goal here is to make sure no requirement gets lost, not to specify a solution.

## `/` — Home (marketing landing page)

**Job:** convince a first-time visitor — a football fan with zero blockchain knowledge — that this product is worth trying, in under a minute, without ever leading with "blockchain" or "AI agents."

Must land, in order of priority:
1. The core premise: draft a historical dream-team matchup and get a computed, provably-generated result — in plain, confident, sports-fan language (see `BRAND.md`).
2. The problem this solves: fan arguments about "what if" matchups have never had a credible way to be settled.
3. How it actually works, in 2-3 simple steps (draft → simulate → prove/verify).
4. Why the result can be trusted (the verification layer) — framed as a strength, introduced *after* the premise lands, not as the opening pitch.
5. Some form of social proof / evidence this is real and already working (e.g. real completed matches).
6. A clear, single primary call to action to start drafting.
7. Secondary mention that multiplayer / AI-opponent modes exist — must not visually compete with or dilute the primary premise.

This is a scrollable narrative landing page, not an app dashboard. Should feel like a real consumer sports product's marketing site.

## `/pitch` — Presentation mode

**Job:** a full-screen, click-through/slide-based presentation of the exact same narrative as Home, formatted for live presentation to an audience (e.g. judges, investors) rather than self-directed scrolling. Same content priorities as Home, restructured as discrete slides/beats instead of a continuous scroll.

## `/solo` — Solo draft and play

**Job:** the core single-player loop, no opponent required.

Needs three distinct states, and should not force earlier-state content to linger once the user has moved on:
1. **Setup:** choose a team name and formation before drafting begins.
2. **Active draft:** the roll/pick flow (see `COMPONENT-INVENTORY.md`) — draft a full squad (starting lineup plus substitutes) by rolling a nation and picking one player from it, repeated until the roster is full. Needs a persistent but lightweight sense of "who am I building, what formation" without repeating the full setup-stage messaging.
3. **Tournament/match complete:** once the squad is built, present matches/tournament progress and results. This state has its own complete UI (see "Match/tournament result reveal" in `COMPONENT-INVENTORY.md`) and doesn't need any of the setup-stage framing repeated above it.

## `/room/create` — Create a multiplayer room

**Job:** configure and create a room for a match against another human or an AI agent, with three high-level modes: **free** (no stakes), **testnet wager** (both sides deposit a fixed on-chain testnet stake, winner takes the pot), and **agent** (play against a registered AI opponent). Each mode needs a short, plain-language explanation of what it actually means/costs (see "Mode/context selector" in `COMPONENT-INVENTORY.md`). Also needs: formation and tactical-style selection, a short explanation of any anti-abuse/fair-play rules (e.g. turn timeouts), and a clear action to create the room or jump straight to drafting.

## `/room/:id` — Room lobby

**Job:** the shared space before a match's draft begins. Needs to show: the room's mode/stakes, who/what has joined, a snapshot/version identifier for the data being used (for provability), and if it's a wagered room, the on-chain escrow status for both sides' deposits. Needs a clear "enter the draft" action and plain-language messaging about what's being waited on and what happens if someone goes idle (see "Room/lobby state" in `COMPONENT-INVENTORY.md`). Must never surface backend/infrastructure implementation details (e.g. specific server technology) to the player.

## `/draft/:roomId` — Multiplayer draft

**Job:** the same roll/pick draft mechanic as Solo, but with visibility into other participants' progress in the same room. Like Solo, should not force setup-stage messaging to linger once drafting is underway, and needs a way to see how rival entrants' rosters are filling without it feeling like raw technical/placeholder content.

## `/simulate/:roomId` — Match kickoff / simulation status

**Job:** the transition point where a completed draft becomes a running match. For matches involving a real human or a registered AI agent, the result must come from the actual compute/verification pipeline — never a local guess — so this page needs a clear "the match is being computed" or "here's what's blocking computation" state (see "Diagnostic/blocker explanation" in `COMPONENT-INVENTORY.md`), distinct in tone from the Result page's version of the same blocked state (this page is anticipatory — "about to happen" — the Result page is retrospective — "didn't happen yet, here's what to do next").

## `/result/:roomId` — Match result

**Job:** present the outcome once available (see "Match/tournament result reveal" in `COMPONENT-INVENTORY.md`), including a path to the underlying proof. If a result isn't available yet (blocked on verification), this page's blocked state should be next-step-oriented — telling the viewer what to do next (check kickoff status, check the proof trail) — and must be typographically/visually distinct from an actual result reveal, so the two states can never be confused (see the Fraunces italic "moment" treatment note in `TOKENS.md`).

## `/proof/:roomId` — Full proof/receipt trail

**Job:** the complete, detailed verification record for one match — every hash, transaction, and storage reference involved, presented as a scannable receipt (see "Proof / verification row" in `COMPONENT-INVENTORY.md`). This is the "show your work" page for a skeptical viewer. All labels must be genuinely human-readable, never raw internal field names.

## `/agents` — Registered AI agents

**Job:** list the AI agents available as opponents, along with their on-chain registration/identity proof (so a player can trust they're playing against a real, accountable registered entity, not an arbitrary bot). Needs the same proof/receipt treatment as the Proof page for each agent's verification details.

## `/leaderboard` — Rankings

**Job:** show standout results/rankings. Must clearly separate genuinely verified, on-chain-backed ranking data from any illustrative/local-only ranking data (see "Local vs. verified data distinction" in `COMPONENT-INVENTORY.md`) — a viewer should never mistake illustrative data for a verified record.
