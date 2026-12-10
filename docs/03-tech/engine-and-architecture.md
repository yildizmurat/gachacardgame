# Engine & Architecture

> **Status:** Draft · **Related:** [Data Schemas](data-schemas.md), [Utility AI](utility-ai.md), [Save & Determinism](save-and-determinism.md), [Backend & Online](backend-and-online.md)

## 1. Engine decision

- **Godot 4 (latest stable 4.x) + GDScript** — decided.
- Pin the exact Godot version in Phase 0 (`project.godot` + a `GODOT_VERSION` note in the root README) and upgrade only deliberately.
- Renderer: **Compatibility** or **Mobile** renderer for broadest device support *(proposal: start with Mobile; verify on a low-end Android device in Phase 0)*.
- Export targets: Windows (Steam), Android, iOS. *(Proposal: Linux/macOS later.)*

## 2. Architectural principles (from the original plan §8)

1. **Single responsibility and event-driven communication.** Combat never updates UI directly; it emits events through the `EventBus` (e.g. `death_save_rolled`, `card_awakened`, `gossip_spread`).
2. **Deterministic, saveable state.** All randomness (dice, dungeon generation) is seedable; the entire world state serialises to a single JSON document. See [Save & Determinism](save-and-determinism.md).
3. **Playable greybox first.** Validate mechanics with simple shapes and clear debug logs (e.g. the Utility AI score table) before visual polish.
4. **Data-driven.** Cards, professions, classes, items and events are defined in external data files, not code.
5. **Loose coupling.** Systems talk through the EventBus and shared data, not direct references.

## 3. Godot project layout

The original `.cs` folder plan, translated to Godot conventions (`snake_case` files, one `class_name` per script):

```text
res://
  project.godot
  data/                        # authored JSON (source of truth for content)
    professions/               # real-world profession templates
    classes/                   # class & skill definitions
    cards/                     # hand-written featured cards
    items/                     # normal, cursed, sentient items
    events/                    # Rift, camp and Sanctuary event nodes
    banners/                   # gacha banner definitions (client display copy)
    names/                     # name & nickname pools
  core/                        # autoloads and shared services
    event_bus.gd               # Autoload "EventBus": global signals
    game_data.gd               # Autoload "GameData": loads/validates data/ into typed Resources
    dice_roller.gd             # Autoload "Dice": d20, advantage/disadvantage, nat 1/20
    rng_service.gd             # Named, seedable RNG streams
    save_system.gd             # Autoload "SaveSystem": world state ⇄ JSON, offline sim
    sim_clock.gd               # Autoload "SimClock": ticks, time scale, offline catch-up
  model/                       # plain data classes (Resource / RefCounted), no nodes
    character_card.gd
    sentient_item.gd
    building_state.gd
    world_state.gd
  ai/
    utility_brain.gd           # action scoring and selection
    actions/                   # one script per action (farm_work.gd, flee.gd, sabotage.gd…)
    considerations/            # reusable scoring curves
    social_graph.gd            # gossip, relationships, factions
    squad_captain_ai.gd        # in-Rift formation and crisis decisions
  sanctuary/
    building_system.gd
    clicker_intervention.gd    # Divine Pressure, Dice Bending hooks
    rhythm_forge.gd
    system_heat.gd
    church_sacrifice.gd        # sacrifice, Soul Echo, Sentient Weapons
    incentive_board.gd
    sanctuary_laws.gd
  rift/
    dungeon_generator.gd
    camp_system.gd
    death_save_manager.gd
  avatar/
    avatar_controller.gd       # top-down hack-and-slash
    input_profiles/            # pc_input.gd, touch_input.gd
  piracy/
    ship_builder.gd
    raid_simulator.gd
  gacha/
    summon_service.gd          # client facade; outcomes come from the server
    pity_display.gd
  online/
    backend_client.gd          # wraps the chosen backend SDK
  ui/
    base_hud/  dice_overlay/  action_hud/  void_map/  sanctuary_log/  debug/
  scenes/
    main.tscn  sanctuary.tscn  rift.tscn  avatar_test.tscn
  tests/                       # unit tests (GUT or gdUnit4 — [OPEN])
  tools/                       # editor/headless scripts: data validator, economy sim
```

