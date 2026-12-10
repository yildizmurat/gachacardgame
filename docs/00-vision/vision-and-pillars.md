# Vision & Pillars

> **Status:** Draft · **Related:** [World Bible](../01-lore/world-bible.md), [Core Loop](../02-design/core-loop.md), [Art Direction](../04-art-audio/art-direction.md)

## High concept

The player is the invisible **Master** of a **Sanctuary** drifting through the boundless **Void** between dimensions. Ordinary people from our world — a firefighter, a welder, a paramedic, a stockbroker, a butcher — are pulled into the Void and become **autonomous character cards**. They work, gossip, fight, doubt and sometimes rebel. The Master never walks among them; it nudges, rewards, sacrifices, and — in moments of crisis — descends into one of their bodies.

**One-line pitch:** *A gacha game where your cards are people who slowly realise what you are.*

## The four layers (hybrid genre)

| # | Layer | Genre | Summary |
|---|---|---|---|
| 1 | **Sanctuary** | Clicker + colony sim | Resource management, rhythm forging, the Incentive Board, the gossip network and the Church sacrifice mechanic. |
| 2 | **Expedition** | Autonomous AI + tabletop RPG (d20) | 5-person squads descend into Rifts; d20 checks, camping, watches, narrative rooms. |
| 3 | **Intervention** | Top-down hack-and-slash + dice bending | In a crisis, take direct control of a single card (Avatar Descent), or spend clicker energy to give a d20 roll Advantage. |
| 4 | **Macro** | Asynchronous PvP / co-op | Raids with Turbo Void Engine pirate ships, tribute/vassalage economy, global salvage contracts. |

## Design pillars

Pillars are tie-breakers: when two features compete, the one serving more pillars wins.

1. **People, not units.** Every card has a past job, a bond, a flaw, memories and relationships. Their behaviour must be explainable from their data (see the Utility AI debug table).
2. **Power has a price.** Every Master intervention — overclocking, dice bending, descending, sacrificing — raises awareness, System Heat or Void Glimmer. Nothing the Master does is free.
3. **Anyone can become legendary.** A 1★ card that survives the impossible can become **Awakened** and break its stat ceiling. Star rating is a starting point, not destiny.
4. **Stories emerge, they are not scripted.** Witnessing, gossip, death saves and permadeath produce stories the player retells. Hand-written content seeds the systems; it does not replace them.
5. **Readable darkness.** Dark, inky atmosphere — but a glance must tell you who is who and what is happening.

> **[PROPOSAL]** Pillar 3 should constrain gacha design: 5★ cards start stronger, but the progression ceiling for low-star cards must be reachable through play. See [Gacha & Economy](../02-design/gacha-and-economy.md).

## Tone and inspiration

- Atmosphere: dark, ink-heavy, gothic-industrial; desperation with dark humour from ordinary working people.
- Readability: colony-sim style character silhouettes and clear state icons.
- These are **tonal inspirations only**. The world, characters, names, UI and art are original. See [Art Direction](../04-art-audio/art-direction.md).

## Visual and technical approach

- A single 2D top-down visual language. The **same character sprite and animation set** is used when working in the Sanctuary, walking a Rift, and fighting in Avatar Descent.
- Engine: **Godot 4 + GDScript** (decided). See [Engine & Architecture](../03-tech/engine-and-architecture.md).

## Target platforms and audience

- **PC (Steam):** long sessions, full Avatar Descent with WASD + mouse, deep Sanctuary management.
- **Mobile (Android / iOS):** short sessions — collect, assign, pull, check the Sanctuary Log, launch expeditions; touch-adapted Avatar Descent.
- **Cross-progression** between PC and mobile is assumed because of the gacha account. **[OPEN]** — see [Backend & Online](../03-tech/backend-and-online.md).

> **[PROPOSAL]** Target audience: players of colony sims and story-generating games who also enjoy collection/gacha progression; age 16+ due to themes of sacrifice, death and loot-box mechanics.

## What makes it different (USP)

- Gacha characters with **autonomy and a will of their own** — they can refuse, sabotage, or negotiate with the Master.
- The **gacha itself is part of the lore**: every pull is a human being taken from our world, and the cards can come to know it.
- One character, four ways to play it: worker, expedition member, avatar, raid defender.
