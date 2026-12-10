# Roadmap

> **Status:** Draft · **Related:** [Engine & Architecture](../03-tech/engine-and-architecture.md), [Open Questions](open-questions.md)

Original rule: **deliver each phase working and testable before moving on.** Build the core loop first (MVP), then add layers.

The original plan had 6 phases over 15 weeks. Adding **Phase 0** (setup), **Phase G** (gacha + backend) and **Phase M** (mobile & release readiness) — and the PC + mobile scope — makes that estimate too optimistic.

> **[PROPOSAL]** Week estimates below assume one full-time developer and are rough. Re-estimate after Phase 1 using real velocity. **[OPEN]**

## Phase 0 — Project setup (week 1)
- [ ] Install and pin Godot 4.x; create the project with the layout in [Engine & Architecture](../03-tech/engine-and-architecture.md#3-godot-project-layout).
- [ ] Autoload stubs: `EventBus`, `GameData`, `Dice`, `SaveSystem`, `SimClock`; `RngService`.
- [ ] Choose and install a test framework (GUT or gdUnit4); one passing test.
- [ ] `tools/validate_data.gd` skeleton; CI (GitHub Actions) running tests + validation headless.
- [ ] Export a blank build to Windows and Android to prove the pipeline.

**Done when:** a blank project builds for PC and Android, and CI is green.

## Phase 1 — Core data & d20 fate engine (weeks 2–3)
- [ ] `CharacterCard` model with 10 visible + 4 hidden stats and the stat bonus formula.
- [ ] `DiceRoller`: `1d20`, Advantage/Disadvantage, natural 1/20 events, seeded streams.
- [ ] Simple test console/UI window for rolling and inspecting cards.
- [ ] JSON templates for at least 5 professions: Firefighter, Welder, Paramedic, Stockbroker, Butcher.
- [ ] Procedural card generator (profession + star budget + name pools).
- [ ] Save/load of a world with cards (round-trip test).

**Done when:** you can generate 20 cards, roll checks with/without Advantage, save, reload and get identical state.

## Phase 2 — Living Sanctuary & Utility AI (weeks 4–7)
- [ ] Greybox 2D top-down map with the 5 buildings (Farm, Forge, Tavern, Training Hall, Church).
- [ ] `UtilityBrain` with base needs and stat-weighted action selection + **debug score table**.
- [ ] `SocialGraph`: witnessing, Tavern gossip, trust/grudge changes; awareness stages (Shock, Suspicion, Awakening).
- [ ] Church sacrifice, Soul Echo inheritance; Incentive Board and Sanctuary Laws.
- [ ] Sanctuary Log and offline catch-up (coarse).

**Done when:** 10 cards live autonomously for an in-game week; a sacrifice produces witnesses, gossip, and at least one faith change you can trace in the debug UI.

## Phase 3 — Clicker intervention layer (weeks 8–9)
- [ ] Divine Pressure (Overclock) with fatigue/injury risk.
- [ ] Rhythm Forging mini-game and `SentientItem` creation.
- [ ] System Heat bar and overflow triggers (raid signal placeholder, Hunter spawn hook).
- [ ] Dice Bending UI hooked to Divine Energy and awareness.

**Done when:** active play measurably beats idle play, and abusing it reliably causes heat overflow.

## Phase 4 — Rifts, camp & FRP events (weeks 10–13)
- [ ] Room-based procedural floor generator with trap/exploration d20 checks (seeded).
- [ ] 5-card squad AI (`SquadCaptainAI`), crisis dilemmas (rescue vs loot), branching narrative rooms (EventNode data).
- [ ] Short/Long Rest, hidden `PER` watch roll, ambushes, campfire dialogue templates.
- [ ] `DeathSaveManager` with permadeath and corpse/item drop.

### ★ Milestone: MVP / vertical slice (end of week 13)
Offline build with: Sanctuary + 5 buildings + social sim + clicker + one Rift stratum (5 floors) + **mock gacha** (local rates, fake currency) + save/load. Playtest with 5+ external players. Go/no-go for the remaining layers.

## Phase 5 — Avatar Descent (weeks 14–17)
- [ ] `AvatarController`: move, dodge, parry, combos, 3 skills — PC input profile.
- [ ] Touch input profile (virtual joystick, buttons, swipe dodge).
- [ ] Stats → physics (`AGI`, `END`, `STR`); faith-based input latency and refusal.
- [ ] Awakened (limit break) trigger for impossible boss victories.

**Done when:** a descended fight feels good on both mouse+keyboard and a phone, and low-faith cards are noticeably harder to control.

## Phase G — Gacha, accounts & backend (weeks 18–22)
- [ ] Backend decision (see [Backend & Online](../03-tech/backend-and-online.md#4-backend-options)) and account/auth.
- [ ] Server-authoritative summon service: banners, rates, pity, history.
- [ ] Gacha UI + reveal; odds disclosure screen.
- [ ] Economy simulation and rate tuning.
- [ ] Cloud save / cross-progression.
- [ ] IAP integration in **test/sandbox mode** only.

**Done when:** pulls are decided server-side, pity is correct under automated tests, and the odds screen matches server config.

## Phase 6 — Void piracy & async PvP (weeks 23–27)
- [ ] Ship modules (`ShipBuilder`) and Engine Room.
- [ ] Ghost Data snapshot upload/download; server-resolved raids.
- [ ] 48 h vassalage, Protection Shield, Uprising Ambush.
- [ ] Global Salvage Contracts on the Incentive Board; offline Sanctuary Log for raids.

## Phase M — Mobile & release readiness (weeks 28+)
- [ ] Performance pass on target low/mid devices.
- [ ] Store compliance (odds disclosure, age ratings, privacy policy, regional loot-box handling).
- [ ] Localisation pipeline (English first; Turkish second *(proposal)*).
- [ ] Analytics, crash reporting, live-ops tooling.
- [ ] Closed beta → soft launch.

## Dependencies

```
Phase 0 → 1 → 2 → 3 ─┐
                     ├→ 4 → [MVP] → 5 → G → 6 → M
                     │
     (G's backend decision can be researched in parallel with 4–5)
```
