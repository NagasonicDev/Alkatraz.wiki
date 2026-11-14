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

## Circle 5

| Spell | Code |
|-------|------|
| Arcane Ward | `LLRRL` |
| Earth Splitter | `SRRLL` |
| Flame Lance | `RLSLR` |
| Radiance | `LRLRS` |
| Shadow Realm | `SLLSR` |
| Tornado | `RRSRR` |
| Tsunami | `LLRSS` |

### Arcane Ward

- **Internal ID:** `arcane_ward`
- **Element:** None
- **Circle:** 5
- **Code:** `LLRRL`
- **Mana Cost:** 120
- **Cooldown:** 9s
- **Cast Time:** 1.5s
- **Required Focus:** 115
- **Max Mastery:** 100
- **Role:** DENIAL

Weaves a screen of mana around one soul - yours or an ally's - and leaves it standing when you walk away.

### Earth Splitter

- **Internal ID:** `earthsplitter`
- **Element:** Earth
- **Circle:** 5
- **Code:** `SRRLL`
- **Mana Cost:** 120
- **Cooldown:** 9s
- **Cast Time:** 1.5s
- **Required Focus:** 115
- **Max Mastery:** 100
- **Role:** TERRAIN

Cracks the earth open with a widening fissure that travels forward, launching enemies into the air.

### Flame Lance

- **Internal ID:** `flame_lance`
- **Element:** Fire
- **Circle:** 5
- **Code:** `RLSLR`
- **Mana Cost:** 120
- **Cooldown:** 9s
- **Cast Time:** 1.5s
- **Required Focus:** 115
- **Max Mastery:** 100
- **Role:** BURST

A lance of fire narrow enough to pass through a crowd, burning everything it touches exactly once.

### Radiance

- **Internal ID:** `radiance`
- **Element:** Light
- **Circle:** 5
- **Code:** `LRLRS`
- **Mana Cost:** 120
- **Cooldown:** 9s
- **Cast Time:** 1.5s
- **Required Focus:** 115
- **Max Mastery:** 100
- **Role:** SUSTAIN

A burst of holy light that heals allies and sears undead creatures.

### Shadow Realm

- **Internal ID:** `shadow_realm`
- **Element:** Dark
- **Circle:** 5
- **Code:** `SLLSR`
- **Mana Cost:** 120
- **Cooldown:** 9s
- **Cast Time:** 1.5s
- **Required Focus:** 115
- **Max Mastery:** 100
- **Role:** SUSTAIN

Envelops an area in pure darkness, corrupting all who enter.

### Tornado

- **Internal ID:** `tornado`
- **Element:** Air
- **Circle:** 5
- **Code:** `RRSRR`
- **Mana Cost:** 120
- **Cooldown:** 9s
- **Cast Time:** 1.5s
- **Required Focus:** 115
- **Max Mastery:** 100
- **Role:** SUSTAIN

Creates a violent vortex that pulls in and tears apart nearby enemies.

### Tsunami

- **Internal ID:** `tsunami`
- **Element:** Water
- **Circle:** 5
- **Code:** `LLRSS`
- **Mana Cost:** 120
- **Cooldown:** 9s
- **Cast Time:** 1.5s
- **Required Focus:** 115
- **Max Mastery:** 100
- **Role:** BURST

Summons a massive wave that surges forward, placing water blocks and crushing everything in its path.

---

## Circle 6

| Spell | Code |
|-------|------|
| Meteor Shower | `SSRLL` |
| Radiant Brand | `SRLLR` |
| Skeletal Knights | `SRRLS` |
| Tectonic Strike | `LRRLR` |
| Thunderclap | `LRSLS` |
| Undertow | `LSSLL` |
| Warp | `SRSSR` |

### Meteor Shower

- **Internal ID:** `meteor_shower`
- **Element:** Fire
- **Circle:** 6
- **Code:** `SSRLL`
- **Mana Cost:** 165
- **Cooldown:** 11s
- **Cast Time:** 1s
- **Required Focus:** 135
- **Max Mastery:** 100
- **Role:** TERRAIN

Calls down a rain of fiery meteors from the sky, devastating a large area.

### Radiant Brand

