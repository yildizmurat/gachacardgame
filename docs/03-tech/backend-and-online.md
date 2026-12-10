# Backend & Online

> **Status:** Draft — mostly **[OPEN]** · **Related:** [Gacha & Economy](../02-design/gacha-and-economy.md), [Void Piracy & PvP](../02-design/void-piracy-pvp.md), [Save & Determinism](save-and-determinism.md)

The original plan assumes local saves and offline simulation. Adding **paid gacha** and **async PvP** means some state must be **server-authoritative**.

## 1. What must be server-side

| Feature | Why |
|---|---|
| Gacha pulls, rates, pity counters | Paid outcomes cannot be decided by the client (cheating, regulation). |
| Premium currency (Void Shards), Tethers | Purchase receipts must be validated server-side. |
| Card ownership (at least of pulled 4★/5★) | Prevents duplication/injection. |
| Ghost Data snapshots | Other players need to download them. |
| Raid results, tribute, vassalage timers | Affects other players. |
| Salvage contracts, escrow | Multi-player economy. |
| Banner schedule | Live-ops control. |

## 2. What can stay client-side

Sanctuary simulation, social sim, Rift runs (PvE), Avatar Descent, offline catch-up. The server stores the save as a blob for **cloud save / cross-progression** and spot-checks key values.

> **[PROPOSAL]** "Trust but verify": PvE progression is client-simulated; outcomes that grant **premium-equivalent value** (rare drops, Awakening, Church sacrifice results of 4★) are submitted with seed + inputs and can be re-simulated server-side asynchronously. Suspicious accounts are flagged, not blocked in real time.

## 3. Async PvP flow

1. Defender's client periodically uploads a **Ghost Data snapshot** (layout, defender cards, AI weights, modules) — a subset of the world state.
2. Attacker requests a target; server returns a snapshot + a raid seed.
3. Attacker's client simulates the raid (including optional Descent inputs) and submits the input log.
4. Server re-simulates deterministically (headless Godot) or validates plausibility, then applies tribute / shields / notifications.

> **[OPEN]** Full re-simulation requires running headless Godot on the server. Alternative: server-only auto-resolution for raids (no Descent in PvP). Recommendation for v1: **auto-resolved raids** on the server; add Descent to PvP later.

## 4. Backend options

> **[OPEN]** Decide in Phase G (before any online feature is built).

| Option | Pros | Cons |
|---|---|---|
| **Nakama** (Heroic Labs) | Open source, self-hostable or managed; official Godot client; server runtime for authoritative logic (TS/Go/Lua); leaderboards, storage, IAP validation | Must operate/host it or pay for managed |
| **Firebase** | Cheap start, auth, Firestore, Cloud Functions | No official Godot SDK (community plugins); authoritative logic in Cloud Functions |
| **PlayFab** | Mature live-ops, economy, IAP validation | No official Godot SDK (REST wrapper needed) |
| **Custom** (e.g. Go/Node + Postgres) | Full control | Most work; reinvents auth/IAP/live-ops |

**Recommendation:** evaluate **Nakama** first (Godot client + authoritative server runtime fit gacha + async PvP well).

## 5. Accounts and cross-progression

> **[PROPOSAL]** Anonymous device account on first launch → link to Steam / Google Play Games / Game Center / email. One account shared between PC and mobile. Purchases are platform-specific but the resulting currency is account-wide (check each store's policy on cross-platform currency — **[OPEN]**).

## 6. Offline play

- PvE fully playable offline.
- Gacha, PvP, contracts, and purchases require a connection.
- On reconnect, the local save is reconciled with the server (server wins for premium/gacha fields).
