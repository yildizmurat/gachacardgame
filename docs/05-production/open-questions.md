# Open Questions & Decision Log

> **Status:** Living document · **Related:** [README](../README.md), [Glossary](glossary.md)

When a question is decided: move it to the **Decision log** with the date and the chosen option, then update the affected docs and remove their `[OPEN]` tag.

## Decision log

| ID | Date | Decision | Affects |
|---|---|---|---|
| D1 | 2026-12-10 | Engine: **Godot 4 + GDScript** | [Engine & Architecture](../03-tech/engine-and-architecture.md) |
| D2 | 2026-12-10 | Card acquisition includes **gacha summoning** | [Gacha & Economy](../02-design/gacha-and-economy.md) |
| D3 | 2026-12-10 | Platforms: **PC (Steam) + Mobile** | [Vision](../00-vision/vision-and-pillars.md), [Avatar Combat](../02-design/avatar-combat.md) |
| D4 | 2026-12-10 | Docs live in `docs/`, written in **English**; original Turkish plan archived | [README](../README.md) |

## Open questions

### Design & rules

| ID | Question | Recommendation | Doc |
|---|---|---|---|
| Q1 | What do `AMB` and `ATT` mean? What was "10+2 stats" in Phase 1 (there are 4 hidden stats)? | AMB = Ambition, ATT = Attunement aptitude | [Cards & Stats](../02-design/cards-and-stats.md#1-visible-stats-10) |
| <a id="q-naming"></a>Q2 | "Uyanış" is used both for the awareness stage (71–100) and for the limit break (`is_awakened`). Rename one? | Keep **Awakened** for the limit break; rename the stage to **Lucidity** | [Glossary](glossary.md#awareness-stages-and-limit-break) |
| Q3 | Permadeath of paid gacha cards | One Church soul-recovery per card, requires retrieving the corpse | [Cards & Stats](../02-design/cards-and-stats.md#4-death-saves-and-permadeath) |
| Q4 | How do 4★/5★ cards reach their own late-game "awakening"? | Separate late-game path; low-star triggers stay exclusive | [Cards & Stats](../02-design/cards-and-stats.md#6-awakened-limit-break) |
| Q5 | Is Avatar Descent ever required? | Never required; auto-combat can clear all content | [Avatar Combat](../02-design/avatar-combat.md#1-controls) |
| Q6 | Mobile touch control scheme for Avatar Descent | Joystick + auto-aim + swipe dodge (prototype in Phase 5) | [Avatar Combat](../02-design/avatar-combat.md#mobile-proposal--decision-needed) |
| Q7 | Can a whole Sanctuary be lost? | No — "last faithful" safety net | [Core Loop](../02-design/core-loop.md#5-failure-states) |
| Q8 | Does the game end, or is it endless with seasonal arcs? | Endless + seasonal faction crises (Covenant / Revolt / Exodus) | [Factions & Awakening](../01-lore/factions-and-awakening.md#5-long-arc-and-endings) |
| Q9 | Should campfire dialogue / barks use an LLM? | Templates first; evaluate LLM later (cost, moderation, offline) | [Dungeon & Camp](../02-design/dungeon-and-camp.md#4-camping-and-rest-original) |
| Q10 | Source of "server meta" for adaptive Rifts | Player's own last 10 expeditions offline; server digest online | [Dungeon & Camp](../02-design/dungeon-and-camp.md#1-rifts-and-floors) |
| Q11 | PvP opt-out ("Hidden Sanctuary")? | Yes, at the cost of raid rewards | [Void Piracy & PvP](../02-design/void-piracy-pvp.md#6-fairness-rules-proposal) |

### Gacha & economy

| ID | Question | Recommendation | Doc |
|---|---|---|---|
| Q12 | Final rates and pity numbers | Tune with an economy sim in Phase G | [Gacha & Economy](../02-design/gacha-and-economy.md#4-rates-and-pity-starting-values-for-tuning) |
| Q13 | Duplicates: Echo Dust, Echo merge, or Twin soul? | Twin soul for 1★–3★, Echo Dust for 4★–5★ | [Gacha & Economy](../02-design/gacha-and-economy.md#5-duplicates) |
| Q14 | Max star a Church sacrifice can produce | Cap at 4★ | [Gacha & Economy](../02-design/gacha-and-economy.md#6-gacha-vs-church) |

### Lore

| ID | Question | Recommendation | Doc |
|---|---|---|---|
| Q15 | What *is* the Master (writers' private truth)? | Option 3: a former card who awakened into an anchor | [World Bible](../01-lore/world-bible.md#3-the-master-the-player) |
| Q16 | Final game title (working: *Void Master* / *Boşluk Efendisi*) | Check trademark availability before branding | — |

### Tech & online

| ID | Question | Recommendation | Doc |
|---|---|---|---|
| Q17 | Backend: Nakama, Firebase, PlayFab or custom? | Evaluate Nakama first | [Backend & Online](../03-tech/backend-and-online.md#4-backend-options) |
| Q18 | PvP raids: server re-simulation (headless Godot) or server auto-resolve? | Auto-resolve for v1 | [Backend & Online](../03-tech/backend-and-online.md#3-async-pvp-flow) |
| Q19 | Cross-platform premium currency — allowed by each store? | Verify store policies before Phase G | [Backend & Online](../03-tech/backend-and-online.md#5-accounts-and-cross-progression) |
| Q20 | Test framework: GUT or gdUnit4? | Decide in Phase 0 | [Engine & Architecture](../03-tech/engine-and-architecture.md#8-testing) |
| Q21 | Switch data field names from camelCase (original) to snake_case? | Yes | [Data Schemas](../03-tech/data-schemas.md) |

### Legal & production

| ID | Question | Recommendation | Doc |
|---|---|---|---|
| Q22 | Loot-box regulation, odds disclosure, regional restrictions, age rating | Legal review before any paid launch | [Gacha & Economy](../02-design/gacha-and-economy.md#8-regulation-and-ethics-checklist) |
| Q23 | Use of "D&D" name and non-SRD class names (e.g. Artificer) | Own in-game class names; never use the D&D trademark | [Character Archetypes](../01-lore/character-archetypes.md) |
| Q24 | Realistic timeline with gacha + backend + mobile added | Re-estimate after Phase 1 | [Roadmap](roadmap.md) |
