# Cards & Stats

> **Status:** Draft · **Related:** [Character Archetypes](../01-lore/character-archetypes.md), [Data Schemas](../03-tech/data-schemas.md), [Gacha & Economy](gacha-and-economy.md), [Utility AI](../03-tech/utility-ai.md)

## 1. Visible stats (10)

| Code | Name | Used for |
|---|---|---|
| `STR` | Strength | Melee damage, carrying, hit weight in Avatar Descent, Forge |
| `AGI` | Agility | Movement speed, dodge, initiative, traps |
| `END` | Endurance | HP, stamina bar, Farm output, exhaustion resistance |
| `INT` | Intelligence | Crafting, puzzles, Forge, Tactical Initiative archetype |
| `PER` | Perception | Watch checks, ambush detection, finding secrets |
| `WIL` | Willpower | Stress resistance, resisting Sentient Item will, Crisis Collapse threshold |
| `CHA` | Charisma | Tavern, gossip spread, negotiation |
| `LCK` | Luck | Loot quality, crit range modifiers *(proposal)* |
| `AMB` | Ambition *(proposal)* | Training Hall mentoring (original), aspiration drive, faction leadership |
| `ATT` | Attunement aptitude *(proposal)* | Contest vs a Sentient Item's `item_willpower`; attunement speed |

> **[OPEN]** `AMB` and `ATT` are not defined in the original plan; the meanings above are proposals. The original also says "10+2 stats" in Phase 1, while the schema has **4** hidden stats — clarify which "+2" was meant.

Range: 1–20 for base cards *(proposal: 3–18 at creation)*; Awakened cards can exceed 20.

## 2. Hidden stats (4)

| Code | Range | Meaning |
|---|---|---|
| `awareness` | 0–100 | How much the card understands about the Master. See [Factions & Awakening](../01-lore/factions-and-awakening.md). |
| `faith` | 0–100 | Willingness to serve. |
| `stress` | 0–100 | Mental load. High stress + low WIL → Crisis Collapse. |
| `exhaustion` | 0–100 | Physical tiredness; reset by rests. |

Hidden stats are **not shown as numbers** to the player *(proposal)*; they appear as moods, barks, posture and icons. A debug overlay shows exact values.

## 3. d20 rules (from the original plan)

- **Stat bonus:** `bonus = floor((stat - 10) / 2)`
- **Ability check:** `1d20 + stat_bonus + proficiency` vs **DC**.
- **Advantage / Disadvantage:** roll 2d20, keep higher / lower.
- **Dice Bending:** the Master spends **Divine Energy** to give a roll Advantage. Each use: that card's `awareness += 3`.
- **Natural 20:** critical success (e.g. bluff a pirate ship into surrendering). **Natural 1:** critical disaster, or a cursed item when crafting.

> **[PROPOSAL]** Proficiency: `+2` at levels 1–4, `+3` at 5–8, `+4` at 9–12… A card is proficient in checks matching its profession/class skill list.
>
> **[PROPOSAL]** Suggested DCs: Trivial 5 · Easy 10 · Medium 15 · Hard 20 · Very Hard 25 · "Impossible" 30 (only reachable with Advantage + high bonus → Awakening trigger).

## 4. Death Saves and permadeath

- At `HP <= 0` the card is **not** removed. It enters Death Saves: rolls until **3 successes** or **3 failures** (turn-based in auto-combat; timed in Avatar Descent).
- During Death Saves another card can intervene and **stabilise** it.
- **3 failures → permadeath.** The corpse and items stay in that Rift room.

> **[PROPOSAL]** Death Save roll: d20, `>= 10` success, natural 20 = immediately back with 1 HP, natural 1 = two failures. Timed mode: one roll every 3 s.
>
> **[OPEN]** Permadeath of **paid gacha cards** is a major retention and trust risk. Options:
> 1. Full permadeath for all cards (pure vision; expect backlash).
> 2. Permadeath, but the soul can be **recovered at the Church** once per card (cost: resources + awareness for witnesses) — the corpse retrieval becomes the quest.
> 3. Permadeath only in "Deep" Rift tiers that the player opts into; normal floors cause injury/scars instead.
>
> **Recommendation:** 2 — keeps stakes and stories (corpse runs, salvage contracts) without deleting purchases.

## 5. Star rating and growth

> **[PROPOSAL]**

| Star | Stat budget at pull | Stat ceiling | Level cap | Typical source |
|---|---|---|---|---|
| 1★ | 60 | 16 | 20 | Common pulls, events |
| 2★ | 66 | 17 | 30 | Common pulls |
| 3★ | 72 | 18 | 40 | Pulls, Church |
| 4★ | 78 | 19 | 50 | Rare pulls, Church |
| 5★ | 84 | 20 | 60 | Featured pulls, Church |

(Budget = sum of 10 visible stats before profession modifiers.)

## 6. Awakened (limit break)

From the original plan: a low-star card that **overcomes an impossible event** becomes `is_awakened = true`. Its **stat ceiling is removed**, but its **upkeep cost** and **Void Glimmer** (PvP radar visibility) increase.

> **[PROPOSAL]** Triggers (any one, once per card):
> - Wins a check with DC ≥ 30.
> - Lands the killing blow on a boss rated 2+ tiers above the squad (in Avatar Descent or auto).
> - Survives Death Saves after 2 failures with a natural 20.
> - 4★ and 5★ cards cannot awaken by these triggers *(keeps pillar 3: the underdog's moment)*; they have their own late-game path. **[OPEN]**

## 7. Attunement

- Each card can attune up to **3** magic/sentient items (`max_attunement = 3`).
- Sentient Items have their own `item_alignment`, `item_willpower` and `curse`.

> **[PROPOSAL]** Attuning a Sentient Item rolls `d20 + ATT bonus` vs `10 + item_willpower` bonus. Failure: the item imposes its curse more often. Alignment mismatch between card and item adds stress over time.

## 8. Relationships and memories

Each card stores `memories[]` (event, target card, impact) and `relationships{}` (trust, fear, admiration per other card). These feed the Utility AI and gossip. See [Social Simulation](social-simulation.md).
