# CLAUDE.md — Void Master (Boşluk Efendisi)

Instructions for AI coding assistants working in this repository.

## Read first
- Documentation index: [docs/README.md](docs/README.md). The docs are the source of truth; code follows them.
- Terms and code identifiers: [docs/05-production/glossary.md](docs/05-production/glossary.md).
- Current phase and acceptance criteria: [docs/05-production/roadmap.md](docs/05-production/roadmap.md).
- Unresolved decisions: [docs/05-production/open-questions.md](docs/05-production/open-questions.md). Do not silently decide an `[OPEN]` item in code — ask, or implement behind a config value and note it.
- `docs/archive/original-plan-tr.md` is the frozen original plan (Turkish). Do not edit it.

## Stack
- Godot 4 (pinned version, see roadmap Phase 0) + **GDScript** with static typing.
- Targets: Windows (Steam), Android, iOS.

## Coding principles (from the original plan)
1. **Decoupled and event-driven.** Systems communicate through the `EventBus` autoload. Combat never updates UI directly; it emits events such as `death_save_rolled`, `card_awakened`, `gossip_spread`.
2. **Data-driven.** Cards, professions, classes, items, events and banners live in `res://data/` JSON, validated by `GameData`. No gameplay numbers hard-coded in scripts.
3. **Deterministic and saveable.** All randomness goes through named, seeded streams in `RngService` — never global `randi()`/`randf()` in simulation code. The whole world state serialises to one JSON document. Store 64-bit seeds/states as strings in JSON.
4. **Greybox first.** Prove mechanics with simple shapes and debug output (e.g. the Utility AI score table) before visual polish.
5. **Working core loop first.** Deliver each roadmap phase working and testable before starting the next.
6. **Simulation is headless.** Model code in `model/`, `ai/`, etc. must run without the scene tree (tests, offline sim, server verification).
7. **Paid outcomes are server-authoritative.** Gacha results, pity and premium currency are never decided on the client.

## Conventions
- `snake_case` files, functions, variables and data fields; `PascalCase` classes; `UPPER_SNAKE` constants.
- Docs and code in English. Player-facing text goes through localisation keys.
- When you change a mechanic, update the matching doc in the same change.