- **Internal ID:** `radiant_brand`
- **Element:** Light
- **Circle:** 6
- **Code:** `SRLLR`
- **Mana Cost:** 165
- **Cooldown:** 11s
- **Cast Time:** 1s
- **Required Focus:** 135
- **Max Mastery:** 100
- **Role:** BURST

Seal a mark on one foe. It deals no damage when it is set... ...and everything when it goes out.

### Skeletal Knights

- **Internal ID:** `skeletal_knights`
- **Element:** Dark
- **Circle:** 6
- **Code:** `SRRLS`
- **Mana Cost:** 165
- **Cooldown:** 11s
- **Cast Time:** 1s
- **Required Focus:** 135
- **Max Mastery:** 100
- **Role:** UTILITY

Summon 3 iron-clad skeleton knights mounted on skeletal steeds.

### Tectonic Strike

- **Internal ID:** `tectonic_strike`
- **Element:** Earth
- **Circle:** 6
- **Code:** `LRRLR`
- **Mana Cost:** 165
- **Cooldown:** 11s
- **Cast Time:** 1s
- **Required Focus:** 135
- **Max Mastery:** 100
- **Role:** BURST

Slams the full weight of a mountain into one point, cracking the ground and hurling everything back.

### Thunderclap

- **Internal ID:** `thunderclap`
- **Element:** Air
- **Circle:** 6
- **Code:** `LRSLS`
- **Mana Cost:** 165
- **Cooldown:** 11s
- **Cast Time:** 1s
- **Required Focus:** 135
- **Max Mastery:** 100
- **Role:** BURST

A single concussive blast that shoves everything nearby outward and back.

### Undertow

- **Internal ID:** `undertow`
- **Element:** Water
- **Circle:** 6
- **Code:** `LSSLL`
- **Mana Cost:** 165
- **Cooldown:** 11s
- **Cast Time:** 1s
- **Required Focus:** 135
- **Max Mastery:** 100
- **Role:** BURST

Calls a riptide that hauls one enemy toward you. The further it drags them, the more they suffer.

### Warp

- **Internal ID:** `warp`
- **Element:** None
- **Circle:** 6
- **Code:** `SRSSR`
- **Mana Cost:** 165
- **Cooldown:** 11s
- **Cast Time:** 1s
- **Required Focus:** 135
- **Max Mastery:** 100
- **Role:** UTILITY

Fold space to teleport across great distances in an instant.

---

## Circle 7

| Spell | Code |
|-------|------|
| Choir of Light | `RSSRL` |
| Cyclone Nest | `LRSRL` |
| Everdrain | `LSRSL` |
| Fault Line | `LLSLR` |
| Inferno Pilgrimage | `SLRLR` |
| Umbral Volley | `LRSLR` |
| Waystone Recall | `SSSLS` |

### Choir of Light

- **Internal ID:** `choir_of_light`
- **Element:** Light
- **Circle:** 7
- **Code:** `RSSRL`
- **Mana Cost:** 240
- **Cooldown:** 13s
- **Cast Time:** 1.25s
- **Required Focus:** 144
- **Max Mastery:** 100
- **Role:** BURST

Shards of light orbit you, find their own throats, and sing as one. Answer the choir and it falls silent all at once.

### Cyclone Nest

- **Internal ID:** `cyclone_nest`
- **Element:** Air
- **Circle:** 7
- **Code:** `LRSRL`
- **Mana Cost:** 240
- **Cooldown:** 13s
- **Cast Time:** 1.25s
- **Required Focus:** 144
- **Max Mastery:** 100
- **Role:** SUSTAIN

Set three small tornadoes into the ground and leave them feeding.

### Everdrain

- **Internal ID:** `everdrain`
- **Element:** Water
- **Circle:** 7
- **Code:** `LSRSL`
- **Mana Cost:** 240
- **Cooldown:** 13s
- **Cast Time:** 1.25s
- **Required Focus:** 144
- **Max Mastery:** 100
- **Role:** SUSTAIN

Opens a pool that drinks from every living thing inside it - and hands their life to you.

### Fault Line

- **Internal ID:** `fault_line`
- **Element:** Earth
- **Circle:** 7
- **Code:** `LLSLR`
- **Mana Cost:** 240
- **Cooldown:** 13s
- **Cast Time:** 1.25s
- **Required Focus:** 144
- **Max Mastery:** 100
- **Role:** SUSTAIN

