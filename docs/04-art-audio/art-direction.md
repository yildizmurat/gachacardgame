# Art Direction & Audio

> **Status:** Draft — mostly **[PROPOSAL]** · **Related:** [Vision & Pillars](../00-vision/vision-and-pillars.md), [World Bible](../01-lore/world-bible.md), [Avatar Combat](../02-design/avatar-combat.md)

## 1. Direction (original)

- **One 2D top-down visual language** for every layer.
- Atmosphere: dark, ink-heavy, gothic. Character readability: clear silhouettes and state icons as in colony sims.
- The **same character sprite and animation set** is used in the Sanctuary, Rifts, and Avatar Descent.

These references describe *tone and readability goals* only; all art is original.

## 2. Visual pillars **[PROPOSAL]**

1. **Ink and ember.** Near-black backgrounds, ink-wash shadows, warm light only where there is life (fires, forges, souls). Light is a gameplay signal: lit = safe/known.
2. **Silhouette first.** Every profession is recognisable in silhouette at 32 px tall (helmet, apron, cleaver, briefcase…).
3. **Wrongness.** Pulled people are slightly Void-touched — an extra seam of light, a cracked shadow. Awakened cards glow (Void Glimmer).
4. **Readable chaos.** Effects never hide characters; UI colours for status are reserved (no decorative use).

## 3. Palette **[PROPOSAL]**

| Role | Colour idea |
|---|---|
| Void / background | Blue-black, desaturated violet |
| Sanctuary stone | Cold greys, rust |
| Life / safety | Ember orange, candle yellow |
| Faith | Pale gold |
| Awareness / Void Glimmer | Cyan-white |
| Danger / heat | Deep red → white-hot as System Heat rises |
| Rot / curse | Sickly green |

## 4. Characters and animation

- Top-down **3/4 view**, 4 directions (8 if budget allows), body base ~32–48 px tall at 1× *(decide in Phase 0 with a test sprite)*.
- **Modular paper-doll**: body type × head × hair × profession outfit × held item, so procedural 1★–3★ cards stay varied; featured 4★/5★ cards get unique outfits and portrait art.
- Card **portrait art** (for the gacha reveal and card UI) is a separate, higher-detail illustration style.
- Required animation states: see [Avatar Combat](../02-design/avatar-combat.md#5-shared-animation-set).

## 5. UI

- Diegetic touches: the Sanctuary Log as a ledger, the Incentive Board as a pinned board, dice as physical bone/iron dice.
- System Heat bar lives on the screen edge (original) — as a creeping red vignette plus a precise bar.
- **PC + mobile:** design at 1920×1080; minimum touch target 44×44 pt; critical info never only in hover tooltips; safe-area aware.
- Hidden stats are shown as moods/icons, not numbers (debug overlay excepted).
- Accessibility: colour-blind safe status icons (shape + colour), text scaling, reduced screen shake, rhythm mini-game with visual metronome.

## 6. Gacha reveal

- The Tether pull reveal shows **the moment of crisis on Earth** fading into the Void, then the card.
- Star reveal must be honest: no fake-out animations that imply a higher rarity than the result (see [Gacha & Economy](../02-design/gacha-and-economy.md#8-regulation-and-ethics-checklist)).

## 7. Audio **[PROPOSAL]**

- **Music:** sparse, low drones in the Void; warmer acoustic instruments in the Sanctuary (each building adds a layer as it is built); percussive, rhythmic tracks in combat; the Forge mini-game has its own beat-synced track.
- **SFX:** heavy, physical (metal, stone, wet ground). Dice have a distinctive sound per outcome (nat 20 / nat 1 stingers).
- **Voice:** short barks per profession (non-verbal grunts or a few words), localised later.
- System Heat raises a rising tinnitus-like tone layer.
