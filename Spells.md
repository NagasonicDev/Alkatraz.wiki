# Spells

Alkatraz features **68 spells** across **7 elements**. Most spells have configurable options that can be adjusted from the Spell Menu (`/spells`). Light Bolt and Updraft ship without options files, so they cannot be customised.

Cast Time is the input-to-effect delay from the final click to the spell firing, stored in spell YAML as `cast_time`; wand and mastery modifiers scale this delay. The per-spell numbers below are the base values; options selected in the spell menu can change mana cost and other stats.

---

## Spell Discovery

You must discover a spell before you can cast it. New players start with **Magic Missile** only. All other spells are unlocked by finding and using **spellbooks**.

- Undiscovered spells show as "???" in the `/spells` menu
- See [Spellbooks & Loot](Spellbooks-and-Loot) for how to find spellbooks
- The `alkatraz.allspells` permission bypasses the discovery requirement

---

## Element Reference

| Element | Color | Focus |
|---------|-------|-------|
| Fire | Orange | Damage over time, explosions |
| Water | Blue | Knockback, area control |
| Earth | Brown | High damage, terrain manipulation |
| Air | White | Mobility, crowd control |
| Light | Yellow | Healing, buffs, support |
| Dark | Dark gray | Debuffs, stealth, summons |
| None | Gray | Utility, raw magic |

---

## Circle 0 (Starting)

| Spell | Code |
|-------|------|
| Magic Missile | `RRRRR` |

### Magic Missile

- **Internal ID:** `magic_missile`
- **Element:** None
- **Circle:** 0
- **Code:** `RRRRR`
- **Mana Cost:** 5
- **Cooldown:** 2s
- **Cast Time:** 0.25s
- **Required Focus:** 0
- **Max Mastery:** 250
- **Role:** BURST

A short burst of mana that deals small damage to enemies.

---

## Circle 1

| Spell | Code |
|-------|------|
| Air Burst | `RRLLS` |
| Earth Throw | `SSRRR` |
| Fireball | `LLLLL` |
| Light Bolt | `LLLRR` |
| Water Sphere | `RRSLL` |

### Air Burst

- **Internal ID:** `air_burst`
- **Element:** Air
- **Circle:** 1
- **Code:** `RRLLS`
- **Mana Cost:** 15
- **Cooldown:** 4s
- **Cast Time:** 0.5s
- **Required Focus:** 20
- **Max Mastery:** 100
- **Role:** BURST

A burst of air that damages and launches enemies backward.

### Earth Throw

- **Internal ID:** `earth_throw`
- **Element:** Earth
- **Circle:** 1
- **Code:** `SSRRR`
- **Mana Cost:** 15
- **Cooldown:** 4s
- **Cast Time:** 0.5s
- **Required Focus:** 20
- **Max Mastery:** 100
- **Role:** BURST

Throws a chunk of earth forward. Launches enemies upwards when landing.

### Fireball

- **Internal ID:** `fireball`
- **Element:** Fire
- **Circle:** 1
- **Code:** `LLLLL`
- **Mana Cost:** 15
- **Cooldown:** 4s
- **Cast Time:** 0.5s
- **Required Focus:** 20
- **Max Mastery:** 100
- **Role:** BURST

A small ball of fire that can be shot at an enemy.

### Light Bolt

- **Internal ID:** `light_bolt`
- **Element:** Light
- **Circle:** 1
- **Code:** `LLLRR`
- **Mana Cost:** 15
- **Cooldown:** 4s
- **Cast Time:** 0.5s
- **Required Focus:** 20
- **Max Mastery:** 100
- **Role:** BURST

A pale bolt of gathered light, hurled straight down your aim. It bites the risen dead twice as hard.

### Water Sphere

- **Internal ID:** `water_sphere`
- **Element:** Water
- **Circle:** 1
- **Code:** `RRSLL`
- **Mana Cost:** 15
- **Cooldown:** 4s
- **Cast Time:** 0.5s
- **Required Focus:** 20
- **Max Mastery:** 100
- **Role:** BURST

A small ball of water that can be propelled in a direction.

---

## Circle 2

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

### Air Blades

- **Internal ID:** `air_blades`
- **Element:** Air
- **Circle:** 2
- **Code:** `RLSRS`
- **Mana Cost:** 24
- **Cooldown:** 5s
- **Cast Time:** 0.8s
- **Required Focus:** 40
- **Max Mastery:** 100
- **Role:** BURST

Arm yourself with blades of wind, releasing a fan of cutting air towards your foes.

### Buff

- **Internal ID:** `buff`
- **Element:** Light
- **Circle:** 2
- **Code:** `SRLSS`
- **Mana Cost:** 24
- **Cooldown:** 5s
- **Cast Time:** 1.5s
- **Required Focus:** 40
- **Max Mastery:** 100
- **Role:** UTILITY

Applies your configured buffs for a set duration. Sneak to buff another player.

### Debuff

- **Internal ID:** `debuff`
- **Element:** Dark
- **Circle:** 2
- **Code:** `LSLSS`
- **Mana Cost:** 24
- **Cooldown:** 5s
- **Cast Time:** 1.5s
- **Required Focus:** 40
- **Max Mastery:** 100
- **Role:** UTILITY

Applies your configured debuffs to a target you are looking at.

### Detect

- **Internal ID:** `detect`
- **Element:** None
- **Circle:** 2
- **Code:** `LSLRS`
- **Mana Cost:** 24
- **Cooldown:** 5s
- **Cast Time:** 1.5s
- **Required Focus:** 40
- **Max Mastery:** 200
- **Role:** UTILITY

Uses magic power to search the surroundings. Detection range varies with circle level.

### Earth Spike

- **Internal ID:** `earth_spike`
- **Element:** Earth
- **Circle:** 2
- **Code:** `RLRSR`
- **Mana Cost:** 24
- **Cooldown:** 5s
- **Cast Time:** 0.75s
- **Required Focus:** 40
- **Max Mastery:** 200
- **Role:** BURST

Creates a spike of condensed rock, launching enemies up and dealing damage.

### Fire Blast