Splits the ground open and keeps splitting it for ten seconds, hurling anything that falls into the crack.

### Inferno Pilgrimage

- **Internal ID:** `inferno_pilgrimage`
- **Element:** Fire
- **Circle:** 7
- **Code:** `SLRLR`
- **Mana Cost:** 240
- **Cooldown:** 13s
- **Cast Time:** 1.25s
- **Required Focus:** 144
- **Max Mastery:** 100
- **Role:** BURST

Loose a wall of flame and it walks the line you were looking down, taking three pulses as it goes.

### Umbral Volley

- **Internal ID:** `umbral_volley`
- **Element:** Dark
- **Circle:** 7
- **Code:** `LRSLR`
- **Mana Cost:** 240
- **Cooldown:** 13s
- **Cast Time:** 1.25s
- **Required Focus:** 144
- **Max Mastery:** 100
- **Role:** BURST

Loose three darts of shadow that hunt the same prey, then split apart and leave a wound that will not close.

### Waystone Recall

- **Internal ID:** `waystone_recall`
- **Element:** None
- **Circle:** 7
- **Code:** `SSSLS`
- **Mana Cost:** 240
- **Cooldown:** 13s
- **Cast Time:** 1.25s
- **Required Focus:** 144
- **Max Mastery:** 100
- **Role:** UTILITY

Names a waystone, and stands you on it before the sound has finished - no channel, no window.

---

## Circle 8

| Spell | Code |
|-------|------|
| Apotheosis | `RSSSS` |
| Continental Shift | `SSLSL` |
| Echo Cast | `LLSLS` |
| Stormcaller | `RSSLS` |
| Sunfire Barrage | `RSLSL` |
| Thousand Waves | `LRLSL` |
| Void Anchor | `SLSSS` |

### Apotheosis

- **Internal ID:** `apotheosis`
- **Element:** Light
- **Circle:** 8
- **Code:** `RSSSS`
- **Mana Cost:** 450
- **Cooldown:** 16s
- **Cast Time:** 1.5s
- **Required Focus:** 153
- **Max Mastery:** 100
- **Role:** UTILITY

Stand still while the light climbs, and it will climb through you. Your own spells cost less and hit harder while it holds.

### Continental Shift

- **Internal ID:** `continental_shift`
- **Element:** Earth
- **Circle:** 8
- **Code:** `SSLSL`
- **Mana Cost:** 450
- **Cooldown:** 16s
- **Cast Time:** 1.5s
- **Required Focus:** 153
- **Max Mastery:** 100
- **Role:** TERRAIN

Channels the crust upward into a plateau you can stand on, and drop off the edge of.

### Echo Cast

- **Internal ID:** `echo_cast`
- **Element:** None
- **Circle:** 8
- **Code:** `LLSLS`
- **Mana Cost:** 450
- **Cooldown:** 16s
- **Cast Time:** 1.5s
- **Required Focus:** 153
- **Max Mastery:** 100
- **Role:** UTILITY

Takes the last three things you cast and makes you cast them again, in order, for sixty percent.

### Stormcaller

- **Internal ID:** `stormcaller`
- **Element:** Air
- **Circle:** 8
- **Code:** `RSSLS`
- **Mana Cost:** 450
- **Cooldown:** 16s
- **Cast Time:** 1.5s
- **Required Focus:** 153
- **Max Mastery:** 100
- **Role:** UTILITY

Channel the storm to lift you into flight for a short time.

### Sunfire Barrage

- **Internal ID:** `sunfire_barrage`
- **Element:** Fire
- **Circle:** 8
- **Code:** `RSLSL`
- **Mana Cost:** 450
- **Cooldown:** 16s
- **Cast Time:** 1.5s
- **Required Focus:** 153
- **Max Mastery:** 100
- **Role:** BURST

Hold still and the sun finds five things to burn. Move, or get hit, and it finds nothing.

### Thousand Waves

- **Internal ID:** `thousand_waves`
- **Element:** Water
- **Circle:** 8
- **Code:** `LRLSL`
- **Mana Cost:** 450
- **Cooldown:** 16s
- **Cast Time:** 1.5s
- **Required Focus:** 153
- **Max Mastery:** 100
- **Role:** BURST

