# Void Master — Design & Technical Documentation

*Void Master* (working title; Turkish: *Boşluk Efendisi*) is a 2D top-down hybrid of colony sim, clicker, autonomous d20 dungeon crawling, hack-and-slash and asynchronous PvP, built around **gacha-pulled character cards** — ordinary people pulled out of our world into the Void.

- **Engine:** Godot 4 + GDScript
- **Platforms:** PC (Steam) + Mobile (Android / iOS)
- **Acquisition:** Gacha summon + in-game sources (Church)
- **Source plan:** [archive/original-plan-tr.md](archive/original-plan-tr.md) (Turkish, frozen — do not edit)

## Reading order

| # | Document | What it answers |
|---|---|---|
| 1 | [Vision & Pillars](00-vision/vision-and-pillars.md) | What is the game, who is it for, what must never be cut |
| 2 | [World Bible](01-lore/world-bible.md) | Where are we, what is the Master, why are people pulled |
| 3 | [Factions & Awakening](01-lore/factions-and-awakening.md) | How cards come to see the truth, and what they do about it |
| 4 | [Character Archetypes](01-lore/character-archetypes.md) | Profession → class mapping, card writing guide |
| 5 | [Core Loop](02-design/core-loop.md) | How the four layers connect minute to minute and week to week |
| 6 | [Cards & Stats](02-design/cards-and-stats.md) | Stats, d20 rules, stars, attunement, death saves |
| 7 | [Gacha & Economy](02-design/gacha-and-economy.md) | Banners, rates, pity, currencies, regulation |
| 8 | [Sanctuary & Clicker](02-design/sanctuary-and-clicker.md) | Buildings, Divine Intervention, System Heat |
| 9 | [Social Simulation](02-design/social-simulation.md) | Witnessing, gossip, factions, indirect control |
| 10 | [Dungeon & Camp](02-design/dungeon-and-camp.md) | Rifts, squads, rests, ambushes |
| 11 | [Avatar Combat](02-design/avatar-combat.md) | Avatar Descent controls on PC and mobile |
| 12 | [Void Piracy & PvP](02-design/void-piracy-pvp.md) | Ships, raids, vassalage, salvage contracts |
| 13 | [Engine & Architecture](03-tech/engine-and-architecture.md) | Godot project layout, autoloads, conventions |
| 14 | [Data Schemas](03-tech/data-schemas.md) | JSON schemas for every data type |
| 15 | [Utility AI](03-tech/utility-ai.md) | Decision scoring, loyalty coefficient, debugging |
| 16 | [Save & Determinism](03-tech/save-and-determinism.md) | Seeded RNG, world state, offline simulation |
| 17 | [Backend & Online](03-tech/backend-and-online.md) | Server authority for gacha and PvP |
| 18 | [Art Direction](04-art-audio/art-direction.md) | Visual language, sprites, UI scaling, audio |
| 19 | [Roadmap](05-production/roadmap.md) | Phases, MVP, acceptance criteria |
| 20 | [Glossary](05-production/glossary.md) | Turkish ↔ English terms and code identifiers |
| 21 | [Open Questions](05-production/open-questions.md) | Decision log and unresolved questions |

## Conventions used in these docs

- **No tag** — taken from the original plan; treat as the designer's intent.
- `> **[PROPOSAL]**` — added while splitting the plan; a suggestion, not yet agreed.
- `> **[OPEN]**` — needs a decision. Every OPEN item is also listed in [open-questions](05-production/open-questions.md).
- Terms follow the [Glossary](05-production/glossary.md). Code identifiers are English, `snake_case` for data fields and variables, `PascalCase` for classes.
- Every doc starts with a status line: `Draft` → `Review` → `Agreed`.

## Document status

| Area | Status |
|---|---|
| Vision | Draft |
| Lore | Draft (mostly proposals) |
| Design | Draft |
| Tech | Draft |
| Art & Audio | Draft (mostly proposals) |
| Production | Draft |