- **Internal ID:** `fire_blast`
- **Element:** Fire
- **Circle:** 2
- **Code:** `RRLSR`
- **Mana Cost:** 24
- **Cooldown:** 5s
- **Cast Time:** 1.5s
- **Required Focus:** 40
- **Max Mastery:** 150
- **Role:** BURST

A large ball of fire that can be shot at an enemy and ignites their surroundings.

### Lesser Heal

- **Internal ID:** `lesser_heal`
- **Element:** Light
- **Circle:** 2
- **Code:** `LRRSS`
- **Mana Cost:** 24
- **Cooldown:** 5s
- **Cast Time:** 1.5s
- **Required Focus:** 40
- **Max Mastery:** 150
- **Role:** UTILITY

Restore up to 5 HP to yourself while sneaking or to the player you target.

### Stealth

- **Internal ID:** `stealth`
- **Element:** None
- **Circle:** 2
- **Code:** `SSLRS`
- **Mana Cost:** 24
- **Cooldown:** 0s
- **Cast Time:** 1.5s
- **Required Focus:** 40
- **Max Mastery:** 200
- **Role:** UTILITY

Uses magic power to hide the player, costing mana every second. Mana cost varies with circle level.

### Swift

- **Internal ID:** `swift`
- **Element:** Air
- **Circle:** 2
- **Code:** `RLLRS`
- **Mana Cost:** 24
- **Cooldown:** 5s
- **Cast Time:** 0.25s
- **Required Focus:** 40
- **Max Mastery:** 500
- **Role:** UTILITY

Generates a gust of air behind the caster, propelling them forward.

### Water Pulse

- **Internal ID:** `water_pulse`
- **Element:** Water
- **Circle:** 2
- **Code:** `RSLLR`
- **Mana Cost:** 24
- **Cooldown:** 5s
- **Cast Time:** 1s
- **Required Focus:** 40
- **Max Mastery:** 125
- **Role:** BURST

A wave of water that knocks back enemies and extinquishes fire and lava

### Wind Vortex

- **Internal ID:** `wind_vortex`
- **Element:** Air
- **Circle:** 2
- **Code:** `SRLRS`
- **Mana Cost:** 24
- **Cooldown:** 5s
- **Cast Time:** 1s
- **Required Focus:** 40
- **Max Mastery:** 100
- **Role:** SUSTAIN

Create a powerful vortex of wind that pulls enemies toward you. Enemies caught in the vortex take damage and are left vulnerable.

---

## Circle 3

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

### Barrier

- **Internal ID:** `barrier`
- **Element:** None
- **Circle:** 3
- **Code:** `RRRSL`
- **Mana Cost:** 48
- **Cooldown:** 6s
- **Cast Time:** 1.75s
- **Required Focus:** 65
- **Max Mastery:** 150
- **Role:** DENIAL

Creates a shield of mana to block incoming attacks

### Dark Tendrils

- **Internal ID:** `dark_tendrils`
- **Element:** Dark
- **Circle:** 3
- **Code:** `RLRLS`
- **Mana Cost:** 48
- **Cooldown:** 6s
- **Cast Time:** 1.5s
- **Required Focus:** 65
- **Max Mastery:** 200
- **Role:** BURST

Summon tendrils of dark mana that hunt nearby targets and inflict debilitating effects.

### Disguise

- **Internal ID:** `disguise`
- **Element:** None
- **Circle:** 3
- **Code:** `RRLRS`
- **Mana Cost:** 48
- **Cooldown:** 6s
- **Cast Time:** 2.5s
- **Required Focus:** 65
- **Max Mastery:** 100
- **Role:** UTILITY

Uses mana to change the appearance of the player to another player.

### Dispel

- **Internal ID:** `dispel`
- **Element:** Light
- **Circle:** 3
- **Code:** `SLLLS`
- **Mana Cost:** 48
- **Cooldown:** 6s
- **Cast Time:** 1s
- **Required Focus:** 65
- **Max Mastery:** 100
- **Role:** UTILITY

Strips the buffs, debuffs and illusions carrying a single target. Out-ranks each one by circle.

### Fire Wall

- **Internal ID:** `fire_wall`
- **Element:** Fire
- **Circle:** 3
- **Code:** `SSSRR`
- **Mana Cost:** 48
- **Cooldown:** 6s
- **Cast Time:** 1.5s
- **Required Focus:** 65
- **Max Mastery:** 100
- **Role:** DENIAL

Creates a wall of fire to block enemies and deal heavy damage.

### Geyser

- **Internal ID:** `geyser`
- **Element:** Water
- **Circle:** 3
- **Code:** `LSRLS`
- **Mana Cost:** 48
- **Cooldown:** 6s
- **Cast Time:** 0.8s
- **Required Focus:** 65
- **Max Mastery:** 250
- **Role:** BURST

Summons a column of water that erupts in front of the player, launching enemies and dealing damage.

### Heal

- **Internal ID:** `heal`
- **Element:** Light
- **Circle:** 3
- **Code:** `RSRRS`
- **Mana Cost:** 48
- **Cooldown:** 6s
- **Cast Time:** 2s
- **Required Focus:** 65
- **Max Mastery:** 200
- **Role:** UTILITY

Restore up to 9 HP to yourself while sneaking or to the player you target.

### Tremor

- **Internal ID:** `tremor`
- **Element:** Earth
- **Circle:** 3
- **Code:** `SLLRS`
- **Mana Cost:** 48
- **Cooldown:** 6s
- **Cast Time:** 1s
- **Required Focus:** 65
- **Max Mastery:** 250
- **Role:** BURST

Sends out a shockwave through the ground launching enemies up and dealing damage.

### Updraft

- **Internal ID:** `updraft`
- **Element:** Air
- **Circle:** 3
- **Code:** `LLSSL`
- **Mana Cost:** 48
- **Cooldown:** 6s
- **Cast Time:** 1s
- **Required Focus:** 65
- **Max Mastery:** 100
- **Role:** BURST

A column of rising air that tears enemies off their feet.

---

## Circle 4

