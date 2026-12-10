# Character Archetypes

> **Status:** Draft · **Related:** [Cards & Stats](../02-design/cards-and-stats.md), [Data Schemas](../03-tech/data-schemas.md), [World Bible](world-bible.md)

Every card is a real-world **Profession** mapped onto a d20-style **Class** and **Subclass**. The profession explains *why* the card has its powers; the class defines *how* they play.

> **[OPEN] Legal note.** "D&D" / "Dungeons & Dragons" are trademarks and cannot appear in the game or store pages. Class names that exist in the open d20 SRD (e.g. Fighter, Cleric, Rogue) are generally safer than ones that only appear in later rulebooks (e.g. *Artificer*). **[PROPOSAL]** use our own class names in-game (right column) and keep the familiar names only as internal shorthand. Get this checked before launch.

## 1. Core professions

The original plan requires at least these five professions in Phase 1, plus the Welder example.

| Profession | Internal class | Subclass | In-game class name *(proposal)* | Primary stats | Signature idea |
|---|---|---|---|---|---|
| **Welder** | Artificer | PlasmaSmith | **Arcsmith** | INT, END, STR | Plasma torch tools; patches armour mid-fight (`ArmorPatch` feat) |
| **Firefighter** | Fighter | Flamewarden | **Warden** | STR, END, WIL | Fire resistance, carries downed allies, breaks doors |
| **Paramedic (EMT)** | Cleric | Triage | **Lifeline** | WIL, PER, INT | Stabilises dying cards; best at Death Save interventions |
| **Stockbroker** | Rogue | Arbitrageur | **Speculator** | CHA, LCK, INT | Risk/reward stances; boosts loot, gambles on rolls |
| **Butcher** | Barbarian | Cleaver | **Cleaver** | STR, END, AMB | Heavy cuts, bleeding, carcass-harvesting in Rifts |

## 2. Extended roster (proposal)

> **[PROPOSAL]** Candidates for the first banners. Aim for a mix of combat, support, Sanctuary-production and social roles.

| Profession | Internal class | In-game name | Role |
|---|---|---|---|
| Bus / Truck Driver | Ranger | Wayfinder | Rift navigation, scouting (the "Driver" from the original memory example) |
| Musician | Bard | Minstrel | Gossip, morale, Social Engineering ("Ozan" in the original) |
| Farmer | Druid | Rootkeeper | Farm productivity, food, plant hazards |
| Electrician | Sorcerer | Livewire | Lightning AoE, powers buildings |
| Teacher | Wizard | Lecturer | Mentoring in the Training Hall, knowledge checks |
| Security Guard | Fighter | Sentinel | Watches, ambush detection |
| Software Developer | Wizard | Codeweaver | Traps, puzzle rooms, Forge automation |
| Nurse | Cleric | Caretaker | Stress relief, long-rest healing |
| Construction Worker | Barbarian | Breaker | Building speed, demolition |
| Chef | Artificer | Hearthkeeper | Food buffs, camp morale |
| Lawyer | Bard | Advocate | Negotiation with the Master, faction mediation |
| Miner | Fighter | Deepdelver | Deep-floor resistance, tunnelling |

## 3. Star rating vs. profession

- Any profession can appear at any star rating. A 5★ Butcher and a 1★ Butcher are the **same profession**, different resonance.
- Star rating sets **starting stat budget and stat ceiling** (see [Cards & Stats](../02-design/cards-and-stats.md)), not personality.
- Named, hand-written 4★/5★ cards are the banner "featured" cards. 1★–3★ cards are **procedurally assembled** from profession templates + name pools + trait pools.

## 4. Writing a card

Every card needs:

| Field | Example | Rules |
|---|---|---|
| `name` | Kemal "Spark" Arslan | `First "Nickname" Last`. Nicknames come from the profession or a memory. Mix nationalities; avoid real public figures. |
| `real_world_background` | Welder | One of the profession IDs. |
| `bond` | Protecting the young apprentices at the Sanctuary | Something they care about *here*, in the Void. |
| `flaw` | Distrusts authority | Must be playable by the AI (maps to a Utility AI modifier). |
| `alignment` | Lawful / Neutral | Two axes: law–chaos, good–evil. |
| Last memory of Earth *(proposal)* | "Sparks, then the scaffolding gave way." | One sentence; the moment they were pulled. |
| Flavour quote *(proposal)* | "Steel doesn't care what world it's in." | Shown on the card. Under 12 words. |

### Name pools

> **[PROPOSAL]** Maintain `data/names/` pools by region (Turkish, Western European, Latin American, East Asian, South Asian, African, Slavic…) so procedural cards feel global. Nicknames are drawn from per-profession lists.

### Flaw → behaviour mapping (examples)

| Flaw | AI effect *(proposal)* |
|---|---|
| Distrusts authority | Incentive Board bounties score lower; Master orders get −10. |
| Coward | Flee action scores higher when HP < 50%. |
| Greedy | Loot actions +15; more likely to join the Black Market. |
| Gossip | Spreads known events at double rate in the Tavern. |
| Insomniac | Better at night Watch, worse at long-rest recovery. |
| Reckless | Ignores trap checks more often; higher natural-20 heroics bonus. |
