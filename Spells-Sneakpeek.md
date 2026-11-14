# Spells

Alkatraz features **68 spells** across **7 elements**. Each spell has configurable options that can be adjusted from the Spell Menu (`/spells`).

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
| Dark | Dark Purple | Debuffs, stealth, summons |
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

Teleports you a short distance in the direction you are facing.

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

## Reworked High-Circle Spell Design

Circles 5–9 are intended to feel like a genuine progression from advanced magic to world-shaping magic. Higher circles should unlock new capabilities and larger-scale effects, not simply repeat lower-circle damage spells with bigger numbers. The spell list deliberately includes exploration, crafting, traversal, recovery, group support, construction, and PvE specialisation alongside combat options.

### Power and balance conventions

- **Power values are baselines at 100% mastery.** They can be adjusted through the spell's configurable options. Damage and healing are measured in Minecraft health points (HP), where 2 HP equals one heart.
- **PvE and PvP are tuned separately.** Where a spell can damage players, its PvP limit is stated. Unless stated otherwise, normal armour, resistance, region protection, and server damage rules still apply.
- **Cooldowns are real cooldowns, not effect durations.** A persistent effect does not become reusable when its duration ends early. Every spell has a finite cooldown; none of the highest-circle spells should be permanently maintained for free.
- **Temporary terrain is reversible.** Constructed blocks must not replace containers, ores, player builds, or protected blocks. Save the original block states and restore only blocks that have not been changed by a player since the spell placed them. No spell below should cause uncontrolled fire spread or permanent terrain grief.
- Summons should respect per-caster entity limits, despawn cleanly, and avoid targeting players unless a spell explicitly says otherwise.

The existing spell codes are retained for their respective element slots, so the five-action combinations do not need to change. The concepts, names, and internal IDs below are new.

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
- **Cast Time:** 1.75s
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
- **Cast Time:** 1.75s
- **Required Focus:** 115
- **Max Mastery:** 100
- **Role:** TERRAIN
- **Power:** Creates a 3-block-wide stone bridge up to 18 blocks long at a targeted point within 24 blocks. The bridge lasts 45 seconds and can span gaps and liquid surfaces. It cannot replace protected or non-replaceable blocks.

Call a bridge out of the earth itself, making dangerous crossings straightforward for you and your group. Unlike a combat wall, its main purpose is getting somewhere that would otherwise be difficult to reach.

### Emberforge

- **Internal ID:** `emberforge`
- **Element:** Fire
- **Circle:** 5
- **Code:** `RLSLR`
- **Mana Cost:** 120
- **Cooldown:** 30s
- **Cast Time:** 2s
- **Required Focus:** 115
- **Max Mastery:** 100
- **Role:** UTILITY
- **Power:** Instantly smelts up to 16 eligible raw ores or food items in the caster's inventory. It produces the normal furnace output, consumes no fuel, and does not duplicate furnace experience or bonus drops.

A miniature forge burns in the caster's hands, transforming raw materials without the need to return to a base. A practical spell for miners, explorers, and anyone operating far from home.

### Sanctuary Bloom

- **Internal ID:** `sanctuary_bloom`
- **Element:** Light
- **Circle:** 5
- **Code:** `LRLRS`
- **Mana Cost:** 120
- **Cooldown:** 32s
- **Cast Time:** 1.75s
- **Required Focus:** 115
- **Max Mastery:** 100
- **Role:** SUSTAIN
- **Power:** Restores 6 HP to up to 6 allies within an 8-block radius and removes one negative potion effect from each. It does not damage enemies.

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
- **Power:** Summons a wisp for 35 seconds. It illuminates a 10-block area, highlights dropped items within 16 blocks, and draws the caster's own eligible drops toward them from up to 8 blocks away. It cannot pick up items owned by other players.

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
- **Power:** Grants controlled gliding and slow falling for 18 seconds. Horizontal movement is approximately 25% faster than normal gliding, and the caster takes no fall damage while the effect is active.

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
- **Power:** Grants Water Breathing and a 30% underwater movement-speed bonus for 90 seconds. It immediately extinguishes the caster and up to 2 nearby allies.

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
- **Cast Time:** 2s
- **Required Focus:** 135
- **Max Mastery:** 100
- **Role:** UTILITY
- **Power:** Teleports the caster and up to 2 nearby consenting allies to a targeted location up to 30 blocks away. The destination must have safe space and a clear teleport path; it cannot cross worlds or protected-region restrictions.

The caster folds a short stretch of space into itself, moving a small group past a wall, ravine, or dangerous approach. It is a tactical repositioning spell, not a long-distance replacement for travel magic.