| Spell | Code |
|-------|------|
| Blink | `SSRRS` |
| Earthen Wall | `LLRSR` |
| Flaming Volley | `RLRRR` |
| Light Buff | `RRRLS` |
| Summon Zombies | `SRSRS` |
| Whirlpool | `RLLSR` |
| Wind Barrier | `RRSSR` |

### Blink

- **Internal ID:** `blink`
- **Element:** None
- **Circle:** 4
- **Code:** `SSRRS`
- **Mana Cost:** 75
- **Cooldown:** 7s
- **Cast Time:** 0.5s
- **Required Focus:** 90
- **Max Mastery:** 100
- **Role:** UTILITY

Teleports you a short distance in the direction you are facing. Players default to the Short option (8 blocks); Medium (12 blocks) and Long (16 blocks; requires Circle 3+ and 50 Blink mastery) can be selected in the spell menu. Mob casts use the configured 12-block distance.

### Earthen Wall

- **Internal ID:** `earthen_wall`
- **Element:** Earth
- **Circle:** 4
- **Code:** `LLRSR`
- **Mana Cost:** 75
- **Cooldown:** 7s
- **Cast Time:** 1.25s
- **Required Focus:** 90
- **Max Mastery:** 200
- **Role:** DENIAL

Raises a wall of earth to block and damage enemies.

### Flaming Volley

- **Internal ID:** `flaming_volley`
- **Element:** Fire
- **Circle:** 4
- **Code:** `RLRRR`
- **Mana Cost:** 75
- **Cooldown:** 7s
- **Cast Time:** 1.5s
- **Required Focus:** 90
- **Max Mastery:** 200
- **Role:** BURST

Fires a volley of flaming arrows that ignite enemies on impact.

### Light Buff

- **Internal ID:** `light_buff`
- **Element:** Light
- **Circle:** 4
- **Code:** `RRRLS`
- **Mana Cost:** 75
- **Cooldown:** 7s
- **Cast Time:** 1.5s
- **Required Focus:** 90
- **Max Mastery:** 200
- **Role:** UTILITY

Blesses nearby allies with a short burst of power.

### Summon Zombies

- **Internal ID:** `summon_zombies`
- **Element:** Dark
- **Circle:** 4
- **Code:** `SRSRS`
- **Mana Cost:** 75
- **Cooldown:** 7s
- **Cast Time:** 2.5s
- **Required Focus:** 90
- **Max Mastery:** 150
- **Role:** UTILITY

Summons zombies from the ground to attack your enemies.

### Whirlpool

- **Internal ID:** `whirlpool`
- **Element:** Water
- **Circle:** 4
- **Code:** `RLLSR`
- **Mana Cost:** 75
- **Cooldown:** 7s
- **Cast Time:** 1.5s
- **Required Focus:** 90
- **Max Mastery:** 200
- **Role:** SUSTAIN

Summons a whirlpool at the target location that pulls enemies in and damages them.

### Wind Barrier

- **Internal ID:** `wind_barrier`
- **Element:** Air
- **Circle:** 4
- **Code:** `RRSSR`
- **Mana Cost:** 75
- **Cooldown:** 7s
- **Cast Time:** 2s
- **Required Focus:** 90
- **Max Mastery:** 150
- **Role:** DENIAL

Creates a barrier of wind that deflects incoming projectiles.

---

## High-Circle Spell Design

Circles 5–9 are intended to feel like a genuine progression from advanced magic to world-shaping magic. Higher circles should unlock new capabilities and larger-scale effects, not simply repeat lower-circle damage spells with bigger numbers. The spell list deliberately includes exploration, crafting, traversal, recovery, group support, construction, and PvE specialisation alongside combat options.

### Power and balance conventions

- **Power values are base values.** Mastery does not increase damage or healing; it only reduces cast time at max mastery and gates some options. They can be adjusted through the spell's configurable options. Damage and healing are measured in Minecraft health points (HP), where 2 HP equals one heart.
- **PvE and PvP are tuned separately.** Where a spell can damage players, its PvP limit is stated. Spells without a stated PvP limit use a default cap of 2 HP per hit against players. The `pvp_damage_cap` option key in a spell's options file is that spell's PvP damage ceiling. Unless stated otherwise, normal armour, resistance, region protection, and server damage rules still apply.
- **Cooldowns are real cooldowns, not effect durations.** A persistent effect does not become reusable when its duration ends early. Every spell has a finite cooldown except Stealth, which is a toggle with a mana-drain upkeep and no cooldown; none of the highest-circle spells should be permanently maintained for free.
- **Constructed terrain is reversible.** Constructed blocks must not replace containers, ores, player builds, or protected blocks. Save the original block states and restore only blocks that have not been changed by a player since the spell placed them. Domain spells claim terrain and hold it while their upkeep is paid; when a domain ends, all claimed tiles are restored at once. Transformed domain blocks cannot be broken while owned by an active domain. No spell below should cause uncontrolled fire spread; Fire domain fire is tracked/clamped to fire-owned domain space and cleaned up when the domain ends.
- Summons should respect per-caster entity limits, despawn cleanly, and avoid targeting players unless a spell explicitly says otherwise.

---

## Circle 5

Circle 5 introduces advanced magic with a clear specialist identity: useful tools, stronger support, and reliable battlefield options. These spells should feel like a substantial upgrade without being equivalent to the world-scale effects of the final circles.

| Spell | Code |
|-------|------|
| Runic Survey | `LLRRL` |
| Stonebridge | `SRRLL` |
| Emberforge | `RLSLR` |
| Sanctuary Bloom | `LRLRS` |
| Soul Lantern | `SLLSR` |
| Skyglass Glide | `RRSRR` |
| Undertow Veil | `LLRSS` |

### Runic Survey

- **Internal ID:** `runic_survey`
- **Element:** None
- **Circle:** 5
- **Code:** `LLRRL`
- **Mana Cost:** 120
- **Cooldown:** 28s
- **Cast Time:** 1.5s
- **Required Focus:** 115
- **Max Mastery:** 100
- **Role:** UTILITY
- **Power:** Scans a 24-block radius and marks up to 12 nearby points of interest for 10 seconds. Marked targets can include containers, spawners, portals, and ore blocks. Markers are visible only to the caster; players and dropped items are not revealed.

