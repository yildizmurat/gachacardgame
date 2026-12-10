# Sanctuary & Clicker

> **Status:** Draft · **Related:** [Core Loop](core-loop.md), [Social Simulation](social-simulation.md), [Gacha & Economy](gacha-and-economy.md), [Data Schemas](../03-tech/data-schemas.md)

## 1. The five core buildings (original plan)

| Building | Produces | Key stat | Notes |
|---|---|---|---|
| **Farm** | Food / upkeep | `END` | Food is consumed daily by every card. |
| **Forge** | Equipment, defence cannons, ship modules | `STR` + `INT` | Rhythm Forging adds a hack-and-slash skill to an item. |
| **Tavern** | Stress relief, Incentive Board, gossip hub | `CHA` | Where Witnessing turns into gossip. |
| **Training Hall** | Passive stat growth, autonomous mentoring | `AMB` | Mentor pairs form from relationships. |
| **Church** | Sacrifice → card one star higher; Soul Echo; Sentient Weapons | — | Socially explosive. |

> **[PROPOSAL]** Each building has: level (1–10), worker slots (2–5), a production rate formula `base × (1 + Σ worker_stat_bonus × 0.1) × condition`, and a condition value that decays without maintenance. Additional buildings (Infirmary, Archive, Engine Room, Watchtower) unlock later.

## 2. Divine Intervention (active clicker)

### Divine Pressure (Overclock)
- Clicking/tapping a building temporarily boosts its production.
- Risk (original): **fatigue and injury** for the workers inside.

> **[PROPOSAL]** Each click: +X% production for 10 s (stacking, diminishing), costs Divine Energy, adds `exhaustion` to workers and System Heat. Injury chance rises past 150% boost.

### Rhythm Forging
- Timing-based mini-game at the Forge (original). Good timing imbues an item with a **hack-and-slash skill** usable in Avatar Descent.
- Natural-1-equivalent (complete failure) can produce a **cursed item**.

> **[PROPOSAL]** 8–16 beat sequence; accuracy tiers: Perfect / Good / Miss. Quality = weighted accuracy + smith's `STR`/`INT` bonus. Mobile: tap on beat; PC: spacebar or click. Must be playable with audio off (visual metronome).

### Dice Bending
- Spend Divine Energy to give a critical roll Advantage. `awareness += 3` on that card (original). See [Cards & Stats](cards-and-stats.md#3-d20-rules-from-the-original-plan).

## 3. System Heat (Chaos Bar)

- Overclock and in-combat interventions fill a heat bar shown at the screen edge (original).
- On overflow: **a location signal reaches nearby pirates** (raid chance up) or **an elite Hunter descends into the current Rift**.

> **[PROPOSAL]**
> - Heat 0–100, decays ~1/min passively, faster with a high-faith Church.
> - Costs: Overclock click 0.5 · Dice Bend 8 · Avatar Descent 15 on entry + 1/10 s · Church sacrifice 20.
> - Thresholds: 50 = warning (UI pulses); 80 = hostile events more likely; 100 = overflow event, then heat resets to 40.
> - The bar is **never purchasable down** (see [Gacha & Economy](gacha-and-economy.md#7-monetisation-surface)).

## 4. Church sacrifice

From the original plan: sacrifice a card → summon a card **one star higher**. The sacrificed soul either:
- passes as a **Soul Echo** to the new card, or
- is sealed into a **Sentient Weapon** at the Forge.

> **[PROPOSAL]** Soul Echo transfers one of: a feat, a memory (with its relationships), or +2 to the sacrificed card's highest stat. Sacrifice is **witnessed** by everyone in the Church → their `faith` and `awareness` change according to alignment and relationship with the sacrificed card. Sacrificing a card someone loves creates a grudge memory toward the Master.

## 5. Indirect management

The Master never drags cards. Tools (original plan):

| Tool | What it does | Example |
|---|---|---|
| **Incentive Board** | Post bounties that raise the utility score of actions | "+50 food bonus for anyone who repairs the Forge" |
| **Sanctuary Laws** | Global rules with social consequences | Alcohol ban; equal vs merit-based loot split |
| **Social Engineering** | Plant information through trusted cards | A loyal Bard spreads a heroic story to raise faith |

> **[PROPOSAL]** Laws have a **support score** per card; enforcing an unpopular law raises stress and Black Market activity. Max active laws = Church level + 1.

## 6. Offline progress and the Sanctuary Log

- The Sanctuary keeps simulating while the player is away (coarse ticks; see [Save & Determinism](../03-tech/save-and-determinism.md)).
- On return, the **Sanctuary Log** summarises production, notable events, gossip, faction changes, raids received.

> **[PROPOSAL]** Offline cap 12 h (24 h with a building upgrade). Dramatic events (deaths, desertions) during offline time are queued as **decision prompts** rather than auto-resolved where possible.