### Quarryheart

- **Internal ID:** `quarryheart`
- **Element:** Earth
- **Circle:** 6
- **Code:** `LRRLR`
- **Mana Cost:** 165
- **Cooldown:** 45s
- **Cast Time:** 2s
- **Required Focus:** 135
- **Max Mastery:** 100
- **Role:** TERRAIN
- **Power:** Extracts up to 24 natural stone-family blocks from a targeted 5×5×5 area within 24 blocks. Eligible blocks become their normal drops; ores, containers, player-placed blocks, and protected blocks are excluded.

A stone heart turns beneath the ground and draws a measured quantity of rock to the surface. It speeds up quarrying without becoming an unrestricted vein-mining or base-destruction tool.

### Phoenix Reprieve

- **Internal ID:** `phoenix_reprieve`
- **Element:** Fire
- **Circle:** 6
- **Code:** `SSRLL`
- **Mana Cost:** 165
- **Cooldown:** 60s
- **Cast Time:** 2.25s
- **Required Focus:** 135
- **Max Mastery:** 100
- **Role:** UTILITY
- **Power:** Places a 45-second phoenix seal on one ally within 20 blocks. The next otherwise-lethal hit instead leaves them at 4 HP and grants 3 seconds of fire resistance. In PvP, the seal leaves the target at 2 HP and grants no invulnerability window; void and administrative damage are not prevented.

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
- **Power:** Heals up to 8 allies within 12 blocks for 8 HP and removes up to 2 negative potion effects from each. It has no offensive effect.

A radiant beacon forms overhead and sends a coordinated wave of recovery through the party. Its strength is reliable group stabilisation after a difficult encounter.

### Wraithbound Retinue

- **Internal ID:** `wraithbound_retinue`
- **Element:** Dark
- **Circle:** 6
- **Code:** `SRRLS`
- **Mana Cost:** 165
- **Cooldown:** 50s
- **Cast Time:** 2s
- **Required Focus:** 135
- **Max Mastery:** 100
- **Role:** UTILITY
- **Power:** Summons 2 wraith sentinels for 45 seconds. Each deals 4 HP to hostile mobs every 3 seconds, prioritises mobs attacking the caster, and briefly marks targets for the party. They do not attack players.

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
| Wayfarer's Call | `SSSLS` |
| Stone Bastion | `LLSLR` |
| Dragon's Wake | `SLRLR` |
| Dawn Chorus | `RSSRL` |
| Veil of the Unseen Court | `LRSLR` |
| Tempest Road | `LRSRL` |
| Leviathan's Passage | `LSRSL` |

### Wayfarer's Call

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
- **Power:** Calls up to 5 consenting party members from within 64 blocks to the caster's location after a 5-second channel. The spell fails safely if the destination is obstructed or the teleport would cross a world or protected-region boundary.

A great rune appears above the caster and answers the call of nearby allies. It is designed to regroup an expedition after the party gets separated, rather than to pull unwilling players into combat.

### Stone Bastion

- **Internal ID:** `stone_bastion`
- **Element:** Earth
- **Circle:** 7
- **Code:** `LLSLR`
- **Mana Cost:** 240
- **Cooldown:** 60s
- **Cast Time:** 2.5s
- **Required Focus:** 144
- **Max Mastery:** 100
- **Role:** DENIAL
- **Power:** Raises a temporary 11×11 stone refuge with walls 5 blocks high, a protected central space, and two exits. It lasts 90 seconds and can shelter a party from mobs and projectiles. It only replaces air or explicitly replaceable blocks.

The ground rises into a compact fortress, giving a group time to heal, organise, or survive a wave of enemies. Its defensive value is much greater than its damage potential.

### Dragon's Wake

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
- **Power:** Sends a 30-block-long, 6-block-wide wave of dragonfire forward in 2 pulses. Hostile mobs take up to 10 HP total and burn for 4 seconds; players take up to 4 HP total. The flame does not spread or permanently ignite blocks.

A dragon-shaped front of flame rolls across the ground, scorching a route through a mob formation. It is a strong line attack, but its warning and narrow path give enemies room to avoid it.

### Dawn Chorus

- **Internal ID:** `dawn_chorus`
- **Element:** Light
- **Circle:** 7
- **Code:** `RSSRL`
- **Mana Cost:** 240
- **Cooldown:** 55s
- **Cast Time:** 2.25s
- **Required Focus:** 144
- **Max Mastery:** 100
- **Role:** SUSTAIN
- **Power:** Affects up to 8 allies within an 18-block radius. It restores 8 HP immediately, removes up to 2 negative effects, and grants Regeneration equivalent to 1 HP per second for 6 seconds.