A precise pulse of arcane energy maps the useful things hidden around you. This is an exploration and dungeon-delving spell, not a wallhack for locating players.

### Stonebridge

- **Internal ID:** `stonebridge`
- **Element:** Earth
- **Circle:** 5
- **Code:** `SRRLL`
- **Mana Cost:** 120
- **Cooldown:** 24s
- **Cast Time:** 2s
- **Required Focus:** 115
- **Max Mastery:** 100
- **Role:** TERRAIN
- **Power:** Lays a 3-block-wide stone bridge up to 18 blocks long along the caster's facing direction, starting at their feet and stepping forward. There is no target point. The bridge lasts 45 seconds and can span gaps and liquid surfaces. It cannot replace protected or non-replaceable blocks.

Call a bridge out of the earth itself, making dangerous crossings straightforward for you and your group. Unlike a combat wall, its main purpose is getting somewhere that would otherwise be difficult to reach.

### Emberforge

- **Internal ID:** `emberforge`
- **Element:** Fire
- **Circle:** 5
- **Code:** `RLSLR`
- **Mana Cost:** 120
- **Cooldown:** 30s
- **Cast Time:** 1.25s
- **Required Focus:** 115
- **Max Mastery:** 100
- **Role:** UTILITY
- **Power:** Instantly smelts up to 16 eligible raw ores or food items in the caster's inventory. It produces the normal furnace output, consumes no fuel, and grants no furnace experience.

A miniature forge burns in the caster's hands, transforming raw materials without the need to return to a base. A practical spell for miners, explorers, and anyone operating far from home.

### Sanctuary Bloom

- **Internal ID:** `sanctuary_bloom`
- **Element:** Light
- **Circle:** 5
- **Code:** `LRLRS`
- **Mana Cost:** 120
- **Cooldown:** 32s
- **Cast Time:** 1.5s
- **Required Focus:** 115
- **Max Mastery:** 100
- **Role:** SUSTAIN
- **Power:** Restores 6 HP to up to 6 players total (the caster plus 5 allies) within an 8-block radius and removes one negative potion effect from each. It does not damage enemies.

A flower of light opens at the caster's feet and sends restorative energy through nearby allies. It is a dependable group recovery tool rather than a high-damage burst.

### Soul Lantern

- **Internal ID:** `soul_lantern`
- **Element:** Dark
- **Circle:** 5
- **Code:** `SLLSR`
- **Mana Cost:** 120
- **Cooldown:** 35s
- **Cast Time:** 1.5s
- **Required Focus:** 115
- **Max Mastery:** 100
- **Role:** UTILITY
- **Power:** Summons a wisp for 35 seconds. It is anchored to a point up to 10 blocks above the caster and illuminates the area there, highlights the caster's own dropped items within 16 blocks, and draws those items toward the caster from up to 8 blocks away. It ignores items dropped by other players.

A small spirit follows the caster, making dark caves easier to navigate and helping recover scattered belongings. It is a companion and retrieval tool, not another damage summon.

### Skyglass Glide

- **Internal ID:** `skyglass_glide`
- **Element:** Air
- **Circle:** 5
- **Code:** `RRSRR`
- **Mana Cost:** 120
- **Cooldown:** 30s
- **Cast Time:** 1.25s
- **Required Focus:** 115
- **Max Mastery:** 100
- **Role:** UTILITY
- **Power:** Grants Slow Falling for 18 seconds, with a velocity top-up that sustains horizontal movement. The caster takes no fall damage while the effect is active.

A layer of nearly invisible airglass forms beneath the caster, allowing them to drift across ravines, descend safely from cliffs, and cover ground from elevated positions.

### Undertow Veil

- **Internal ID:** `undertow_veil`
- **Element:** Water
- **Circle:** 5
- **Code:** `LLRSS`
- **Mana Cost:** 120
- **Cooldown:** 40s
- **Cast Time:** 1.5s
- **Required Focus:** 115
- **Max Mastery:** 100
- **Role:** UTILITY
- **Power:** Grants Water Breathing and Dolphin's Grace for 45 seconds (options: 30/45/60 seconds). It immediately extinguishes the caster and up to 3 nearby allies.

A moving veil of water protects a small expedition beneath the surface. This is a dedicated underwater exploration spell, with enough duration to make deep dives practical.

---

## Circle 6

Circle 6 magic starts to affect entire encounters and expeditions. These spells introduce group movement, advanced resource gathering, emergency protection, and specialised summons.

| Spell | Code |
|-------|------|
| Foldstep | `SRSSR` |
| Quarryheart | `LRRLR` |
| Phoenix Reprieve | `SSRLL` |
| Beacon of Accord | `SRLLR` |
| Wraithbound Retinue | `SRRLS` |
| Skyhook | `LRSLS` |
| Riptide Convoy | `LSSLL` |

### Foldstep

- **Internal ID:** `foldstep`
- **Element:** None
- **Circle:** 6
- **Code:** `SRSSR`
- **Mana Cost:** 165
- **Cooldown:** 36s
- **Cast Time:** 1.5s
- **Required Focus:** 135
- **Max Mastery:** 100
- **Role:** UTILITY
- **Power:** Teleports the caster to the furthest safe point along their aim, up to 30 blocks away, stopping at the first solid block it cannot step past. Up to 2 nearby consenting allies are brought along to safe destinations. It cannot cross worlds.

The caster folds a short stretch of space into itself, moving a small group past a wall, ravine, or dangerous approach. It is a tactical repositioning spell, not a long-distance replacement for travel magic.

### Quarryheart

- **Internal ID:** `quarryheart`
- **Element:** Earth
- **Circle:** 6
- **Code:** `LRRLR`
- **Mana Cost:** 165
- **Cooldown:** 45s
- **Cast Time:** 2.25s
- **Required Focus:** 135
- **Max Mastery:** 100
- **Role:** TERRAIN
- **Power:** Extracts up to 24 natural stone-family blocks from a targeted 5×5×5 area within 24 blocks. Eligible blocks become their normal drops; ores, containers, and protected blocks are excluded. Player-placed stone-family blocks are harvested too.

