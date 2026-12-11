# Casting Spells

Alkatraz has three casting methods: **Code Casting** (default), **Hotbar Mode**, and **Grimoire Casting**.

---

## Code Casting Mode

When holding a wand, you build a **5-click code** using three actions:

| Action | Symbol | Key |
|--------|--------|-----|
| **Right-click** | R | Right mouse button |
| **Left-click** | L | Left mouse button |
| **Swap hand** | S | F key |

### How It Works

1.  Hold your wand in the main hand.
2.  Input a 5-click sequence (e.g., `RRRRR`, `RLSRS`, `SSSRR`).
3.  The action bar shows your current code with symbols.
4.  After the 5th click, the spell matching your code is cast.
5.  The code resets when you switch held items.

The partial code **expires after 1.25 seconds** without a new click, and taking damage clears it. Sneak + right-click aborts a prepared code or cast. If your wand is only in your offhand, pressing swap-hand (S) starts a fresh S instead of adding to a code.

### Example: Casting Magic Missile

1.  Hold your wand.
2.  Right-click **5 times** (`RRRRR`).
3.  A magic circle appears, then Magic Missile fires.

### Before You Cast

-   **Team checks apply per spell.** Spells that target allies (group heals, buffs, teleports) check your scoreboard team and teleport consent (`/alkatraz teleportconsent`). A player with no team is never healed, buffed, pulled, launched, or teleported by another player. Some spells are not team-limited: Light Buff affects every player in its area, and single-target heals and buffs can target any player you look at.
-   **Circle 9 Domains.** Elemental Circle 9 spells (except World Gate) create expanding domains that transform terrain and apply ongoing effects while held. Domains can overlap; tiles claimed by two domains become a contested border, and opposing elements dampen effects near it. When a domain ends, all claimed tiles are restored at once. Transformed domain blocks cannot be broken while owned.

### Cast Time

Each spell has a base cast time (e.g., Magic Missile: 0.25s, Heal: 2.0s). Final cast time is:

```
castTime = wandMult x spellCastTime
```

The value stored in spell YAML as `cast_time` is the input-to-effect delay: the time from completing the click sequence to the spell firing. Wand and mastery modifiers scale that delay; it is not extra channel time after the effect.

At **max mastery**, cast time is reduced by **25%**.

All Circle 6+ casts are **channeled**: moving more than 0.3 blocks from where the channel started, or taking damage, interrupts the cast. Interrupted channels do not refund mana and grant no cooldown or mastery credit.

### Cooldowns

Each spell has its own cooldown. Cooldowns are tracked per-spell and shown in the action bar when attempting to cast too soon.

### Mana Cost

Mana is deducted immediately when casting begins. If you don't have enough mana, the cast is cancelled with a warning. Mana cost can be modified by spell options. Mana is refunded when a cast is cancelled before channeling by an event, the spell cancels itself, or an error occurs — but not when a channel is interrupted.

---

## Hotbar Mode

Hotbar mode lets you assign spells to hotbar slots and cast with a single click.

### Activation

```
/alkatraz castmode hotbar
```

To switch back:

```
/alkatraz castmode code
```

### Configuration

1.  Run `/spells` to open the Spell Menu.
2.  Click **"Configure Spell Hotbar"** (Comparator icon, slot 49).
3.  Click a slot (0-7) to focus it.
4.  Click a spell from the pool to assign it.
5.  Right-click a slot to clear it.

### Casting in Hotbar Mode

1.  Click your wand (just holding it does nothing; you must be in cast-mode hotbar and not already casting). Your inventory is replaced with the hotbar layout.
    -   Slots **0-7**: Your assigned spells
    -   Slot **8**: The wand (any interact with this wand exits hotbar mode)
2.  Use any interact action (click air, a block, or an entity) while holding a spell item to cast it.
3.  All inventory interactions are locked while in hotbar mode.

### Exiting Hotbar Mode

-   Interact (any click) with the wand in slot 8.
-   `/alkatraz castmode code` only changes your saved preference — it does **not** exit an active hotbar. Use the slot 8 wand.
-   Die. Your saved inventory is dropped where you died (it is restored on respawn only if keep-inventory is on).

---

## Grimoire UI

Grimoires are spell-storing books that provide an alternative way to cast spells. Instead of memorizing codes, you assign spells to grimoire pages and cast by navigating to the right page.

### What Are Grimoire Items?

Grimoires are magic items that come in 8 tiers. Each grimoire stores a fixed number of spells on pages:

| Grimoire | Pages | Max Circle |
|----------|-------|------------|
| Leather | 3 | 2 |
| Runic | 5 | 7 |
| Blaze | 5 | 7 |
| Glacier | 5 | 7 |
| Storm | 5 | 7 |
| Mountain | 5 | 7 |
| Luminous | 5 | 7 |
| Void | 5 | 7 |

See [Grimoires](Grimoires) for full stats and details on each tier.

### Opening the Page Menu

**Right-click** while holding a grimoire to open the **Page Menu** (chest-style GUI, 54 slots) for casting and page management. Sneaking is not required.

### Using the Page Menu