Hold to gather the sea, then release eight crests at once - each one heavier than the last.

### Void Anchor

- **Internal ID:** `void_anchor`
- **Element:** Dark
- **Circle:** 8
- **Code:** `SLSSS`
- **Mana Cost:** 450
- **Cooldown:** 16s
- **Cast Time:** 1.5s
- **Required Focus:** 153
- **Max Mastery:** 100
- **Role:** UTILITY

Tear a bound horror from the ground and set it to hold what comes within its reach.

---

## Circle 9

| Spell | Code |
|-------|------|
| Arcane Resonance | `SLSLL` |
| Crown of Dawn | `SSSSL` |
| Inferno Rite | `SLSRL` |
| Oblivion | `RSLRL` |
| Skywrath | `SLRSL` |
| Tide of the Deep | `LSSSR` |
| Worldbreaker | `LRLLR` |

### Arcane Resonance

- **Internal ID:** `arcane_resonance`
- **Element:** None
- **Circle:** 9
- **Code:** `SLSLL`
- **Mana Cost:** 600
- **Cooldown:** 0s
- **Cast Time:** 2s
- **Required Focus:** 161
- **Max Mastery:** 100
- **Role:** UTILITY

For forty-two seconds, your spells hit harder and echo a moment later. Cast again to end the resonance early.

### Crown of Dawn

- **Internal ID:** `crown_of_dawn`
- **Element:** Light
- **Circle:** 9
- **Code:** `SSSSL`
- **Mana Cost:** 600
- **Cooldown:** 0s
- **Cast Time:** 2s
- **Required Focus:** 161
- **Max Mastery:** 100
- **Role:** SUSTAIN

The crown lifts you and holds you there, searing what stands close and stripping its armour. The light around you turns arrows.

### Inferno Rite

- **Internal ID:** `inferno_rite`
- **Element:** Fire
- **Circle:** 9
- **Code:** `SLSRL`
- **Mana Cost:** 600
- **Cooldown:** 20s
- **Cast Time:** 2s
- **Required Focus:** 161
- **Max Mastery:** 100
- **Role:** BURST

Ignite foes in a wide arc. Three paced blasts spread the fire across the fight over twelve seconds.

### Oblivion

- **Internal ID:** `oblivion`
- **Element:** Dark
- **Circle:** 9
- **Code:** `RSLRL`
- **Mana Cost:** 600
- **Cooldown:** 0s
- **Cast Time:** 2s
- **Required Focus:** 161
- **Max Mastery:** 100
- **Role:** SUSTAIN

A hole opens and follows you. It drags the hostile inward, bleeds them dry, and hands you a quarter of all it takes.

### Skywrath

- **Internal ID:** `skywrath`
- **Element:** Air
- **Circle:** 9
- **Code:** `SLRSL`
- **Mana Cost:** 600
- **Cooldown:** 0s
- **Cast Time:** 2s
- **Required Focus:** 161
- **Max Mastery:** 100
- **Role:** SUSTAIN

Call down a violent storm that follows you and strikes nearby enemies for 24 seconds.

### Tide of the Deep

- **Internal ID:** `tide_of_the_deep`
- **Element:** Water
- **Circle:** 9
- **Code:** `LSSSR`
- **Mana Cost:** 600
- **Cooldown:** 0s
- **Cast Time:** 2s
- **Required Focus:** 161
- **Max Mastery:** 100
- **Role:** SUSTAIN

Waves drag the hostile into a clump and bleed them there. You mend from all of it - whether or not you stand in the flood.

### Worldbreaker

- **Internal ID:** `worldbreaker`
- **Element:** Earth
- **Circle:** 9
- **Code:** `LRLLR`
- **Mana Cost:** 600
- **Cooldown:** 20s
- **Cast Time:** 2s
- **Required Focus:** 161
- **Max Mastery:** 100
- **Role:** TERRAIN

Split the ground with twin rifts and raise the earth between them. After a brief hold, the slab falls and the rifts collapse inward.

---

## Notes

- Spell codes are entered by performing the listed actions in order: **R** = Right Click, **L** = Left Click, **S** = Hand Swap.
- Each spell may have configurable options in `/spells`.