A stone heart turns beneath the ground and draws a measured quantity of rock to the surface. It speeds up quarrying without becoming an unrestricted vein-mining or base-destruction tool.

### Phoenix Reprieve

- **Internal ID:** `phoenix_reprieve`
- **Element:** Fire
- **Circle:** 6
- **Code:** `SSRLL`
- **Mana Cost:** 165
- **Cooldown:** 60s
- **Cast Time:** 1.5s
- **Required Focus:** 135
- **Max Mastery:** 100
- **Role:** UTILITY
- **Power:** Places a 45-second phoenix seal on the nearest ally within 20 blocks, or on the caster if no ally is in range. The next otherwise-lethal hit instead leaves them at 4 HP and grants 3 seconds of fire resistance. In PvP, the seal uses the configured health floor (4 HP by default) and grants no invulnerability window.

A phoenix mark burns above the recipient's heart. It does not make them invincible, but gives one ally a chance to survive a mistake or a dangerous boss attack.

### Beacon of Accord

- **Internal ID:** `beacon_of_accord`
- **Element:** Light
- **Circle:** 6
- **Code:** `SRLLR`
- **Mana Cost:** 165
- **Cooldown:** 45s
- **Cast Time:** 2s
- **Required Focus:** 135
- **Max Mastery:** 100
- **Role:** SUSTAIN
- **Power:** Heals up to 8 players total (the caster plus 7 allies) within 12 blocks for 8 HP and removes up to 2 negative potion effects from each. It has no offensive effect.

A radiant beacon forms overhead and sends a coordinated wave of recovery through the party. Its strength is reliable group stabilisation after a difficult encounter.

### Wraithbound Retinue

- **Internal ID:** `wraithbound_retinue`
- **Element:** Dark
- **Circle:** 6
- **Code:** `SRRLS`
- **Mana Cost:** 165
- **Cooldown:** 50s
- **Cast Time:** 2.25s
- **Required Focus:** 135
- **Max Mastery:** 100
- **Role:** UTILITY
- **Power:** Summons 2 wraith sentinels for 45 seconds. Each deals 4 HP to the nearest hostile mob within 8 blocks every 3 seconds (up to 8 strikes per wraith), and briefly marks targets for the party. They do not attack players.

Two bound spirits take formation around the caster, guarding an expedition and drawing hostile creatures away from more vulnerable allies.

### Skyhook

- **Internal ID:** `skyhook`
- **Element:** Air
- **Circle:** 6
- **Code:** `LRSLS`
- **Mana Cost:** 165
- **Cooldown:** 36s
- **Cast Time:** 1.5s
- **Required Focus:** 135
- **Max Mastery:** 100
- **Role:** UTILITY
- **Power:** Launches the caster and up to 3 allies within 12 blocks approximately 12 blocks upward, then grants 12 seconds of Slow Falling. The launch cannot cause fall damage.

A hooked current of wind lifts an entire group onto rooftops, cliffs, or high ledges. The spell is about vertical access and traversal, not knocking enemies into the air.

### Riptide Convoy

- **Internal ID:** `riptide_convoy`
- **Element:** Water
- **Circle:** 6
- **Code:** `LSSLL`
- **Mana Cost:** 165
- **Cooldown:** 42s
- **Cast Time:** 1.75s
- **Required Focus:** 135
- **Max Mastery:** 100
- **Role:** BURST
- **Power:** Sends a 5-block-wide surge up to 28 blocks forward. The current carries the caster and up to 4 allies along its path; hostile mobs struck take 6 HP and are pushed aside. PvP damage is capped at 2 HP.

A fast-moving current sweeps a group through a flooded passage or across open ground. It can be used to escape, cross terrain, or disrupt a cluster of mobs without relying on raw damage.

---

## Circle 7

Circle 7 spells are major expedition and encounter tools. They can reshape a local battlefield, move a whole party, or sustain allies through a prolonged fight.

| Spell | Code |
|-------|------|
| Wayfarers Call | `SSSLS` |
| Stone Bastion | `LLSLR` |
| Dragons Wake | `SLRLR` |
| Dawn Chorus | `RSSRL` |
| Veil of the Unseen Court | `LRSLR` |
| Tempest Road | `LRSRL` |
| Leviathans Passage | `LSRSL` |

### Wayfarers Call

- **Internal ID:** `wayfarers_call`
- **Element:** None
- **Circle:** 7
- **Code:** `SSSLS`
- **Mana Cost:** 240
- **Cooldown:** 60s
- **Cast Time:** 2.5s
- **Required Focus:** 144
- **Max Mastery:** 100
- **Role:** UTILITY
- **Power:** Calls up to 5 consenting party members from within 64 blocks to the caster's location after the 2.5-second cast and a further 5-second gather delay. The spell fails safely if the destination is obstructed or the teleport would cross a world or protected-region boundary.

A great rune appears above the caster and answers the call of nearby allies. It is designed to regroup an expedition after the party gets separated, rather than to pull unwilling players into combat.

### Stone Bastion

- **Internal ID:** `stone_bastion`
- **Element:** Earth
- **Circle:** 7
- **Code:** `LLSLR`
- **Mana Cost:** 240
- **Cooldown:** 60s
- **Cast Time:** 2.25s
- **Required Focus:** 144
- **Max Mastery:** 100
- **Role:** DENIAL
- **Power:** Raises a living stone guardian with 48 health that lasts up to 45 seconds. It protects the caster and up to 4 nearby allies within 8 blocks, periodically drawing up to 6 hostile mobs within 10 blocks onto itself and intercepting their projectiles before they reach a protected player — the guardian takes that damage instead. It is destroyed when its health runs out or its time ends. Choose Escort to have it follow you, or Anchor to have it hold ground you aim at. It never attacks, cannot taunt bosses, and does not intercept player-fired projectiles.

A guardian of living stone rises to defend the expedition, walking beside its master or standing watch over a chosen position.

### Dragons Wake

