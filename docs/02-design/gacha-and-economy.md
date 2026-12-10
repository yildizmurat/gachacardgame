# Gacha & Economy

> **Status:** Draft — almost entirely **[PROPOSAL]**; the original plan does not cover gacha · **Related:** [Cards & Stats](cards-and-stats.md), [World Bible](../01-lore/world-bible.md#4-the-pull--how-people-arrive), [Backend & Online](../03-tech/backend-and-online.md)

Decision: **the game has gacha summoning.** Lore: every pull is the Master casting a **Tether** into our world and pulling a person through at a moment of crisis.

## 1. Design goals

1. Gacha supports the pillars — it must **not** make 1★ cards worthless (pillar 3).
2. Players should feel the moral weight of the Pull, but never be shamed for spending.
3. Fair and transparent: published rates, guaranteed pity, no hidden modifiers.
4. Compliant with platform and regional loot-box rules from day one.

## 2. Currencies

| Currency | Type | Earned from | Spent on |
|---|---|---|---|
| **Divine Energy** | Soft, in-session | Clicking, Sanctuary faith, buildings | Overclock, Dice Bending (from original plan) |
| **Food / Materials / Scrap** | Soft resources | Farm, Forge, Rifts | Upkeep, crafting, ships |
| **Void Shards** | Premium (paid + earnable) | Purchases, achievements, events, Rift milestones | Tethers, cosmetics, convenience |
| **Tethers** | Summon tickets | Shards, events, login rewards | 1 pull each |
| **Echo Dust** | Duplicate conversion | Duplicate cards, sacrifices | Card upgrades, targeted shop |

Rule: **Divine Energy can never be bought.** Bending fate must come from play, not money (keeps pillar 2 honest).

## 3. Banners

| Banner | Pool | Notes |
|---|---|---|
| **Standard Tether** | All non-limited cards | Permanent. |
| **Featured Tether** | Standard pool + 1–2 featured 4★/5★ with rate-up | Rotates every ~2–3 weeks. |
| **Beginner Tether** | Reduced cost, guaranteed 4★ within 10 pulls | One-time. |
| **Profession Tether** *(event)* | Only one profession group (e.g. "First Responders") | Helps players fill roles. |

## 4. Rates and pity (starting values for tuning)

| Star | Base rate |
|---|---|
| 5★ | 1.5 % |
| 4★ | 10 % |
| 3★ | 30 % |
| 2★ | 33.5 % |
| 1★ | 25 % |

- **10-pull guarantee:** at least one 3★ or higher.
- **Soft pity:** 5★ rate increases from pull 60 onward.
- **Hard pity:** guaranteed 5★ at pull 80 (per banner type).
- **Featured guarantee:** if a featured-banner 5★ is not the featured card, the next 5★ is.
- Pity counters are **server-side** and shown in the UI.

> **[OPEN]** Exact numbers need economy simulation. Build a spreadsheet/sim in the Gacha phase before locking values.

## 5. Duplicates

> **[OPEN]** Options:
> 1. **Echo Dust** only — duplicate converts to currency.
> 2. **Echo merge** — duplicate raises the original's stat ceiling (+1 per dupe, max 5) — risky for pay-to-win.
> 3. **Twin soul** — duplicate becomes a separate card with the same profession but a *different life* (another timeline). Lore-friendly, roster-filling.
>
> **Recommendation:** 3 for 1★–3★ (more people, more stories), 1 for 4★–5★ (avoid power stacking).

## 6. Gacha vs Church

Two card sources must have distinct roles:

| | Gacha (Tether) | Church (Sacrifice) |
|---|---|---|
| Cost | Tethers / Void Shards | A living card (+ resources) |
| Result | Random star, random card | **Exactly one star higher** than the sacrificed card |
| Extra | Pity, banners | Soul Echo inherited, or Sentient Weapon |
| Social cost | None | Witnesses' faith/awareness change, gossip, Church Dissenters |
| Monetised | Yes | **No** — Church is play-only |

> **[PROPOSAL]** Church sacrifice cannot exceed 4★ results (5★ only via Tether or rare events), so the Church stays a meaningful choice instead of a free 5★ machine. **[OPEN]**

## 7. Monetisation surface

> **[PROPOSAL]** Allowed: Tethers/Shards, battle pass ("Season Ledger") with free + paid tracks, cosmetic Sanctuary skins, card outfits, extra building queue slots, extra expedition squad slot.
>
> Not allowed: buying Divine Energy, buying System Heat reduction, buying Death Save successes, buying PvP shield time beyond the base rules.

## 8. Regulation and ethics checklist

> **[OPEN] Needs legal review before any paid launch.** Rules change; verify each item against current law and platform policy.

- [ ] **Odds disclosure** in-game before every paid pull (required by Apple App Store and Google Play policies for randomised paid items).
- [ ] Regional handling for jurisdictions that treat paid loot boxes as gambling (e.g. Belgium) — disable paid pulls or provide direct-purchase alternatives there.
- [ ] Age rating impact (PEGI/ESRB "in-game purchases (includes random items)" descriptor).
- [ ] Spending limits / parental controls on mobile.
- [ ] Pity and rates enforced **server-side**; client never decides a paid outcome.
- [ ] Refund and gifting policies.
- [ ] No "near-miss" or misleading summon animations.

## 9. Economy simulation

> **[PROPOSAL]** Before Phase G ships, build a headless economy sim (GDScript tool script or spreadsheet) that models: F2P income per day, pulls per month, expected 5★ per month, Church throughput, Echo Dust inflow. Targets: a F2P player gets a featured 5★ roughly once per banner cycle with diligent play.