A chorus of light gathers around the party, steadily restoring a group rather than focusing all its power into one target. Particularly effective during boss encounters and long dungeon runs.

### Veil of the Unseen Court

- **Internal ID:** `veil_of_the_unseen_court`
- **Element:** Dark
- **Circle:** 7
- **Code:** `LRSLR`
- **Mana Cost:** 240
- **Cooldown:** 60s
- **Cast Time:** 2.5s
- **Required Focus:** 144
- **Max Mastery:** 100
- **Role:** UTILITY
- **Power:** Conceals the caster and up to 4 nearby allies from hostile mobs for 25 seconds. Hostile mobs will not acquire concealed players unless attacked. Attacking or casting an offensive spell breaks concealment for that player. Other players can still see them.

A court of shadows folds around the group, allowing them to pass through dangerous areas without fighting every creature in the way. This is a PvE infiltration and escape tool, not player invisibility.

### Tempest Road

- **Internal ID:** `tempest_road`
- **Element:** Air
- **Circle:** 7
- **Code:** `LRSRL`
- **Mana Cost:** 240
- **Cooldown:** 55s
- **Cast Time:** 2.25s
- **Required Focus:** 144
- **Max Mastery:** 100
- **Role:** UTILITY
- **Power:** Creates a 36-block-long, 6-block-wide wind lane for 30 seconds. Players who enter are carried along it at high speed and receive Slow Falling on exit. The lane can cross gaps but cannot carry players through solid terrain.

A visible road of spiralling air links two points across the landscape. Allies can use it repeatedly while it remains active, making it useful for moving a group through difficult terrain.

### Leviathan's Passage

- **Internal ID:** `leviathans_passage`
- **Element:** Water
- **Circle:** 7
- **Code:** `LSRSL`
- **Mana Cost:** 240
- **Cooldown:** 60s
- **Cast Time:** 2.5s
- **Required Focus:** 144
- **Max Mastery:** 100
- **Role:** UTILITY
- **Power:** Summons a spectral leviathan mount for 45 seconds. It carries the caster and up to 2 passengers across water and ordinary terrain at approximately 1.5 times normal sprint speed. Passengers receive Water Breathing while mounted.

A great water spirit rises beneath the party and carries them like a living vessel. It is a distinctive travel summon, not simply another wave that damages everything in front of it.

---

## Circle 8

Circle 8 is near-legendary magic. These spells should change how players approach an expedition or major encounter: reliable return routes, substantial construction, prolonged group support, and effects that are difficult to replicate with ordinary spells.

| Spell | Code |
|-------|------|
| Chronicle Anchor | `LLSLS` |
| Titan's Causeway | `SSLSL` |
| Starfall Crucible | `RSLSL` |
| Worldtree Beacon | `RSSSS` |
| Soul Reclamation | `SLSSS` |
| Eye of the Firmament | `RSSLS` |
| Tidal Reservoir | `LRLSL` |

### Chronicle Anchor

- **Internal ID:** `chronicle_anchor`
- **Element:** None
- **Circle:** 8
- **Code:** `LLSLS`
- **Mana Cost:** 450
- **Cooldown:** 90s
- **Cast Time:** 2.75s
- **Required Focus:** 153
- **Max Mastery:** 100
- **Role:** UTILITY
- **Power:** Records the caster's current safe location for 120 seconds. Recasting the spell returns the caster and up to 3 nearby consenting allies to that point. It does not rewind health, inventory, cooldowns, or other world state.

The caster writes a moment into an arcane chronicle and can later return to the recorded place. It is a powerful expedition safety tool, but not a way to undo deaths or duplicate resources.

### Titan's Causeway

- **Internal ID:** `titans_causeway`
- **Element:** Earth
- **Circle:** 8
- **Code:** `SSLSL`
- **Mana Cost:** 450
- **Cooldown:** 75s
- **Cast Time:** 2.75s
- **Required Focus:** 153
- **Max Mastery:** 100
- **Role:** TERRAIN
- **Power:** Raises a stone causeway up to 48 blocks long and 5 blocks wide. It can span large gaps and liquid surfaces, remains for 120 seconds, and supports a full party. It cannot replace protected or non-replaceable blocks.

A colossal stone pathway rises in a single line, turning an otherwise impassable chasm into a route. The spell is focused on large-scale traversal and construction, not crushing enemies.

### Starfall Crucible