- **Internal ID:** `dragons_wake`
- **Element:** Fire
- **Circle:** 7
- **Code:** `SLRLR`
- **Mana Cost:** 240
- **Cooldown:** 48s
- **Cast Time:** 2.25s
- **Required Focus:** 144
- **Max Mastery:** 100
- **Role:** BURST
- **Power:** Launches two dragons of fire along your aim — pitch included. Each dragon flies at constant speed, curves toward the nearest enemy near it, and pierces through everything it passes until its flight time (about 30 blocks of travel) runs out. Each dragon deals 12 HP in base damage to an enemy it passes through, before elemental scaling, so one enemy can be struck by both dragons for 24 HP total; players take up to 4 HP total. The flame does not spread or permanently ignite blocks.

Two spectral dragons launch either side of your aim and hunt nearby enemies, breathing ahead of their snouts as they curve through a mob formation. Aim up or down to catch flyers or targets below you. It is a strong attack, but enemies that stay out of the dragons' senses, or keep moving, can avoid them.

### Dawn Chorus

- **Internal ID:** `dawn_chorus`
- **Element:** Light
- **Circle:** 7
- **Code:** `RSSRL`
- **Mana Cost:** 240
- **Cooldown:** 55s
- **Cast Time:** 2.5s
- **Required Focus:** 144
- **Max Mastery:** 100
- **Role:** SUSTAIN
- **Power:** Affects up to 8 players total (the caster plus 7 allies) within an 18-block radius. It restores 8 HP immediately, removes up to 2 negative effects, and grants Regeneration equivalent to 1 HP per second for 6 seconds.

A chorus of light gathers around the party, steadily restoring a group rather than focusing all its power into one target. Particularly effective during boss encounters and long dungeon runs.

### Veil of the Unseen Court

- **Internal ID:** `veil_of_the_unseen_court`
- **Element:** Dark
- **Circle:** 7
- **Code:** `LRSLR`
- **Mana Cost:** 240
- **Cooldown:** 60s
- **Cast Time:** 2.25s
- **Required Focus:** 144
- **Max Mastery:** 100
- **Role:** UTILITY
- **Power:** Conceals the caster and up to 4 nearby allies from hostile mobs for 25 seconds. Hostile mobs will not acquire concealed players unless attacked. Dealing melee or projectile damage, or casting a BURST, SUSTAIN, DENIAL, or TERRAIN spell, breaks concealment for that player. Other players can still see them.

A court of shadows folds around the group, allowing them to pass through dangerous areas without fighting every creature in the way. This is a PvE infiltration and escape tool, not player invisibility.

### Tempest Road

- **Internal ID:** `tempest_road`
- **Element:** Air
- **Circle:** 7
- **Code:** `LRSRL`
- **Mana Cost:** 240
- **Cooldown:** 55s
- **Cast Time:** 2.5s
- **Required Focus:** 144
- **Max Mastery:** 100
- **Role:** UTILITY
- **Power:** Creates a 36-block-long, 6-block-wide wind lane for 30 seconds. Players who enter are carried along it at high speed and receive Slow Falling on exit. The lane can cross gaps but cannot carry players through solid terrain.

A visible road of spiralling air links two points across the landscape. Allies can use it repeatedly while it remains active, making it useful for moving a group through difficult terrain.

### Leviathans Passage

- **Internal ID:** `leviathans_passage`
- **Element:** Water
- **Circle:** 7
- **Code:** `LSRSL`
- **Mana Cost:** 240
- **Cooldown:** 60s
- **Cast Time:** 2.25s
- **Required Focus:** 144
- **Max Mastery:** 100
- **Role:** UTILITY
- **Power:** Summons a spectral leviathan mount for 45 seconds. It carries the caster and up to 2 passengers across water and ordinary terrain at approximately 1.5 times normal sprint speed. Passengers receive Water Breathing while mounted.

A great water spirit rises beneath the party and carries them like a living vessel. It is a distinctive travel summon, not simply another wave that damages everything in front of it.

---

## Circle 8

Circle 8 is near-legendary magic. These spells should change how players approach an expedition or major encounter: reliable return routes, prolonged group support, and devastating elemental bursts that are difficult to replicate with ordinary spells.

| Spell | Code |
|-------|------|
| Chronicle Anchor | `LLSLS` |
| Tectonic Verdict | `SSLSL` |
| Starfall Crucible | `RSLSL` |
| Worldtree Beacon | `RSSSS` |
| Eventide Collapse | `SLSSS` |
| Eye of the Firmament | `RSSLS` |
| Leviathans Wake | `LRLSL` |

### Chronicle Anchor

- **Internal ID:** `chronicle_anchor`
- **Element:** None
- **Circle:** 8
- **Code:** `LLSLS`
- **Mana Cost:** 450
- **Cooldown:** 90s
- **Cast Time:** 2.5s
- **Required Focus:** 153
- **Max Mastery:** 100
- **Role:** UTILITY
- **Power:** Records the caster's current safe location for a chosen duration (50, 70, or 90 seconds, default 70). Recasting would return the caster and up to 2, 3, or 4 nearby consenting allies (default 3) to that point — but by default the 90-second cooldown is longer than every anchor duration, so the recast cannot be made before the anchor expires without cooldown modifiers. It does not rewind health, inventory, cooldowns, or other world state.

The caster writes a moment into an arcane chronicle and can later return to the recorded place. An upright portal opens in front of the caster while a chain and anchor fly toward the destination. It is a powerful expedition safety tool, but not a way to undo deaths or duplicate resources.

### Tectonic Verdict

- **Internal ID:** `titans_causeway`
- **Element:** Earth
- **Circle:** 8
- **Code:** `SSLSL`
- **Mana Cost:** 450
- **Cooldown:** 90s
- **Cast Time:** 3s
- **Required Focus:** 153
- **Max Mastery:** 100
- **Role:** BURST
- **Power:** Draws a faultline for 1.5 seconds, erupts jagged stone pillars in rapid succession (9.5 power damage, launching enemies), then collapses them into a seismic shockwave (12.5 collapse power with knockback). Range 28 blocks. Radius options are 5, 6.5, or 8 blocks; pillar options are 8, 12, or 16. PvP damage is capped at 9 HP per hit. The temporary terrain is fully restored on collapse, cancel, reload, quit, death, world change, and plugin disable.