Mapping from the original plan: `DiceRoller.cs → core/dice_roller.gd`, `EventBus.cs → core/event_bus.gd`, `SaveSystem.cs → core/save_system.gd`, `UtilityBrain.cs → ai/utility_brain.gd`, `ActionDefinitions.cs → ai/actions/*`, `SocialGraph.cs → ai/social_graph.gd`, `SquadCaptainAI.cs → ai/squad_captain_ai.gd`, `BuildingSystem.cs → sanctuary/building_system.gd`, `ClickerIntervention.cs → sanctuary/clicker_intervention.gd`, `ChurchSacrifice.cs → sanctuary/church_sacrifice.gd`, `DungeonGenerator.cs → rift/dungeon_generator.gd`, `CampSystem.cs → rift/camp_system.gd`, `AvatarController.cs → avatar/avatar_controller.gd`, `DeathSaveManager.cs → rift/death_save_manager.gd`, `ShipBuilder.cs → piracy/ship_builder.gd`, `RaidSimulator.cs → piracy/raid_simulator.gd`, UI scripts → `ui/*`.

## 4. Model vs view

- **Simulation state lives in `model/`** as plain data objects inside one `WorldState`. Nodes in scenes are **views** that read the model and listen to EventBus signals.
- Simulation must be runnable **headless** (no scene tree needed for AI, economy, offline catch-up, raid resolution). This enables tests, offline sim, and server-side verification.

## 5. Data pipeline

> **[PROPOSAL]**
> - Content is authored as JSON in `data/` (diff-friendly, editable outside Godot, shareable with a backend).
> - `GameData` loads all JSON at startup, validates it against the schemas in [Data Schemas](data-schemas.md), and builds typed objects (`class_name ProfessionDef extends Resource`, etc.).
> - Validation errors fail loudly in debug builds; a `tools/validate_data.gd` headless script runs in CI.

## 6. EventBus

> **[PROPOSAL]** A single autoload declaring typed signals, grouped by domain:

```gdscript
# core/event_bus.gd  (Autoload name: EventBus)
extends Node

# Dice
signal dice_rolled(result: Dictionary)          # {roller_id, sides, rolls, kept, natural, total, dc, success}
signal dice_bent(card_id: String, cost: int)

# Cards
signal card_awakened(card_id: String)
signal card_stat_changed(card_id: String, stat: StringName, old_value: int, new_value: int)

# Social
signal event_witnessed(event_id: String, witness_ids: PackedStringArray)
signal gossip_spread(event_id: String, from_id: String, to_id: String, distorted: bool)
signal faction_formed(faction_id: String)

# Rift
signal death_save_rolled(card_id: String, successes: int, failures: int)
signal card_died(card_id: String, rift_id: String, room_id: String)

# Sanctuary
signal system_heat_changed(value: float)
signal system_heat_overflow(kind: StringName)
```

Rules: signal names are past-tense `snake_case`; payloads are IDs and plain values, never node references.

## 7. GDScript conventions

- **Static typing everywhere** (`var hp: int`, typed arrays, typed function signatures). Enable the "untyped declaration" warning as an error in project settings *(proposal)*.
- `class_name` for reusable types; autoloads have no `class_name`.
- `snake_case` for files, functions, variables; `PascalCase` for classes; `UPPER_SNAKE` for constants and enums.
- No randomness via the global `randi()`/`randf()` in simulation code — always use a named stream from `RngService`.
- Gameplay numbers live in data files or a `balance/` config, not as magic numbers in scripts.

## 8. Testing

> **[OPEN]** Choose between **GUT** and **gdUnit4** in Phase 0.

Minimum test coverage targets: `DiceRoller` (distribution, advantage, nat 1/20), stat bonus formula, Utility AI scoring for fixed inputs, save → load round-trip equality, deterministic dungeon generation from a seed.

## 9. Platform concerns

- **Input abstraction:** gameplay reads actions from the Input Map (`move`, `attack_light`, `dodge`, `skill_1`…); PC and touch profiles map to the same actions.
- **UI scaling:** design at 1920×1080 with `canvas_items` stretch; mobile safe areas respected. See [Art Direction](../04-art-audio/art-direction.md#5-ui).
- **Performance budget (mobile, proposal):** 60 FPS target / 30 FPS floor on a mid-range 2021 Android device; Sanctuary up to 40 cards; AI tick spread across frames.
