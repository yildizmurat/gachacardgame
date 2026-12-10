# Avatar Combat (Avatar Descent)

> **Status:** Draft · **Related:** [Cards & Stats](cards-and-stats.md), [Dungeon & Camp](dungeon-and-camp.md), [Engine & Architecture](../03-tech/engine-and-architecture.md)

When the player focuses on one card, the camera zooms in and the Master **descends into its body**: top-down hack-and-slash control (original plan).

## 1. Controls

### PC (original)
| Input | Action |
|---|---|
| `WASD` | Move |
| Mouse | Aim / facing |
| `Space` *(proposal)* | Dodge |
| Right mouse *(proposal)* | Parry / block |
| Left mouse (tap / hold) | Light / heavy attack — combos |
| `1` `2` `3` | Three active skills |
| `Esc` / `Tab` *(proposal)* | Ascend (leave the body) |

Gamepad support *(proposal)*: left stick move, right stick aim, face buttons for attacks/dodge/parry, shoulders for skills.

### Mobile **[PROPOSAL]** — decision needed
| Element | Action |
|---|---|
| Left virtual joystick | Move |
| Auto-aim to nearest enemy in facing cone | Aim |
| Big attack button (tap = light, hold = heavy) | Attack / combo |
| Swipe on right half | Dodge in swipe direction |
| Parry button (timed) | Parry |
| 3 skill buttons around attack | Skills |

> **[OPEN]** Is Avatar Descent **required** anywhere? **Recommendation:** never strictly required. Auto-combat must be able to clear all content; Descent is a power/heroics tool (better outcomes, Awakening chances). This keeps mobile and casual players whole.

## 2. Stats → physics (original)

`AGI`, `END` and `STR` directly determine **speed**, **stamina bar** and **hit weight**.

> **[PROPOSAL]** Starting formulas (tune in greybox):
> - Move speed = `base 120 px/s × (1 + AGI_bonus × 0.06)`
> - Dodge distance / i-frames = `AGI`-scaled; dodge cost 25 stamina
> - Stamina max = `60 + END × 4`; regen `10 + END_bonus × 2` per second
> - Hit weight (knockback, stagger) = `STR_bonus × 8 + weapon weight`
> - Damage = weapon die + `STR_bonus` (melee) or `AGI_bonus` (finesse)
> - Exhaustion > 50 → −15% stamina max

## 3. Synchronisation and faith (original)

Low `faith` causes **input lag** and **control refusal** during Descent.

> **[PROPOSAL]**
> - Input delay = `0 ms` at faith ≥ 60 → up to `180 ms` at faith 0.
> - Refusal: at faith < 25, each skill use has a `(25 − faith)%` chance to be refused (the card "fights back"), with a visible flinch and bark.
> - Awakening-stage cards with low faith add an **entry delay** (2–5 s "struggle") before the Master gains control (original: "adds latency to Descent").
> - Every Descent: `awareness += 5` *(proposal)*, System Heat +15 on entry.

## 4. Awakened trigger

Impossible boss victories while descended are the main route to **Awakened** (original Phase 5). See [Cards & Stats](cards-and-stats.md#6-awakened-limit-break).

## 5. Shared animation set

The same sprite and animation set is used for Sanctuary work, Rift walking and combat (original). **[PROPOSAL]** Required animation states per body type: idle, walk, run, work (generic), carry, light attack ×3, heavy attack, dodge, parry, hit, downed, death-save crawl, cast, celebrate. See [Art Direction](../04-art-audio/art-direction.md).
