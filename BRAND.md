# Brand

## One-line description

**0G World Cup lets football fans draft a historical dream-team matchup and get a computed, provably-generated result — settling "what if" debates that have never had a credible answer.**

## The problem this solves

Football fans have unresolvable "what if" arguments constantly — Pelé's 1970 Brazil vs. Messi's 2022 Argentina, a hand-picked all-time XI vs. a friend's, one era against another. There has never been a credible way to actually settle these:

- A video game's simulation is a black box you have no reason to trust.
- A coin flip is meaningless.
- A forum argument never ends.

## What the product actually is

You pick two squads (any players, any era, from a real historical World Cup dataset). A neutral compute layer (0G Compute) runs the match simulation. The entire pipeline — draft commitment, simulation, and result — is committed to a public blockchain (0G Chain) and mirrored to decentralized storage (0G Storage), so the outcome isn't just "some app's random number." It's an answer you can point to and defend to a friend.

AI-controlled opponents and human multiplayer are a genuine, fun feature layered on top of this core loop — **not the headline.** The headline is: **you can finally settle the debate.**

## What this product is NOT

- **Not a fantasy-sports points game.** There's no season-long roster management or scoring meta-game.
- **Not primarily an AI-agent showcase.** Agents are one mode among several, not the main pitch.
- **Not a blockchain/crypto product for crypto people.** The blockchain layer exists to make the result independently verifiable — it should show up as "why you can trust this," not as the opening pitch.

## Audience and voice

**Primary audience: football fans, in plain sports-fan language.** Someone should be able to land on this product with zero blockchain knowledge and understand the pitch in one sentence.

The "provably fair, verifiable on-chain" mechanism is the credibility layer — it shows up **after** someone is already interested in the premise (drafting the debate, seeing a result), not as the opening pitch. The product should read like a real consumer sports product — closer to a broadcast sports package or a fantasy-football app — not like a hackathon integration demo or a Web3 dashboard.

**Tone:** confident, a little cinematic, sports-broadcast energy. Declarative statements about real matchups ("Brazil '70 defeat Argentina '22, 3–2") land with weight — like a scoreboard graphic, not a chat notification. Never coy, never apologetic about the "nerdy" verification layer — it's presented as a strength ("this isn't a coin flip"), not a compliance checkbox.

**What to avoid:** generic SaaS marketing voice ("Unlock the power of..."), crypto-bro hype language, and hedging ("we hope to eventually..."). State things plainly and with conviction.

## Core user loop (in order of what a first-time visitor should understand)

1. **Draft.** Pick or roll two squads — any nation, any era, any real World Cup player pool.
2. **Simulate.** The match runs on a neutral compute layer, not a local random-number guess.
3. **Prove.** The draft, the simulation, and the result are all committed to a verifiable public record.
4. **Settle it.** You now have a defensible answer to the argument, plus a shareable result.

Secondary loops layered on top: solo play against the system, human-vs-human multiplayer rooms, playing against registered AI agents, and optional testnet-token wagering on match outcomes.

## Honesty principle (important for any UI/copy generated from this)

This product treats trust as a first-class design concern. **Never imply more certainty than the data actually supports.** If a verification step is unavailable or blocked (e.g. a compute/storage/chain layer isn't currently reachable), the UI must say so plainly rather than hiding it or faking a result. A "we couldn't verify this yet, here's exactly why" state is a feature of the brand, not a bug to hide. Whatever design system gets built should have a clear, non-alarming way to express "this is real and verified" vs. "this is pending/unavailable" as two visually distinct, always-honest states.