- **Internal ID:** `starfall_crucible`
- **Element:** Fire
- **Circle:** 8
- **Code:** `RSLSL`
- **Mana Cost:** 450
- **Cooldown:** 90s
- **Cast Time:** 2.75s
- **Required Focus:** 153
- **Max Mastery:** 100
- **Role:** BURST
- **Power:** Marks a 22-block radius and calls down 3 comet impacts over 6 seconds. Each impact deals 8 HP to hostile mobs and 3 HP to players; maximum damage is 24 HP to mobs and 9 HP to players. After the final impact, a central updraft lasts 8 seconds and can lift players safely.

Three blazing fragments descend in sequence, giving enemies time to react while punishing groups that remain in the marked area. The impact site then becomes a temporary launch point for repositioning or escape.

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
- **Power:** Creates a beacon with a 20-block radius for 18 seconds. Up to 8 allies inside recover 1 HP per second and gain 4 temporary absorption HP while they remain within its area. It does not damage enemies.

A luminous worldtree takes root in the air above the battlefield. Allies who hold the ground around it receive sustained healing and a small protective buffer, making it a powerful anchor for a team.

### Soul Reclamation

- **Internal ID:** `soul_reclamation`
- **Element:** Dark
- **Circle:** 8
- **Code:** `SLSSS`
- **Mana Cost:** 450
- **Cooldown:** 120s
- **Cast Time:** 3s
- **Required Focus:** 153
- **Max Mastery:** 100
- **Role:** UTILITY
- **Power:** Locates the caster's most recent death location within 128 blocks and retrieves their owner-tagged dropped items, provided the drops are still present and the chunks are loaded. It can recover drops from the last 10 minutes only and cannot retrieve another player's belongings.

The caster calls their scattered possessions back through the veil. This is a high-value recovery spell for dangerous expeditions, not a way to recover items that have already despawned or been destroyed.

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

### Tidal Reservoir

- **Internal ID:** `tidal_reservoir`
- **Element:** Water
- **Circle:** 8
- **Code:** `LRLSL`
- **Mana Cost:** 450
- **Cooldown:** 85s
- **Cast Time:** 2.75s
- **Required Focus:** 153
- **Max Mastery:** 100
- **Role:** TERRAIN
- **Power:** Creates a flowing channel up to 36 blocks long and 6 blocks wide for 90 seconds. It extinguishes fire, moves boats and swimmers along its current, and can irrigate farmland. All placed water is temporary and must be safely restored when the effect ends.

A reservoir breaks open and sends a controlled river across the landscape. It can turn dry terrain into a temporary water route, support farming, or provide a fast path for boats.

---

## Circle 9

Circle 9 is the peak of the spell system. Each spell should feel like a legendary event with a distinct identity and a meaningful reason to use it. These are not merely stronger versions of Circle 8: they open world-scale travel, reshape large areas, protect entire parties from disaster, or unleash encounter-defining power. Their high mana costs are paired with long cooldowns and clear limits.

| Spell | Code |
|-------|------|
| World Gate | `SLSLL` |
| Atlas Unbound | `LRLLR` |
| Starfall Cataclysm | `SLSRL` |
| Covenant of the First Dawn | `SSSSL` |
| Hollow King's Court | `RSLRL` |
| Empyrean Passage | `SLRSL` |
| Leviathan's Testament | `LSSSR` |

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
- **Power:** Establishes a paired portal between two locations in the same world, up to 512 blocks apart. The first cast records the origin; the second creates the destination within 3 minutes. Both gates remain open for 60 seconds and allow up to 8 players to pass through. Region protections and teleport restrictions are respected.

The caster tears open a stable road through space itself. For one minute, an expedition can move freely between two distant points instead of making the journey on foot. This is a genuine endgame travel spell, not a short-range blink with a larger number.

### Atlas Unbound

- **Internal ID:** `atlas_unbound`
- **Element:** Earth
- **Circle:** 9
- **Code:** `LRLLR`
- **Mana Cost:** 600
- **Cooldown:** 180s
- **Cast Time:** 3.5s
- **Required Focus:** 161
- **Max Mastery:** 100
- **Role:** TERRAIN
- **Power:** Raises and reshapes a 32×32 area into a series of broad stone terraces, with a maximum elevation change of 12 blocks. The formation lasts 180 seconds and can create ramps, overlooks, and defensible high ground. It only replaces air or approved replaceable blocks; protected terrain and player structures are untouched.

The caster commands the local landscape to rise in tiers, as though a piece of a mountain had been lifted into place. It can create a temporary route, a commanding overlook, or an enormous defensive position. The spell's scale should be immediately visible from a distance.

