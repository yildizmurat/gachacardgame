# Void Piracy & PvP

> **Status:** Draft · **Related:** [Backend & Online](../03-tech/backend-and-online.md), [World Bible](../01-lore/world-bible.md#7-void-glimmer-masters-and-pirates), [Sanctuary & Clicker](sanctuary-and-clicker.md)

All PvP is **asynchronous**: you raid a **Ghost Data** snapshot of another player's Sanctuary; they are not online in real time.

## 1. Ship building (original)

The Sanctuary is fitted with a **Turbo Void Engine** and modules:

| Module | Role |
|---|---|
| **Grapple** | Latch onto a target; required to board |
| **Cannon Battery** | Damage enemy defences/shields before boarding |
| **Shield** | Absorbs incoming cannon damage |
| **Boarding Pod** | Delivers the raid squad |

> **[PROPOSAL]** Modules are built at the Forge, consume power from an Engine Room building, and have tiers 1–5. Module count limited by Sanctuary size (encourages expansion).

## 2. Raids (original)

- The attacker picks a target from the **Void Map**; awakened cards' **Void Glimmer** makes Sanctuaries easier to find.
- The raid is simulated against the defender's **Ghost Data** (layout, defenders, their AI weights, cannons).
- A **defeated Sanctuary is not destroyed.**

> **[PROPOSAL]** Raid flow:
> 1. Ship phase — cannon exchange vs shields (auto-resolved with d20 rolls).
> 2. Boarding phase — attacker's squad vs defenders in the Sanctuary map using the normal squad AI; attacker may Descend into one card.
> 3. Result — victory, repelled, or stalemate.
> Matchmaking by Sanctuary power band; newly created Sanctuaries have a beginner shield (e.g. 72 h).

## 3. Vassalage and tribute (original)

A defeated Sanctuary for **48 hours** either:
- pays **15–20% of its production** as tribute to the victor, and in exchange gets a **Protection Shield** against other pirates, **or**
- secretly trains a squad and sets an **Uprising Ambush** against the victor.

> **[PROPOSAL]** The Uprising is a counter-raid that gets a bonus if it succeeds before the 48 h ends; success frees the vassal and steals back part of the tribute. Vassalage events are fed into both Sanctuaries' gossip (cards have opinions about paying tribute).

## 4. Global Salvage Contracts (original)

Players can post rewarded jobs on the **Tavern Incentive Board** asking other players to retrieve the items of an elite card that died in a Rift.

> **[PROPOSAL]** The poster escrows the reward; the contractor's squad enters a copy of the floor where the corpse lies (seeded from the original floor). Items return to the poster; the contractor gets the reward + a reputation score. The dead card can be recovered at the Church only after its body is retrieved (ties into the permadeath recommendation in [Cards & Stats](cards-and-stats.md#4-death-saves-and-permadeath)).

## 5. Offline Sanctuary Log

Raids received while offline appear in the **Sanctuary Log** (original Phase 6) with a replay summary *(proposal)* and the option to start an Uprising Ambush.

## 6. Fairness rules **[PROPOSAL]**

- Paid currency cannot buy shields, raid attempts, or tribute reduction.
- All raid results are computed **server-side** or verified server-side from a deterministic seed + inputs. See [Backend & Online](../03-tech/backend-and-online.md).
- Players can opt out of PvP raids entirely ("Hidden Sanctuary") at the cost of no raid rewards. **[OPEN]**