The Page Menu is the grimoire's only click GUI — there is no lectern UI. Filled pages show the spell assigned to that slot; empty pages show instructions for assigning one (see below).

### Assigning Spells to Pages

To assign a spell to an empty page:

1. Open the **Page Menu** (right-click the grimoire).
2. Click an **empty page** to open the Spell Select Menu.
3. Browse your discovered spells (sorted by circle level).
4. Click a spell to assign it to that page.

### Managing Pages in the Page Menu

The Page Menu displays two pages side by side (a "spread"):

- **Left-click** a spell page to **cast** that spell.
- **Right-click** a spell page to **clear** it (unassign the spell).
- Use the **arrow buttons** (bottom-left and bottom-right) to navigate between spreads.
- Click an **empty page** to assign a new spell.

### Obtaining Grimoires

Grimoires can be found through [Spellbook & Loot](Spellbooks-and-Loot) sources, including spellbook villager trades.

---

## Spell Discovery

You must **discover** a spell before you can cast it. See [Spellbooks & Loot](Spellbooks-and-Loot) for how to find spellbooks.

- Undiscovered spells show as "???" in the `/spells` menu
- The `alkatraz.allspells` permission bypasses the discovery requirement

---

## Spell Codes

Quick reference of all 68 spell click codes. R = Right-click, L = Left-click, S = Swap hand (F). Codes are 5 clicks; Circle = required Magic Circle level to cast. Full spell stats (mana, cooldown, cast time, etc.) are in [Spells](Spells).

### Circle 0

| Spell | Code |
|-------|------|
| Magic Missile | `RRRRR` |

### Circle 1

| Spell | Code |
|-------|------|
| Air Burst | `RRLLS` |
| Earth Throw | `SSRRR` |
| Fireball | `LLLLL` |
| Light Bolt | `LLLRR` |
| Water Sphere | `RRSLL` |

### Circle 2

| Spell | Code |
|-------|------|
| Air Blades | `RLSRS` |
| Buff | `SRLSS` |
| Debuff | `LSLSS` |
| Detect | `LSLRS` |
| Earth Spike | `RLRSR` |
| Fire Blast | `RRLSR` |
| Lesser Heal | `LRRSS` |
| Stealth | `SSLRS` |
| Swift | `RLLRS` |
| Water Pulse | `RSLLR` |
| Wind Vortex | `SRLRS` |

### Circle 3

| Spell | Code |
|-------|------|
| Barrier | `RRRSL` |
| Dark Tendrils | `RLRLS` |
| Disguise | `RRLRS` |
| Dispel | `SLLLS` |
| Fire Wall | `SSSRR` |
| Geyser | `LSRLS` |
| Heal | `RSRRS` |
| Tremor | `SLLRS` |
| Updraft | `LLSSL` |

### Circle 4

| Spell | Code |
|-------|------|
| Blink | `SSRRS` |
| Earthen Wall | `LLRSR` |
| Flaming Volley | `RLRRR` |
| Light Buff | `RRRLS` |
| Summon Zombies | `SRSRS` |
| Whirlpool | `RLLSR` |
| Wind Barrier | `RRSSR` |

### Circle 5

| Spell | Code |
|-------|------|
| Runic Survey | `LLRRL` |
| Stonebridge | `SRRLL` |
| Emberforge | `RLSLR` |
| Sanctuary Bloom | `LRLRS` |
| Soul Lantern | `SLLSR` |
| Skyglass Glide | `RRSRR` |
| Undertow Veil | `LLRSS` |

### Circle 6

| Spell | Code |
|-------|------|
| Foldstep | `SRSSR` |
| Quarryheart | `LRRLR` |
| Phoenix Reprieve | `SSRLL` |
| Beacon of Accord | `SRLLR` |
| Wraithbound Retinue | `SRRLS` |
| Skyhook | `LRSLS` |
| Riptide Convoy | `LSSLL` |

### Circle 7

| Spell | Code |
|-------|------|
| Wayfarers Call | `SSSLS` |
| Stone Bastion | `LLSLR` |
| Dragons Wake | `SLRLR` |
| Dawn Chorus | `RSSRL` |
| Veil of the Unseen Court | `LRSLR` |
| Tempest Road | `LRSRL` |
| Leviathans Passage | `LSRSL` |

### Circle 8

| Spell | Code |
|-------|------|
| Chronicle Anchor | `LLSLS` |
| Tectonic Verdict | `SSLSL` |
| Starfall Crucible | `RSLSL` |
| Worldtree Beacon | `RSSSS` |
| Eventide Collapse | `SLSSS` |
| Eye of the Firmament | `RSSLS` |
| Leviathans Wake | `LRLSL` |

### Circle 9

| Spell | Code |
|-------|------|
| World Gate | `SLSLL` |
| Primordial Bastion | `LRLLR` |
| Infernal Sovereignty | `SLSRL` |
| Empyrean Ascendance | `SSSSL` |
| Umbral Oblivion | `RSLRL` |
| Celestial Expanse | `SLRSL` |
| Abyssal Dominion | `LSSSR` |