The ground splits along an amber crack network before the verdict lands. Stone rises, converges, and delivers, then fades into dust. It is one devastating geological event, not a persistent domain or area effect.

### Starfall Crucible

- **Internal ID:** `starfall_crucible`
- **Element:** Fire
- **Circle:** 8
- **Code:** `RSLSL`
- **Mana Cost:** 450
- **Cooldown:** 90s
- **Cast Time:** 2.5s
- **Required Focus:** 153
- **Max Mastery:** 100
- **Role:** BURST
- **Power:** Marks an 18, 22, or 26-block radius (default 22) and calls down 10, 15, or 20 comet impacts over 6 seconds (default 15), following the selected option. Each impact deals 8 HP before elemental scaling; PvP damage is capped at 9 HP per cast. Comets launch from two blocks above the caster's head and arc onto their impact points. Impacts break no blocks, start no fires, and leave no updraft.

The comets descend in sequence, giving enemies time to react while punishing groups that remain in the marked area. The area returns to normal after the last impact; the safe updraft belongs to Infernal Sovereignty at Circle 9. The 20-comet and 26-block options require 50 Starfall Crucible mastery.

### Worldtree Beacon

- **Internal ID:** `worldtree_beacon`
- **Element:** Light
- **Circle:** 8
- **Code:** `RSSSS`
- **Mana Cost:** 450
- **Cooldown:** 90s
- **Cast Time:** 2.75s
- **Required Focus:** 153
- **Max Mastery:** 100
- **Role:** SUSTAIN
- **Power:** Creates a beacon with a 16, 20, or 24-block radius (default 20) for 14, 18, or 22 seconds (default 18). Up to 8 players total (the caster plus 7 allies) inside recover 1 HP per second and hold 4 temporary absorption HP while they remain within its area. It does not damage enemies.

A luminous worldtree grows in stages from a sapling to a canopy of radiating branches, while a green healing rain falls beneath it. Each healed ally gains green rings, a heart particle, and a beam from the canopy. Allies who hold the ground receive sustained healing and a small protective buffer, making it a powerful anchor for a team.

### Eventide Collapse

- **Internal ID:** `soul_reclamation`
- **Element:** Dark
- **Circle:** 8
- **Code:** `SLSSS`
- **Mana Cost:** 450
- **Cooldown:** 90s
- **Cast Time:** 3s
- **Required Focus:** 153
- **Max Mastery:** 100
- **Role:** BURST
- **Power:** Forms a dark anomaly at the aimed point (range 26 blocks). Shadows converge, dragging enemies inward and applying Slowness, then the anomaly implodes for heavy damage (22.7 power before scaling) with outward knockback. Radius options are 6, 8, or 10 blocks; pull options are 0.3, 0.45, or 0.6; convergence options are 24, 30, or 40 ticks. The strongest variants cost extra mana. PvP damage is capped at 9 HP per cast. No lasting darkness or environmental change remains.

A violet-black sphere gathers in the air, pulls everything nearby toward its center, and then goes silent for a beat before it implodes. It is a brief anomaly that claims no terrain, not a domain.

### Eye of the Firmament

- **Internal ID:** `eye_of_the_firmament`
- **Element:** Air
- **Circle:** 8
- **Code:** `RSSLS`
- **Mana Cost:** 450
- **Cooldown:** 90s
- **Cast Time:** 2.5s
- **Required Focus:** 153
- **Max Mastery:** 100
- **Role:** UTILITY
- **Power:** Grants the caster and up to 3 nearby allies controlled flight for 22 seconds. Flight speed is approximately 1.2 times normal movement speed. Affected players cannot use melee attacks or offensive spells until they land.

The caster opens an eye in the upper air and borrows the freedom of the sky for the whole group. Its restrictions make it a traversal and scouting power rather than an overwhelming PvP advantage.

### Leviathans Wake

- **Internal ID:** `tidal_reservoir`
- **Element:** Water
- **Circle:** 8
- **Code:** `LRLSL`
- **Mana Cost:** 450
- **Cooldown:** 90s
- **Cast Time:** 3s
- **Required Focus:** 153
- **Max Mastery:** 100
- **Role:** BURST
- **Power:** Calls a leviathan of living water that surges forward at 1 block per tick, engulfing each enemy once for 16 base damage and carrying them, then crashes for 32 base damage with radial knockback. Reach options are 24, 30, or 36 blocks; breadth options are 4, 5, or 6 blocks. PvP damage per hit is capped at 10 HP. Only client-side water is shown; no block is placed, changed, or flooded.

Undertow gathers the water around the caster, Leviathan carries it forward in a surge of jaws, fins, and crest, and Breaker lets the wave fall. Advance and breaker together form the Circle 8 burst budget.

---

## Circle 9

Circle 9 is the peak of the spell system. Each spell should feel like a legendary event with a distinct identity and a meaningful reason to use it. Elemental Circle 9 spells (all except World Gate) manifest as **Domains**: radial areas that expand from the caster, claim and transform terrain, and apply ongoing elemental effects while held. Domains do not recede gradually: when a domain ends (its mana upkeep fails, or the caster disconnects, dies, changes world, or its chunk unloads), all claimed tiles are restored at once.

Domain rules:
- Domains expand outward and hold their tiles while upkeep (120 mana/s by default) is paid; when the domain ends, all claimed blocks are restored at once.
- Transformed domain blocks cannot be broken while owned by an active domain.
- Domains can overlap. Tiles claimed by two domains form a contested border neither side controls, and opposing elements (Fire/Water, Earth/Air, Dark/Light) dampen effects near the border.
- Domain damage/effects apply to hostile mobs and enemy players; allies and the caster are not targeted by hostile effects.
- Fire domain fire is real, tracked, clamped to fire-owned domain space, and cleaned up when the domain ends.

| Spell | Code |
|-------|------|
| World Gate | `SLSLL` |
| Primordial Bastion | `LRLLR` |
| Infernal Sovereignty | `SLSRL` |
| Empyrean Ascendance | `SSSSL` |
| Umbral Oblivion | `RSLRL` |
| Celestial Expanse | `SLRSL` |
| Abyssal Dominion | `LSSSR` |

