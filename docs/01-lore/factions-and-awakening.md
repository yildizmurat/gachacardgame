# Factions & Awakening

> **Status:** Draft · **Related:** [World Bible](world-bible.md), [Social Simulation](../02-design/social-simulation.md), [Utility AI](../03-tech/utility-ai.md)

This doc gives the **narrative meaning** of the awareness/faith systems. The rules live in [Social Simulation](../02-design/social-simulation.md) and [Utility AI](../03-tech/utility-ai.md).

## 1. Awareness stages

The original plan names three stages: **Shock, Suspicion, Awakening**, and says that above `awareness > 70` with `faith < 30` a card's loyalty turns negative.

| Stage | Awareness *(proposed bands)* | What the card believes | Visible behaviour *(proposal)* |
|---|---|---|---|
| **Shock** | 0–30 | "I died, or I'm dreaming. Someone is protecting us." | Follows orders, clings to routine, nightmares about Earth. |
| **Suspicion** | 31–70 | "Our luck is too convenient. Something is *using* us." | Asks questions in the Tavern, hesitates on orders, notices dice bending. |
| **Awakening** | 71–100 | "There is a Master. It pulled us here. It feeds on what we do." | Can negotiate with the Master through the UI, adds latency to Avatar Descent, may organise. |

What raises awareness (from the original plan and proposals):
- Each **Dice Bending** use on that card: `+3` (original).
- *[PROPOSAL]* Witnessing a sacrifice, being descended into, surviving a natural 1 / natural 20 the card "shouldn't" have, hearing gossip from an Awakening-stage card.

Awareness **never decreases naturally**. *[PROPOSAL]* Only rare events (the Church's rites, amnesia-type curses) can lower it — knowledge is hard to unlearn.

## 2. Faith

Faith is what the card *does* with its awareness. A fully aware card can still have high faith — a true believer who knows exactly what the Master is and serves willingly.

| Awareness ↓ / Faith → | Low faith | High faith |
|---|---|---|
| **Low awareness** | Frightened, unreliable | **Blind Obedience** archetype |
| **High awareness** | **Conscious Resistance** archetype | *[PROPOSAL]* **Zealot** — knowing devotion; the most powerful and most dangerous servant |

The other two original archetypes — **Tactical Initiative** (high INT + PER) and **Crisis Collapse** (low WIL + high stress) — are driven by stats and stress rather than this grid.

## 3. Organic factions

From the original plan: cards with similar trauma, or whose faith falls below a threshold, **automatically form cliques** (e.g. *Church Dissenters*). Cliques can hide weak cards, skim resources (**Black Market**), or plan **Night Desertion**.

> **[PROPOSAL]** Seed factions — the system forms cliques dynamically, but these are the recognisable "shapes" writers should support with barks, events and names:

| Faction (working name) | Forms when | Wants | Threat to the Master |
|---|---|---|---|
| **The Congregation** | High faith, Church witnesses who approved | Bigger Church, more rites | Low — but zealots push for more sacrifices |
| **Church Dissenters** | Witnessed sacrifice + low faith | End sacrifices, protect the weak | Sabotage at the Church, hiding cards |
| **The Ledger** | High AMB / CHA, Black Market activity | Wealth, influence | Skimming resources |
| **The Way Home** | Many Earth memories, high awareness | Find a way back to Earth | Night Desertion, expeditions going off-plan |
| **The Lucid** | Several Awakening-stage cards | Bargain with or overthrow the Master | Negotiation, Avatar Descent latency, open revolt |

## 4. What the player can do

The Master does not drag cards around. Tools (original plan): **Incentive Board** (building/expedition bounties), **Sanctuary Laws** (e.g. alcohol ban, equal vs merit loot split) and **Social Engineering** (e.g. planting a loyal Bard to spread a story). See [Sanctuary & Clicker](../02-design/sanctuary-and-clicker.md) and [Social Simulation](../02-design/social-simulation.md).

## 5. Long arc and endings

> **[OPEN]** Does the game have an ending, or is it endless (live service)? Gacha games are usually endless; the awareness system invites an ending.
>
> **[PROPOSAL]** Endless sandbox with **seasonal arcs** and per-Sanctuary "crises" that can resolve in different ways:
> - **The Covenant** — most cards are Awakened *and* faithful: they serve knowingly; the Sanctuary gains unique buffs.
> - **The Revolt** — the Lucid seize the Church; the Master must negotiate, crush, or accept a "council" that vetoes some actions.
> - **The Exodus** — The Way Home finds a crack back to Earth; cards may leave, taking their stories (and items) with them.
>
> Each outcome changes the Sanctuary permanently, but none ends the account. This keeps pillar 4 (emergent stories) while staying compatible with a live gacha.

## 6. Writing hooks

- Every Awakening-stage card should eventually get a **one-to-one conversation with the Master** (negotiation UI) written from templates + their memories.
- Gossip lines should reference **specific memories** (`memories[].description`) — "Kemal still hasn't forgiven the Driver for floor 14."
- Factions should have a **visible artefact** in the Sanctuary (graffiti, a hidden stash, a shrine) so players notice them without menus.
