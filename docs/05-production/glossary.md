# Glossary (TR ↔ EN)

> **Status:** Draft · **Owner:** Design · **Related:** [README](../README.md), [open-questions](open-questions.md)

The original plan was written in Turkish. All docs and code use the **English term** below. Code identifiers use the form in the last column. If you add a term, add it here first.

## Core concepts

| Turkish (original) | English (docs) | Code identifier | Notes |
|---|---|---|---|
| Boşluk Efendisi | Void Master | — | Working title of the game. |
| Efendi | the Master | `Master` | The player. Never shown on screen as a body. |
| Boşluk | the Void | `Void` | The space between dimensions. |
| Sığınak | Sanctuary | `Sanctuary` | The player's drifting base. |
| Kart / Karakter Kartı | Card / Character Card | `CharacterCard` | A pulled human. |
| Yıldız | Star rating | `star_rating` | 1★–5★. |
| Gerçek dünya mesleği | Profession (real-world background) | `profession` / `real_world_background` | Firefighter, Welder… |
| Sınıf / Alt sınıf | Class / Subclass | `rpg_class`, `subclass` | d20-style classes. See [character-archetypes](../01-lore/character-archetypes.md). |
| Çekim / Çağırma | Pull / Summon (lore: *the Tether*) | `SummonService` | The gacha. See [gacha-and-economy](../02-design/gacha-and-economy.md). |

## Stats

| Turkish | English | Code | Notes |
|---|---|---|---|
| Güç | Strength | `STR` | |
| Çeviklik | Agility | `AGI` | |
| Dayanıklılık | Endurance | `END` | |
| Zeka | Intelligence | `INT` | |
| Algı | Perception | `PER` | |
| İrade | Willpower | `WIL` | |
| Karizma | Charisma | `CHA` | |
| Şans | Luck | `LCK` | |
| — | Ambition *(proposed meaning)* | `AMB` | **[OPEN]** Undefined in original. |
| — | Attunement aptitude *(proposed meaning)* | `ATT` | **[OPEN]** Undefined in original. |
| Farkındalık | Awareness | `awareness` | Hidden, 0–100. |
| İnanç | Faith | `faith` | Hidden, 0–100. |
| Stres | Stress | `stress` | Hidden, 0–100. |
| Bitkinlik | Exhaustion | `exhaustion` | Hidden, 0–100. |
| Sadakat Katsayısı | Loyalty Coefficient | `loyalty_coefficient` | Derived from faith + awareness. |

## Awareness stages and limit break

| Turkish | English | Code | Notes |
|---|---|---|---|
| Şok evresi | Shock stage | `AwarenessStage.SHOCK` | awareness 0–30 *(proposed bands)* |
| Şüphe evresi | Suspicion stage | `AwarenessStage.SUSPICION` | awareness 31–70 |
| Uyanış evresi | Awakening stage | `AwarenessStage.AWAKENING` | awareness 71–100 |
| Uyanış / Sınır Kırma | Awakened (limit break) | `is_awakened` | **Name collision** with the Awakening stage — see [open-questions](open-questions.md#q-naming). |
| Boşluk Parıltısı | Void Glimmer | `void_glimmer` | PvP radar visibility of awakened cards. |

## Sanctuary and clicker

| Turkish | English | Code |
|---|---|---|
| İlahi Müdahale | Divine Intervention | `ClickerIntervention` |
| İlahi Basınç (Overclock) | Divine Pressure (Overclock) | `overclock` |
| İlahi Enerji | Divine Energy | `DivineEnergy` |
| Zar Bükme | Dice Bending | `dice_bend` |
| Sistem Isısı / Kaos Barı | System Heat (Chaos Bar) | `SystemHeat` |
| Tarım | Farm | `Building.FARM` |
| Demircilik | Forge | `Building.FORGE` |
| Taverna | Tavern | `Building.TAVERN` |
| Antrenman Odası | Training Hall | `Building.TRAINING_HALL` |
| Kilise | Church | `Building.CHURCH` |
| Kurban | Sacrifice | `ChurchSacrifice` |
| Ruh Yankısı | Soul Echo | `soul_echo` |
| Bilinçli Eşya / Silah | Sentient Item / Weapon | `SentientItem` |
| Uyumlanma | Attunement | `attuned_items`, `max_attunement` |
| Ritimli dövme | Rhythm Forging | `RhythmForge` |
| Teşvik / Ödül Panosu | Incentive Board | `IncentiveBoard` |
| Sığınak Yasaları | Sanctuary Laws | `SanctuaryLaw` |
| Sosyal Mühendislik | Social Engineering | — |
| Sığınak Günlüğü | Sanctuary Log | `SanctuaryLog` |

## Social simulation

| Turkish | English | Code |
|---|---|---|
| Tanıklık Sistemi | Witnessing | `known_events` |
| Dedikodu | Gossip | `OnGossipSpread` |
| İlişki grafiği | Social Graph | `SocialGraph` |
| Güven / Korku / Hayranlık | Trust / Fear / Admiration | `trust`, `fear`, `admiration` |
| Anı | Memory | `memories` |
| Bağ / Kusur | Bond / Flaw | `bond`, `flaw` |
| Hedef / Arzu | Aspiration | `current_aspiration` |
| Klik / Fraksiyon | Clique / Faction | `Faction` |
| Kilise Karşıtları | Church Dissenters | — |
| Kara Borsa | Black Market | — |
| Gece firarı | Night Desertion | — |

## Dungeon and combat

| Turkish | English | Code |
|---|---|---|
| Zindan yarığı | Rift (dungeon) | `Rift` / `DungeonGenerator` |
| Kat | Floor | `floor` |
| Anlatı odası | Narrative Room | `EventNode` |
| Kısa / Uzun Dinlenme | Short / Long Rest | `CampSystem` |
| Nöbet | Watch | `watch` |
| Pusu | Ambush | — |
| Avcı | Hunter (elite) | — |
| Ölüm Kurtarma Zarları | Death Saves | `DeathSaveManager` |
| Kalıcı ölüm | Permadeath | — |
| Ekip kaptanı | Squad Captain | `SquadCaptainAI` |
| Beden İnmesi | Avatar Descent | `AvatarController` |
| Avantaj / Dezavantaj | Advantage / Disadvantage | `DiceRoller` |
| Doğal 20 / Doğal 1 | Natural 20 / Natural 1 | — |
| Zorluk Derecesi | Difficulty Class (DC) | `dc` |

## Void piracy

| Turkish | English | Code |
|---|---|---|
| Boşluk Korsanı | Void Pirate | — |
| Turbo uzay motoru | Turbo Void Engine | — |
| Gemi modülü (kanca, top, kalkan, çıkarma kapsülü) | Ship module (grapple, cannon battery, shield, boarding pod) | `ShipBuilder` |
| Hayalet Veri | Ghost Data | `GhostSnapshot` |
| Baskın | Raid | `RaidSimulator` |
| Vergiye Bağlama / Vasallık | Vassalage / Tribute | `vassalage` |
| Koruma kalkanı | Protection Shield | — |
| İsyan Pususu | Uprising Ambush | — |
| Global Kurtarma Kontratları | Global Salvage Contracts | `SalvageContract` |