### Starfall Cataclysm

- **Internal ID:** `starfall_cataclysm`
- **Element:** Fire
- **Circle:** 9
- **Code:** `SLSRL`
- **Mana Cost:** 600
- **Cooldown:** 150s
- **Cast Time:** 3.5s
- **Required Focus:** 161
- **Max Mastery:** 100
- **Role:** BURST
- **Power:** Marks a 32-block radius, then calls down 3 colossal star-fragments after a 2-second warning. Each impact deals 10 HP to hostile mobs and 4 HP to players, for a maximum of 30 HP to mobs and 12 HP to players. Impacts do not break blocks or cause fire spread.

The sky darkens around a burning point before three enormous fragments strike in succession. This is the Circle 9 spell for overwhelming a boss encounter or clearing a large hostile force. Its visible warning, separated impacts, and reduced PvP damage give opponents a chance to respond.

### Covenant of the First Dawn

- **Internal ID:** `covenant_of_the_first_dawn`
- **Element:** Light
- **Circle:** 9
- **Code:** `SSSSL`
- **Mana Cost:** 600
- **Cooldown:** 180s
- **Cast Time:** 3.5s
- **Required Focus:** 161
- **Max Mastery:** 100
- **Role:** SUSTAIN
- **Power:** Protects up to 10 allies within a 24-block radius. It restores 10 HP, removes all negative potion effects, and grants a 45-second dawn ward. Once during that period, the ward prevents a lethal hit and leaves its recipient at 1 HP. In PvP, the ward has no additional invulnerability; void and administrative damage bypass it.

A pillar of first light descends over the party and binds each ally to a final safeguard. This is the ultimate group recovery and survival spell: it can turn a likely expedition wipe into a chance to regroup, but its long cooldown makes its timing important.

### Hollow King's Court

- **Internal ID:** `hollow_kings_court`
- **Element:** Dark
- **Circle:** 9
- **Code:** `RSLRL`
- **Mana Cost:** 600
- **Cooldown:** 150s
- **Cast Time:** 3.5s
- **Required Focus:** 161
- **Max Mastery:** 100
- **Role:** SUSTAIN
- **Power:** Creates an 18-block-radius shadow domain for 30 seconds and summons 4 spectral knights. The knights taunt hostile mobs and deal 5 HP every 2.5 seconds. Hostile mobs entering the domain are briefly slowed and marked. The domain does not control, damage, or forcibly move players.

A throne rises from a pool of darkness and calls its court to battle. The knights protect allies, hold the attention of dangerous mobs, and make the area around the throne safer to occupy. Its strength is battlefield control and PvE protection, not direct player suppression.

### Empyrean Passage

- **Internal ID:** `empyrean_passage`
- **Element:** Air
- **Circle:** 9
- **Code:** `SLRSL`
- **Mana Cost:** 600
- **Cooldown:** 120s
- **Cast Time:** 3.5s
- **Required Focus:** 161
- **Max Mastery:** 100
- **Role:** UTILITY
- **Power:** Creates a high-speed wind passage from the caster to a targeted destination up to 96 blocks away. The passage carries the caster and up to 7 consenting allies over 8 seconds, safely crossing gaps and uneven terrain. Passengers cannot attack or cast offensive spells while travelling and receive Slow Falling when they arrive.

The caster opens a path through the upper air and sends an entire party across the landscape in a single controlled journey. It is one of the strongest group-mobility spells in the game, built for exploration, rapid reinforcement, and retreat.

### Leviathan's Testament

- **Internal ID:** `leviathans_testament`
- **Element:** Water
- **Circle:** 9
- **Code:** `LSSSR`
- **Mana Cost:** 600
- **Cooldown:** 150s
- **Cast Time:** 3.5s
- **Required Focus:** 161
- **Max Mastery:** 100
- **Role:** BURST
- **Power:** Summons a colossal tidal front up to 60 blocks long and 14 blocks wide. It carries the caster and up to 7 allies safely along its path, pushes hostile mobs aside, and deals 12 HP to mobs or 6 HP to players caught in the surge. The temporary water remains for 20 seconds, extinguishes fire, and then restores the original replaceable blocks.

A towering wall of water advances like a living sea-beast. It can sweep a party across a battlefield, clear a route through hostile mobs, extinguish a burning area, or create a dramatic opening during a boss fight. It is both a major traversal tool and a high-impact area spell.

---
## Notes

- Spell codes are entered by performing the listed actions in order: **R** = Right Click, **L** = Left Click, **S** = Hand Swap.
- Each spell may have configurable options in `/spells`.
