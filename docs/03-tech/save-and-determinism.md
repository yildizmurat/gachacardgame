# Save & Determinism

> **Status:** Draft · **Related:** [Engine & Architecture](engine-and-architecture.md), [Backend & Online](backend-and-online.md), [Utility AI](utility-ai.md)

Original requirement: **all randomness (dice, dungeon generation) must be seedable, and the whole world state must serialise to a single JSON file.**

## 1. Seeded RNG

> **[PROPOSAL]** `RngService` owns several independent `RandomNumberGenerator` streams, each seeded from the world seed + stream name:

| Stream | Used by |
|---|---|
| `dice` | All d20 / damage rolls |
| `dungeon` | Floor generation (per-floor sub-seed = hash(world_seed, rift_id, floor)) |
| `ai` | Utility AI tie-breaking / weighted selection |
| `social` | Gossip rolls, distortion |
| `loot` | Drops |
| `cosmetic` | Particles, barks — **not** saved, not deterministic |

Why separate streams: adding a roll in one system must not shift every other system's results (which would break replays and tests).

Godot specifics (verified against Godot docs):
- Initialise with `rng.seed = <int>`; setting `seed` resets the internal state.
- Save/restore the position in the sequence with the `rng.state` property. Only assign values obtained from `state` itself.
- **Pitfall:** `state` and `seed` are 64-bit integers; Godot's JSON parser reads numbers as floats, which loses precision. **Store them as strings in JSON** and convert back with `int(str)`.
- Never use global `randi()`/`randf()` in simulation code.

## 2. World state

> **[PROPOSAL]** One root object:

```json
{
  "schema_version": 1,
  "world_seed": "8234092384092384",
  "sim_time": 123456.5,
  "real_time_last_saved": "2027-01-10T18:22:00Z",
  "rng": { "dice": "…state…", "dungeon": "…", "ai": "…", "social": "…", "loot": "…" },
  "master": { "divine_energy": 120, "system_heat": 34.5 },
  "resources": { "food": 220, "materials": 90, "scrap": 15 },
  "cards": { "card_041": { … CharacterCard … } },
  "items": { "item_sentient_cleaver_01": { … } },
  "buildings": { "forge": { "level": 3, "condition": 0.92, "workers": ["card_041"] } },
  "laws": ["alcohol_ban"],
  "factions": { … },
  "rifts": { "rift_main": { "deepest_floor": 7, "corpses": [ … ] } },
  "expeditions": [ … ],
  "log": [ … recent Sanctuary Log entries … ]
}
```

- Saved to `user://saves/slot_<n>.json` with an atomic write (write temp file → rename).
- Keep the previous save as `.bak`.
- Gacha inventory and premium currency are **not trusted** from this file when online — the server is authoritative (see [Backend & Online](backend-and-online.md)).

## 3. Offline simulation

> **[PROPOSAL]**
> - On load, `elapsed = now − real_time_last_saved`, clamped to the offline cap (12 h default).
> - Run the simulation in **coarse mode**: production as closed-form math; social sim in hourly steps; AI decisions at low resolution; no Avatar Descent, no Dice Bending.
> - Dramatic outcomes (deaths, desertions, sacrifices) are converted into **pending decisions** in the Sanctuary Log where possible.
> - Guard against clock manipulation: if online, use server time; if offline, never grant more than the cap and ignore negative deltas.

## 4. Versioning and migration

- Every save and data file has `schema_version`.
- `SaveSystem` runs an ordered list of migration functions `migrate_1_to_2(dict) -> dict` until current.
- A test fixture save for each released version must load in CI.

## 5. Determinism checks (tests)

- Same seed → identical floor layout (hash compare).
- Same seed + same input log → identical raid result (needed for server verification).
- Save → load → save produces byte-identical JSON (stable key ordering).
