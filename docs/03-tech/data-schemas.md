# Data Schemas

> **Status:** Draft · **Related:** [Engine & Architecture](engine-and-architecture.md#5-data-pipeline), [Cards & Stats](../02-design/cards-and-stats.md), [Glossary](../05-production/glossary.md)

All cards, professions, items and events are read from external data (original plan). Field names below are the **canonical `snake_case`** form.

> **Note on naming:** the original plan's JSON used `camelCase` (`starRating`, `isAwakened`…). **[PROPOSAL]** switch to `snake_case` to match GDScript conventions. The mapping is 1:1 (`starRating → star_rating`, `realWorldBackground → real_world_background`, `dndClass → rpg_class`, etc.).

Every document carries `"schema_version": <int>` for migrations (see [Save & Determinism](save-and-determinism.md#4-versioning-and-migration)).

## 1. CharacterCard (runtime instance)

Original schema, converted:

```json
{
  "schema_version": 1,
  "id": "card_041",
  "name": "Kemal 'Spark' Arslan",
  "star_rating": 1,
  "is_awakened": false,
  "real_world_background": "welder",
  "rpg_class": "artificer",
  "subclass": "plasma_smith",
  "level": 3,
  "alignment": { "law_chaos": "lawful", "good_evil": "neutral" },
  "bond": "Protecting the young apprentices at the Sanctuary",
  "flaw": "distrusts_authority",
  "stats": {
    "STR": 14, "AGI": 10, "END": 15, "INT": 13, "PER": 12,
    "WIL": 16, "CHA": 9, "LCK": 11, "AMB": 12, "ATT": 13
  },
  "hidden_stats": { "awareness": 48, "faith": 62, "stress": 25, "exhaustion": 10 },
  "feats": ["son_of_fire", "armor_patch"],
  "attuned_items": ["item_sentient_cleaver_01"],
  "max_attunement": 3,
  "memories": [
    {
      "event_id": "mem_01",
      "description": "On floor 14 the Driver fell asleep on watch; we were ambushed.",
      "target_card_id": "card_012",
      "impact": -35
    }
  ],
  "relationships": {
    "card_012": { "trust": -40, "fear": 10, "admiration": 5 }
  },
  "current_aspiration": "salvage_lost_torch_floor_15"
}
```

> **[PROPOSAL]** additional runtime fields: `hp`, `max_hp`, `xp`, `known_events: []`, `location: {area, id}`, `injuries: []`, `last_earth_memory`, `pulled_at` (timestamp), `origin: "tether" | "church" | "event"`, `soul_echo: {from_card_id, kind, payload} | null`, `death_saves: {successes, failures} | null`, `tags: []` (e.g. `trauma_church`).

## 2. SentientItem

```json
{
  "schema_version": 1,
  "id": "item_sentient_cleaver_01",
  "name": "The Butcher's Scream",
  "base_type": "heavy_cleaver",
  "requires_attunement": true,
  "soul_origin_card_id": "card_007",
  "item_alignment": "chaotic_neutral",
  "item_willpower": 14,
  "active_skill_id": "plasma_chain_pull",
  "curse": "bloodlust_on_low_hp"
}
```

(The original id `card_007_sacrificed` encoded state in the id; **[PROPOSAL]** keep ids stable and mark the card's state with `status: "sacrificed"` instead.)

## 3. ProfessionDef (template) — **[PROPOSAL]**

```json
{
  "schema_version": 1,
  "id": "welder",
  "display_name": "Welder",
  "rpg_class": "artificer",
  "subclasses": ["plasma_smith"],
  "stat_weights": { "STR": 1.2, "END": 1.2, "INT": 1.3, "CHA": 0.8 },
  "proficiencies": ["forge", "repair", "plasma_tools"],
  "starting_feats": ["armor_patch"],
  "flaw_pool": ["distrusts_authority", "stubborn", "insomniac"],
  "bond_pool": ["protect_apprentices", "build_something_that_lasts"],
  "last_memory_pool": ["sparks_then_scaffolding_gave_way"],
  "work_affinity": { "forge": 1.5, "farm": 0.8 }
}
```

## 4. BuildingDef — **[PROPOSAL]**

```json
{
  "schema_version": 1,
  "id": "forge",
  "display_name": "Forge",
  "key_stats": ["STR", "INT"],
  "worker_slots_by_level": [2, 2, 3, 3, 4, 4, 4, 5, 5, 5],
  "base_output": { "materials": 4 },
  "upkeep": { "food": 1 },
  "overclock": { "energy_cost": 1, "heat_per_click": 0.5, "injury_threshold": 1.5 }
}
```

## 5. EventNode — **[PROPOSAL]**

Narrative rooms, camp events and Sanctuary events share one node format:

```json
{
  "schema_version": 1,
  "id": "rift_drowned_chapel_01",
  "context": "rift",
  "conditions": { "min_floor": 6, "tags_any": ["drowned_cities"] },
  "text": "A chapel half-sunk in black water. Someone is still ringing the bell.",
  "options": [
    {
      "id": "investigate",
      "label": "Wade in and find the bell-ringer",
      "check": { "stat": "PER", "dc": 15 },
      "on_success": [ { "op": "grant_item", "item": "item_bell_clapper" } ],
      "on_failure": [ { "op": "add_stress", "amount": 15, "target": "actor" } ],
      "on_nat1":   [ { "op": "spawn_encounter", "encounter": "drowned_choir" } ],
      "memory": { "description": "The bell in the drowned chapel", "impact": -10 }
    },
    { "id": "leave", "label": "Leave it ringing", "on_choose": [] }
  ]
}
```

Effects (`op`) are a closed, validated list (e.g. `grant_item`, `add_stress`, `change_faith`, `spawn_encounter`, `add_memory`, `goto_node`). No scripting inside data.

## 6. BannerDef — **[PROPOSAL]**

```json
{
  "schema_version": 1,
  "id": "banner_first_responders_01",
  "type": "featured",
  "starts_at": "2027-03-01T00:00:00Z",
  "ends_at": "2027-03-21T00:00:00Z",
  "featured": ["card_firefighter_ayse_5"],
  "rates": { "5": 0.015, "4": 0.10, "3": 0.30, "2": 0.335, "1": 0.25 },
  "pity": { "soft_start": 60, "hard": 80, "featured_guarantee": true }
}
```

The **authoritative** banner config lives on the server; the client copy is display-only. See [Backend & Online](backend-and-online.md).

## 7. Validation rules

- IDs: `^[a-z0-9_]+$`, unique per type.
- All references (`target_card_id`, `active_skill_id`, `rpg_class`…) must resolve.
- Stats 1–30; hidden stats 0–100; relationship values −100..100.
- `len(attuned_items) <= max_attunement`.
- Banner rates sum to 1.0 (± 1e-6).
- A `tools/validate_data.gd` headless script enforces these in CI.