### World Gate

- **Internal ID:** `world_gate`
- **Element:** None
- **Circle:** 9
- **Code:** `SLSLL`
- **Mana Cost:** 600
- **Cooldown:** 180s
- **Cast Time:** 3.5s
- **Required Focus:** 161
- **Max Mastery:** 100
- **Role:** UTILITY
- **Power:** Establishes a paired portal between two locations in the same world. By default the endpoints can be up to 512 blocks apart (options: 384, 512, or 640), and travellers must either have visited the destination before or be able to see it within 96 blocks. The first cast records the origin; the second cast makes the destination within 3 minutes, at least 3 blocks from the origin. Both gates remain open for 60 seconds and allow up to 8 players to pass through (options: 6, 8, or 10). Region protections and teleport restrictions are respected. Note: by default the 180-second cooldown equals the 3-minute origin window, and the second cast's delay means its payload lands after the origin has expired — without cooldown modifiers, the gate never opens.

The caster tears open a stable road through space itself. For one minute, an expedition can move freely between two distant points instead of making the journey on foot. This is a genuine endgame travel spell, not a short-range blink with a larger number.

### Primordial Bastion

- **Internal ID:** `primordial_bastion`
- **Element:** Earth
- **Circle:** 9
- **Code:** `LRLLR`
- **Mana Cost:** 600
- **Cooldown:** 180s
- **Cast Time:** 3.5s
- **Required Focus:** 161
- **Max Mastery:** 100
- **Role:** DOMAIN
- **Power:** Opens an Earth domain that expands radially (default max radius 32, configurable). Claimed terrain becomes rough earthen/stone/moss ground with pillars, roots, and growth details. Hostiles inside take periodic earth damage, are slowed, and are periodically knocked up by seismic slams. The domain holds while its upkeep is paid, then all claimed tiles are restored at once when it ends.

The ground answers as a seismic domain rather than a single raised structure. Primordial Bastion creates defensible, hazardous terrain that belongs to the caster's earth domain until the domain ends.

### Infernal Sovereignty

- **Internal ID:** `infernal_sovereignty`
- **Element:** Fire
- **Circle:** 9
- **Code:** `SLSRL`
- **Mana Cost:** 600
- **Cooldown:** 150s
- **Cast Time:** 3.5s
- **Required Focus:** 161
- **Max Mastery:** 100
- **Role:** DOMAIN
- **Power:** Opens a Fire domain that expands radially (default max radius 32, configurable). Claimed terrain becomes nether/fire-scarred ground with charred trees and nether details. Fireballs rain across the domain, real fire can ignite on claimed space, and hostiles take periodic fire damage even when no mob is directly targeted. Fire spread is tracked/clamped to fire-owned domain space and cleaned up when the domain ends.

A cataclysmic fire domain settles over the battlefield: meteoric fire from above, real flames on the ground, and a Nether-like transformation that melts away when the domain ends.

### Empyrean Ascendance

- **Internal ID:** `empyrean_ascendance`
- **Element:** Light
- **Circle:** 9
- **Code:** `SSSSL`
- **Mana Cost:** 600
- **Cooldown:** 180s
- **Cast Time:** 3.5s
- **Required Focus:** 161
- **Max Mastery:** 100
- **Role:** DOMAIN
- **Power:** Opens a Light domain that expands radially (default max radius 24, configurable). Claimed terrain becomes radiant quartz/froglight ground with luminous details. Allies inside receive light support/buffs, while hostiles take periodic radiant damage and are smited/weakened. At Dark borders, effects are dampened.

The first dawn claims the ground as sanctuary. It is a radiant domain of protection and punishment, strongest in its interior and contested at the border with darkness.

### Umbral Oblivion

- **Internal ID:** `umbral_oblivion`
- **Element:** Dark
- **Circle:** 9
- **Code:** `RSLRL`
- **Mana Cost:** 600
- **Cooldown:** 150s
- **Cast Time:** 3.5s
- **Required Focus:** 161
- **Max Mastery:** 100
- **Role:** DOMAIN
- **Power:** Opens a Dark domain that expands radially (default max radius 18, configurable). Claimed terrain becomes sculk/deepslate/soul ground with shadow growth. Hostiles inside take periodic dark damage and suffer wither/blindness/drag effects. At Light borders, effects are dampened.

The Hollow King claims the field as shadowed court. Its domain is oppressive terrain and persistent hostile pressure, fading only when the domain ends.

### Celestial Expanse

- **Internal ID:** `celestial_expanse`
- **Element:** Air
- **Circle:** 9
- **Code:** `SLRSL`
- **Mana Cost:** 600
- **Cooldown:** 120s
- **Cast Time:** 3.5s
- **Required Focus:** 161
- **Max Mastery:** 100
- **Role:** DOMAIN
- **Power:** Opens an Air domain that expands radially (default max radius 26, configurable). Claimed terrain gains airy quartz/cloud details. Hostiles are lifted, shoved, and damaged by gusts, while allies gain light aerial mobility inside the domain. At Earth borders, effects are dampened.

The sky descends into a controlled domain of wind. Celestial Expanse is no longer a single travel lane; it is an aerial territory that reshapes movement and combat inside its bounds.

### Abyssal Dominion

- **Internal ID:** `abyssal_dominion`
- **Element:** Water
- **Circle:** 9
- **Code:** `LSSSR`
- **Mana Cost:** 600
- **Cooldown:** 150s
- **Cast Time:** 3.5s
- **Required Focus:** 161
- **Max Mastery:** 100
- **Role:** DOMAIN
- **Power:** Opens a Water domain that expands radially (default max radius 30, configurable). Claimed terrain becomes prismarine/coral/wet ground with temporary water features where safe. Hostiles are pulled, slowed, extinguished, and damaged over time. At Fire borders, effects are dampened and conflict visually.

The leviathan's flood claims the field as a living tide. It controls space through water, drag, and persistent pressure, then drains away when the domain ends.

---
## Notes

- Spell codes are entered by performing the listed actions in order: **R** = Right Click, **L** = Left Click, **S** = Hand Swap.
- Each spell may have configurable options in `/spells`.
