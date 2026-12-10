# Social Simulation

> **Status:** Draft · **Related:** [Factions & Awakening](../01-lore/factions-and-awakening.md), [Utility AI](../03-tech/utility-ai.md), [Sanctuary & Clicker](sanctuary-and-clicker.md)

## 1. Information asymmetry

### Witnessing (original)
Traumatic events (e.g. a Church sacrifice) do **not** spread to the whole Sanctuary automatically. They are added only to the `known_events` list of cards **present in the room** at that moment.

### Tavern gossip (original)
When a witness enters the Tavern, it passes the information to other cards based on its `CHA` and the **relationships** graph.

> **[PROPOSAL]** Gossip roll per (teller, listener) pair per Tavern tick:
> `chance = base 20% + CHA_bonus × 5% + trust(listener→teller) × 0.3%`
> - Each retelling has a **distortion** chance (`10% − INT_bonus × 2%`): the event's impact or culprit can shift. Gossip is not always true.
> - Flaw `Gossip` doubles the base chance; a Tavern law can raise/lower it.
> - Emits `OnGossipSpread(event_id, from_card, to_card, distorted)`.

## 2. Relationships

Each card stores per-card `{ trust, fear, admiration }` (−100..100). Memories (`memories[]`) carry an `impact` and a `target_card_id`; they change relationships when created and decay slowly.

> **[PROPOSAL]**
> - Memory decay: `impact` moves 1 toward 0 per in-game day, unless the memory is tagged `trauma` (no decay).
> - Relationship change from shared events: survived together (+trust), saved me (+admiration, +trust), abandoned me (−trust, memory), sacrificed someone I liked (−trust toward Master, see below).
> - The **Master** is a node in the graph too (`card.relationships["master"]`), driving faith changes.

## 3. Organic cliques and factions (original)

Cards with **similar trauma** or with **faith below a threshold** automatically form sub-groups (e.g. *Church Dissenters*). Cliques may:
- hide weak cards (protect them from sacrifice),
- skim resources (**Black Market**),
- plan **Night Desertion**.

> **[PROPOSAL]** Clique formation runs once per in-game day:
> 1. Build a graph with edges where `trust > 40`.
> 2. Find connected components of size ≥ 3.
> 3. Classify by shared memories/tags and average faith/awareness → faction archetype (see [Factions & Awakening](../01-lore/factions-and-awakening.md#3-organic-factions)).
> 4. A faction gets a **leader** (highest `CHA + AMB`), an **agenda** (one of a fixed set of goal actions), and a **secrecy** value (how hard it is for the Master to see).

## 4. Faction actions

| Action | Trigger | Effect | Counter |
|---|---|---|---|
| Hide card | Church sacrifice planned for a member | Card unavailable for sacrifice | Watchtower, loyal informant |
| Black Market | Low faith + scarcity | −X% resource income; contraband items appear | Laws, audits (stress ↑) |
| Night Desertion | Very low faith + Way Home agenda | Cards leave on an unsanctioned expedition; may never return | Incentives, raising faith, guards |
| Sabotage | Lucid/Dissenters + recent grievance | Building damage, failed forge | Investigation event |
| Negotiation | Awakening-stage leader | Opens a Master dialogue with demands | Accept / refuse / compromise |

## 5. Debugging and visibility

- The Master sees factions only through **evidence** (graffiti, missing resources, overheard barks) until secrecy is broken *(proposal)*.
- Developer overlay shows the full graph, gossip propagation, and why each faction exists (see [Utility AI](../03-tech/utility-ai.md#6-debugging)).
