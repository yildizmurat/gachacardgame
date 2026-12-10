# Utility AI

> **Status:** Draft · **Related:** [Social Simulation](../02-design/social-simulation.md), [Factions & Awakening](../01-lore/factions-and-awakening.md), [Engine & Architecture](engine-and-architecture.md)

Cards do not use fixed `if-else` trees. At each decision tick, a **utility-based decision engine** scores every available action from **0 to 100** and picks one (original plan).

## 1. Scoring formula (original)

```
ActionScore = BaseNeed + StatAlignmentWeight + SocialBondMemory + (MasterOrder × LoyaltyCoefficient)
```

| Term | Meaning | Example |
|---|---|---|
| `BaseNeed` | How urgently a basic need is served (hunger, rest, stress relief, safety) | Hungry → *Eat* high |
| `StatAlignmentWeight` | Fit between the action and the card's stats, profession, flaw, alignment | Welder → *Work at Forge* higher |
| `SocialBondMemory` | Relationships and memories involved | Friend is at the Tavern → *Go to Tavern* higher; enemy on the same squad → lower |
| `MasterOrder` | Bonus from an explicit order or bounty | Incentive Board bounty, direct assignment |
| `LoyaltyCoefficient` | Derived from `faith` and `awareness`; can go **negative** | See §2 |

> **[PROPOSAL]** Implementation: each term is the sum of **considerations**; each consideration maps an input (0..1) through a **response curve** (linear, quadratic, logistic, step) and a weight. Final score clamped to 0..100.

## 2. Loyalty Coefficient

Original: derived from `faith` (0–100) and `awareness` (0–100). When `awareness > 70` (Awakening stage) **and** `faith < 30`, it turns **negative** — the card tends to do the opposite of the order or plan sabotage.

> **[PROPOSAL]** starting formula:
> ```
> f = faith / 100
> a = awareness / 100
> if awareness > 70 and faith < 30:
>     L = -((awareness - 70) / 30) * ((30 - faith) / 30)      # 0 .. -1
> else:
>     L = f * (1.0 - 0.5 * a)                                  # 0 .. 1; awareness dampens blind obedience
> ```
> A negative `L` makes `MasterOrder × L` a penalty on the ordered action, **and** adds a bonus to its "opposite" action if one is defined (e.g. *Work at Forge* ↔ *Sabotage Forge*, *Push* ↔ *Retreat*).

## 3. Behaviour archetypes (original)

These are **emergent** from the numbers above, not separate code paths:

| Archetype | Conditions | Typical effect |
|---|---|---|
| **Blind Obedience** | High faith, low awareness | Orders dominate scores |
| **Tactical Initiative** | High `INT` + `PER` | Solves the trap *before* following the order (an extra consideration on "investigate first" actions) |
| **Crisis Collapse** | Low `WIL` + high `stress` | *Flee* / *Freeze* / *Drop weapon* actions spike |
| **Conscious Resistance** | High awareness, low faith | Negotiation with the Master via UI; adds latency to Avatar Descent |

## 4. Selection

> **[PROPOSAL]**
> - Pick from the **top 3** scores with weighted randomness (weights = score²) to avoid robotic behaviour; use the `ai` RNG stream (deterministic).
> - **Commitment:** the current action gets a +10 inertia bonus to stop flip-flopping.
> - Actions have **preconditions** (filter before scoring) and **costs** (time, stamina).

## 5. Ticking

> **[PROPOSAL]**
> - Sanctuary: each card re-evaluates every 1 s of sim time, or immediately on relevant events (hit, order, witness). Evaluation is **staggered** across frames (N cards per frame).
> - Rift: `SquadCaptainAI` decides squad-level intent (formation, push/retreat, rescue vs loot) every room/turn; individual cards decide within that intent.
> - Offline: coarse ticks (e.g. 1 decision per card per in-game hour) — see [Save & Determinism](save-and-determinism.md#3-offline-simulation).

## 6. Debugging

Original requirement: a **Utility AI score table** showing *why* a card made its decision.

> **[PROPOSAL]** Debug overlay (toggle `F3` on PC / three-finger tap on debug mobile builds):
> - Selected card → table of all actions × terms (`BaseNeed`, `Stat`, `Social`, `Order×L`) and final score; chosen action highlighted.
> - History of the last 20 decisions with the winning margin.
> - Social graph view; gossip propagation trace.
> - Every decision emits a structured log line (JSON) for replays and tests.

## 7. Action catalogue (initial)

From the original `ActionDefinitions`: farming, forging, escape, sabotage. **[PROPOSAL]** first set:

| Sanctuary | Social | Rift | Defiance |
|---|---|---|---|
| Work at building · Eat · Sleep · Train · Repair · Pray (Church) | Go to Tavern · Talk · Mentor · Comfort · Gossip | Move · Attack · Defend · Heal ally · Disarm trap · Loot · Rescue downed · Flee · Rest | Sabotage · Hide card · Black Market trade · Desert · Negotiate with Master |
