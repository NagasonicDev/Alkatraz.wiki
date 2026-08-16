# Spells

Alkatraz features **36 spells** across **7 elements**. Each spell has configurable options that can be adjusted from the Spell Menu (`/spells`).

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

## Quick Reference

| Spell | Element | Circle | Mana | Cooldown | Cast Type | Description |
|-------|---------|--------|------|----------|-----------|-------------|
| Magic Missile | None | 0 | 5 | 0.5s | Projectile | Short burst of mana dealing small damage |
| Air Burst | Air | 1 | 15 | 3s | Self | Burst of air launching enemies backward |
| Earth Throw | Earth | 1 | 15 | 4s | Projectile | Chunk of earth launched forward |
| Fireball | Fire | 1 | 15 | 3s | Projectile | Small ball of fire shot at an enemy |
| Water Sphere | Water | 1 | 15 | 5s | Projectile | Ball of water propelled in a direction |
| Air Blades | Air | 2 | 40 | 6s | Fan | Fan of cutting air blades |
| Buff | Light | 2 | 40 | 30s | Self/Target | Applies configured buffs for a duration |
| Debuff | Dark | 2 | 45 | 25s | Target | Applies configured debuffs to a target |
| Detect | None | 2 | 75 | 15s | Self | Glows nearby entities |
| Earth Spike | Earth | 2 | 45 | 10s | Target | Spike of rock launching enemies upward |
| Fire Blast | Fire | 2 | 75 | 7.5s | Projectile | Large fireball igniting surroundings |
| Lesser Heal | Light | 2 | 75 | 20s | Target | Heals self or a target |
| Stealth | None | 2 | 75 | 0s | Self | Hides the player, costing mana per second |
| Swift | Air | 2 | 35 | 5s | Self | Gust of air propelling caster forward |
| Water Pulse | Water | 2 | 50 | 8s | Self/AoE | Wave knocking back enemies, extinguishes fire |
| Wind Vortex | Air | 2 | 30 | 8s | Self/AoE | Vortex pulling enemies toward caster |
| Barrier | None | 3 | 100 | 30s | Self | Shield of mana blocking attacks |
| Dark Tendrils | Dark | 3 | 50 | 15s | Summon | Tendrils that hunt targets and inflict debuffs |
| Disguise | None | 3 | 105 | 60s | Self | Changes appearance to another player |
| Fire Wall | Fire | 3 | 125 | 12.5s | Wall | Wall of fire blocking and damaging enemies |
| Geyser | Water | 3 | 40 | 6s | Self/AoE | Column of water erupting in front of caster |
| Heal | Light | 3 | 90 | 45s | Target | Powerful healing for self or a target |
| Tremor | Earth | 3 | 101 | 25s | AoE | Shockwave through the ground |
| Blink | None | 4 | 40 | 8s | Self | Teleport a short distance |
| Earthen Wall | Earth | 4 | 70 | 15s | Wall | Wall of earth blocking and damaging enemies |
| Flaming Volley | Fire | 4 | 60 | 10s | Volley | Volley of flaming arrows |
| Light Buff | Light | 4 | 50 | 20s | AoE | AoE buff blessing nearby allies |
| Summon Zombies | Dark | 4 | 90 | 30s | Summon | Summons zombies from the ground |
| Whirlpool | Water | 4 | 55 | 25s | AoE | Whirlpool pulling and damaging enemies |
| Wind Barrier | Air | 4 | 80 | 25s | Self | Barrier deflecting projectiles and damaging enemies |
| Meteor Shower | Fire | 5 | 100 | 30s | AoE | Rain of fiery meteors from the sky |
| Tsunami | Water | 5 | 90 | 25s | Wave | Massive wave surging forward |
| Fissure | Earth | 5 | 105 | 28s | AoE | Cracks the earth open with a widening fissure |
| Tornado | Air | 5 | 110 | 35s | AoE | Violent vortex pulling and tearing apart enemies |
| Radiance | Light | 5 | 95 | 30s | AoE | Burst of holy light healing allies and searing undead |
| Shadow Realm | Dark | 5 | 115 | 35s | AoE | Envelops an area in pure darkness |

---

## Circle 0 (Starting)

### Magic Missile

| Property | Value |
|----------|-------|
| **Internal ID** | `magic_missile` |
| **Element** | None |
| **Code** | `RRRRR` |
| **Mana Cost** | 5 |
| **Cooldown** | 0.5s |
| **Cast Time** | 0.25s |
| **Max Mastery** | 250 |
| **Power** | 1 |
| **Mastery Bar** | Blue |

A short burst of mana that deals small damage to enemies.

**Options:**

| Option | Values |
|--------|--------|
| Range | Short (12) / Normal (20) / Long (30) |

---

## Circle 1

### Air Burst

| Property | Value |
|----------|-------|
| **Internal ID** | `air_burst` |
| **Element** | Air |
| **Code** | `RRLLS` |
| **Mana Cost** | 15 |
| **Cooldown** | 3s |
| **Cast Time** | 0.5s |
| **Max Mastery** | 100 |
| **Power** | 1.5 |

A burst of air that launches enemies backward. Doesn't do any damage.

**Options:**

| Option | Values |
|--------|--------|
| Blast Size | Small (0.75) / Normal (1.0) / Large (1.3) |
| Range | Extra Low (5) / Low (7.5) / Normal (10) / Extended (12.5) |

### Earth Throw

| Property | Value |
|----------|-------|
| **Internal ID** | `earth_throw` |
| **Element** | Earth |
| **Code** | `SSRRR` |
| **Mana Cost** | 15 |
| **Cooldown** | 4s |
| **Cast Time** | 0.75s |
| **Max Mastery** | 100 |
| **Power** | 4 |

Throws a chunk of earth forward. Launches enemies upwards when landing.

**Options:**

| Option | Values |
|--------|--------|
| Throw Force | Lob (0.7) / Normal (1.0) / Hurl (1.35) |
| Impact Radius | Tight (2) / Standard (3) / Wide (4) |

### Fireball

| Property | Value |
|----------|-------|
| **Internal ID** | `fireball` |
| **Element** | Fire |
| **Code** | `LLLLL` |
| **Mana Cost** | 15 |
| **Cooldown** | 3s |
| **Cast Time** | 0.5s |
| **Max Mastery** | 100 |
| **Power** | 2 |

A small ball of fire that can be shot at an enemy.

**Options:**

| Option | Values |
|--------|--------|
| Speed | Slow (0.3) / Normal (0.5) / Fast (0.8) / Blazing (1.2) |
| Breaks Blocks | Breaks Blocks / Blocks Protected |
| Size | Small (0.5) / Normal (1.5) / Large (2.0) |

### Water Sphere

| Property | Value |
|----------|-------|
| **Internal ID** | `water_sphere` |
| **Element** | Water |
| **Code** | `RRSLL` |
| **Mana Cost** | 15 |
| **Cooldown** | 5s |
| **Cast Time** | 0.5s |
| **Max Mastery** | 100 |
| **Power** | 2 |

A small ball of water that can be propelled in a direction.

**Options:**

| Option | Values |
|--------|--------|
| Range | Close (25) / Normal (40) / Far (55) |
| Size | Small (0.5) / Standard (0.75) / Large (1.1) |

---

## Circle 2

### Air Blades

| Property | Value |
|----------|-------|
| **Internal ID** | `air_blades` |
| **Element** | Air |
| **Code** | `RLSRS` |
| **Mana Cost** | 40 |
| **Cooldown** | 6s |
| **Cast Time** | 0.8s |
| **Max Mastery** | 100 |
| **Power** | 4.5 |
| **Blade Speed** | 1.2 blocks/tick |
| **Blade Range** | 24 blocks |
| **Blade Spread** | 30 degrees |

Arm yourself with blades of wind, releasing a fan of cutting air towards your foes.

**Options:**

| Option | Values |
|--------|--------|
| Blade Count | Single (1) / Tri-Blade (3) / Five Blades (5) |
| Size | Small (0.4) / Normal (0.6) / Large (0.8) |

### Buff

| Property | Value |
|----------|-------|
| **Internal ID** | `buff` |
| **Element** | Light |
| **Code** | `SRLSS` |
| **Mana Cost** | 40 |
| **Cooldown** | 30s |
| **Cast Time** | 1.5s |
| **Max Mastery** | 100 |
| **Base Duration** | 30s |
| **Target Range** | 20 |

Applies your configured buffs for a set duration. Sneak to buff another player.

**Options:**

| Option | Values |
|--------|--------|
| Duration | Short (15s, -10 mana) / Normal (30s) / Extended (60s, +20 mana) |
| Buff Pool | Configure up to 3 buff slots from: +15% Strength, +25% Strength, +20% Speed, +35% Speed, +15% Defence, +25% Defence, +20% Mana Regen, +20% Magic Power, +15% Cast Speed, +10 Elemental Affinity |

### Debuff

| Property | Value |
|----------|-------|
| **Internal ID** | `debuff` |
| **Element** | Dark |
| **Code** | `LSLSS` |
| **Mana Cost** | 45 |
| **Cooldown** | 25s |
| **Cast Time** | 1.5s |
| **Max Mastery** | 100 |
| **Base Duration** | 20s |
| **Target Range** | 24 |

Applies your configured debuffs to a target you are looking at.

**Options:**

| Option | Values |
|--------|--------|
| Duration | Short (10s, -10 mana) / Normal (20s) / Extended (40s, +15 mana) |
| Debuff Pool | Configure up to 3 debuff slots from: -15% Strength, -25% Strength, -20% Speed, -35% Speed, -15% Armour, -25% Armour, -20% Mana Regen, -20% Magic Power, -15% Cast Speed, -10 Elemental Affinity |

### Detect

| Property | Value |
|----------|-------|
| **Internal ID** | `detect` |
| **Element** | None |
| **Code** | `LSLRS` |
| **Mana Cost** | 75 |
| **Cooldown** | 15s |
| **Cast Time** | 1.5s |
| **Max Mastery** | 200 |
| **Detect Duration** | 7.5s |

Uses magic power to search the surroundings. Detection range scales with circle level (10 at Circle 2, up to 65 at Circle 9).

**Options:**

| Option | Values |
|--------|--------|
| Scan Range | Focused (0.75x) / Normal (1.0x) / Wide (1.5x) |
| Glow Duration | Brief (10s, -5 mana) / Standard (15s) / Lingering (25s, +10 mana) |

### Earth Spike

| Property | Value |
|----------|-------|
| **Internal ID** | `earth_spike` |
| **Element** | Earth |
| **Code** | `RLRSR` |
| **Mana Cost** | 45 |
| **Cooldown** | 10s |
| **Cast Time** | 1.25s |
| **Max Mastery** | 200 |
| **Power** | 5 |
| **Self-Destruct Ticks** | 100 (5s) |

Creates a spike of condensed rock, launching enemies up and dealing damage.

**Options:**

| Option | Values |
|--------|--------|
| Reach | Close (12) / Normal (20) / Far (28) |
| Height | Low (0.75x) / Standard (1.0x) / High (1.3x) |
| Self-Destruct | No Undo / Self-Destruct |

### Fire Blast

| Property | Value |
|----------|-------|
| **Internal ID** | `fire_blast` |
| **Element** | Fire |
| **Code** | `RRLSR` |
| **Mana Cost** | 75 |
| **Cooldown** | 7.5s |
| **Cast Time** | 1.5s |
| **Max Mastery** | 150 |
| **Power** | 5 |

A large ball of fire that can be shot at an enemy and ignites their surroundings.

**Options:**

| Option | Values |
|--------|--------|
| Speed | Heavy (0.35) / Normal (0.5) / Fast (0.75) |
| Fire Spread | Contained (1.5) / Normal (3.0) / Wildfire (4.5) |

### Lesser Heal

| Property | Value |
|----------|-------|
| **Internal ID** | `lesser_heal` |
| **Element** | Light |
| **Code** | `LRRSS` |
| **Mana Cost** | 75 |
| **Cooldown** | 20s |
| **Cast Time** | 1.5s |
| **Max Mastery** | 150 |
| **Base Heal** | 2 |
| **Max Heal** | 5 |

Heal yourself (sneak) or any target player.

**Options:**

| Option | Values |
|--------|--------|
| Potency | Minor (0.6x) / Normal (1.0x) / Greater (1.5x, +15 mana) |
| Range | Short (8) / Normal (20) / Long (35, +10 mana) |

### Stealth

| Property | Value |
|----------|-------|
| **Internal ID** | `stealth` |
| **Element** | None |
| **Code** | `SSLRS` |
| **Mana Cost** | 75 |
| **Cooldown** | 0s |
| **Cast Time** | 1.5s |
| **Max Mastery** | 200 |
| **Cost Over Time** | 5 mana/s (Circle 2), scaling up to 65 mana/s (Circle 9) |

Uses magic power to hide the player, costing mana every second. Mana cost varies with circle level.

**Options:**

| Option | Values |
|--------|--------|
| Armor Visibility | Armor Shown / Armor Hidden (requires 100 Stealth mastery) |

### Swift

| Property | Value |
|----------|-------|
| **Internal ID** | `swift` |
| **Element** | Air |
| **Code** | `RLLRS` |
| **Mana Cost** | 35 |
| **Cooldown** | 5s |
| **Cast Time** | 0.25s |
| **Max Mastery** | 500 |
| **Dash Strength** | 1.5 |

Generates a gust of air behind the caster, propelling you forward.

**Options:**

| Option | Values |
|--------|--------|
| Dash Style | Controlled (0.75) / Balanced (1.0) / Burst (1.35) |

### Water Pulse

| Property | Value |
|----------|-------|
| **Internal ID** | `water_pulse` |
| **Element** | Water |
| **Code** | `RSLLR` |
| **Mana Cost** | 50 |
| **Cooldown** | 8s |
| **Cast Time** | 1s |
| **Max Mastery** | 125 |
| **Power** | 1.5 |

A wave of water that knocks back enemies and extinguishes fire and lava.

**Options:**

| Option | Values |
|--------|--------|
| Radius | Compact (6) / Normal (10) / Tidal (14) |
| Speed | Slow (0.35) / Standard (0.5) / Fast (0.75) |

### Wind Vortex

| Property | Value |
|----------|-------|
| **Internal ID** | `wind_vortex` |
| **Element** | Air |
| **Code** | `SRLRS` |
| **Mana Cost** | 30 |
| **Cooldown** | 8s |
| **Cast Time** | 1s |
| **Max Mastery** | 100 |
| **Power** | 0.5 |
| **Duration** | 5s |
| **Radius** | 8 |
| **Pull Strength** | 0.4 |

Create a powerful vortex that pulls enemies toward you. Enemies caught in the vortex take damage and are left vulnerable.

**Options:**

| Option | Values |
|--------|--------|
| Pull Strength | Gentle (0.3, -10 mana) / Normal (0.4) / Strong (0.6, +15 mana) |
| Radius | Small (5, -10 mana) / Normal (8) / Large (12, +20 mana) |
| Duration | Brief (3s, -15 mana) / Normal (5s) / Extended (8s, +20 mana) |

---

## Circle 3

### Barrier

| Property | Value |
|----------|-------|
| **Internal ID** | `barrier` |
| **Element** | None |
| **Code** | `RRRSL` |
| **Mana Cost** | 100 |
| **Cooldown** | 30s |
| **Cast Time** | 1.75s |
| **Max Mastery** | 150 |
| **Hitpoints** | 20 |
| **Radius** | 3 |
| **Duration** | 60s |

Creates a shield of mana to block incoming attacks.

**Options:**

| Option | Values |
|--------|--------|
| Size | Compact (2) / Normal (3) / Wide (4) |
| Duration | Brief (30s, -10 mana) / Standard (60s) / Enduring (90s, +15 mana) |
| Hitpoints | Fragile (14, -5 mana) / Standard (20) / Reinforced (28, +10 mana) |
| Follow Player | Stationary / Mobile (requires max Barrier mastery) |

### Dark Tendrils

| Property | Value |
|----------|-------|
| **Internal ID** | `dark_tendrils` |
| **Element** | Dark |
| **Code** | `RLRLS` |
| **Mana Cost** | 50 |
| **Cooldown** | 15s |
| **Cast Time** | 1.5s |
| **Max Mastery** | 200 |
| **Power** | 4 |
| **Tendril Duration** | 30s |
| **Tendril Speed** | 0.3 |
| **Lock-on Speed** | 0.8 |
| **Lock-on Range** | 10 |
| **Effect Duration** | 5s |

Summon tendrils of dark mana that hunt nearby targets and inflict debilitating effects.

**Options:**

| Option | Values |
|--------|--------|
| Speed | Slow Hunt (0.2) / Normal Hunt (0.3) / Rapid Hunt (0.5, +10 mana) |
| Duration | Short Life (15s, -15 mana) / Normal Life (30s) / Extended Life (60s, +25 mana) |
| Effects | Normal Debuffs (5s) / Strong Debuffs (10s, +20 mana) |
| Count | Single (1) / Double (2, +25 mana) / Triple (3, +40 mana) |

### Disguise

| Property | Value |
|----------|-------|
| **Internal ID** | `disguise` |
| **Element** | None |
| **Code** | `RRLRS` |
| **Mana Cost** | 105 |
| **Cooldown** | 60s |
| **Cast Time** | 2.5s |
| **Max Mastery** | 100 |

Uses mana to change the appearance of the player to another player.

**Options:**

| Option | Values |
|--------|--------|
| Target Scope | All Players / Nearby Players (24 blocks) |

### Fire Wall

| Property | Value |
|----------|-------|
| **Internal ID** | `fire_wall` |
| **Element** | Fire |
| **Code** | `SSSRR` |
| **Mana Cost** | 125 |
| **Cooldown** | 12.5s |
| **Cast Time** | 1.5s |
| **Max Mastery** | 100 |
| **Power** | 3 |
| **Duration** | 12.5s |
| **Height** | 3 |
| **Length** | 25 |

Creates a wall of fire to block enemies and deal heavy damage.

**Options:**

| Option | Values |
|--------|--------|
| Fire Blocks | Alights Blocks / No Fire |
| Wall Curves | Curves / Doesn't Curve |
| Wall Length | Short (15) / Normal (25) / Long (35) |

### Geyser

| Property | Value |
|----------|-------|
| **Internal ID** | `geyser` |
| **Element** | Water |
| **Code** | `LSRLS` |
| **Mana Cost** | 40 |
| **Cooldown** | 6s |
| **Cast Time** | 0.8s |
| **Max Mastery** | 250 |
| **Power** | 2 |

Summons a column of water that erupts in front of the player, launching enemies and dealing damage.

**Options:**

| Option | Values |
|--------|--------|
| Height | Short (5) / Normal (10) / Tall (18, +10 mana) |
| Power | Weak (0.6) / Normal (1.0) / Strong (1.6, +12 mana) |
| Radius | Narrow (1.0) / Normal (2.5) / Wide (4.5, +8 mana) |

### Heal

| Property | Value |
|----------|-------|
| **Internal ID** | `heal` |
| **Element** | Light |
| **Code** | `RSRRS` |
| **Mana Cost** | 90 |
| **Cooldown** | 45s |
| **Cast Time** | 2s |
| **Max Mastery** | 200 |
| **Base Heal** | 4 |
| **Max Heal** | 9 |

Heal yourself (sneak) or any target. Powerful but long cooldown.

**Options:**

| Option | Values |
|--------|--------|
| Potency | Minor (0.6x) / Normal (1.0x) / Greater (1.5x, +15 mana) |
| Range | Short (8) / Normal (20) / Long (35, +10 mana) |

### Tremor

| Property | Value |
|----------|-------|
| **Internal ID** | `tremor` |
| **Element** | Earth |
| **Code** | `SLLRS` |
| **Mana Cost** | 101 |
| **Cooldown** | 25s |
| **Cast Time** | 1.5s |
| **Max Mastery** | 250 |
| **Power** | 4.5 |

Sends a shockwave through the ground, launching enemies up and dealing damage.

**Options:**

| Option | Values |
|--------|--------|
| Width | Narrow (0.75x) / Normal (1.0x) / Wide (1.4x) |
| Length | Short (7) / Standard (11) / Long (15) |

---

## Circle 4

### Blink

| Property | Value |
|----------|-------|
| **Internal ID** | `blink` |
| **Element** | None |
| **Code** | `SSRRS` |
| **Mana Cost** | 40 |
| **Cooldown** | 8s |
| **Cast Time** | 0.5s |
| **Max Mastery** | 100 |
| **Base Distance** | 12 |

Teleports you a short distance in the direction you are facing.

**Options:**

| Option | Values |
|--------|--------|
| Teleport Distance | Short (8) / Medium (12) / Long (16) |

### Earthen Wall

| Property | Value |
|----------|-------|
| **Internal ID** | `earthen_wall` |
| **Element** | Earth |
| **Code** | `LLRSR` |
| **Mana Cost** | 70 |
| **Cooldown** | 15s |
| **Cast Time** | 2s |
| **Max Mastery** | 200 |
| **Power** | 3 |
| **Duration** | 10s |
| **Height** | 6 |
| **Length** | 20 |
| **Self-Destruct Ticks** | 100 (5s) |

Raises a wall of earth to block and damage enemies.

**Options:**

| Option | Values |
|--------|--------|
| Wall Height | Low (5) / Medium (6) / High (7) |
| Wall Length | Short (15) / Medium (20) / Long (25) |
| Self-Destruct | No Undo / Self-Destruct |

### Flaming Volley

| Property | Value |
|----------|-------|
| **Internal ID** | `flaming_volley` |
| **Element** | Fire |
| **Code** | `RLRRR` |
| **Mana Cost** | 60 |
| **Cooldown** | 10s |
| **Cast Time** | 1.5s |
| **Max Mastery** | 200 |
| **Power** | 3 |
| **Arrow Speed** | 0.8 |
| **Arrow Range** | 50 |
| **Arrow Spread** | 45 degrees |

Fires a volley of flaming arrows that ignite enemies on impact.

**Options:**

| Option | Values |
|--------|--------|
| Arrow Count | 3 Arrows / 5 Arrows / 7 Arrows |
| Fire Blocks | Disabled / Enabled |

### Light Buff

| Property | Value |
|----------|-------|
| **Internal ID** | `light_buff` |
| **Element** | Light |
| **Code** | `RRRLS` |
| **Mana Cost** | 50 |
| **Cooldown** | 20s |
| **Cast Time** | 1.5s |
| **Max Mastery** | 200 |
| **Buff Radius** | 8 |
| **Base Duration** | 15s |

Blesses nearby allies with a short burst of power. AoE buff.

**Options:**

| Option | Values |
|--------|--------|
| Duration | Short (8s) / Normal (15s) / Extended (30s) |
| Buff Radius | Close (5) / Standard (8) / Far (12) |

### Summon Zombies

| Property | Value |
|----------|-------|
| **Internal ID** | `summon_zombies` |
| **Element** | Dark |
| **Code** | `SRSRS` |
| **Mana Cost** | 90 |
| **Cooldown** | 30s |
| **Cast Time** | 2.5s |
| **Max Mastery** | 150 |
| **Zombie Power** | 2 |
| **Zombie Duration** | 30s |
| **Summon Range** | 5 |

Summons zombies from the ground to attack your enemies.

**Options:**

| Option | Values |
|--------|--------|
| Zombie Count | Two (2) / Three (3) / Four (4) |

### Whirlpool

| Property | Value |
|----------|-------|
| **Internal ID** | `whirlpool` |
| **Element** | Water |
| **Code** | `RLLSR` |
| **Mana Cost** | 55 |
| **Cooldown** | 25s |
| **Cast Time** | 1.5s |
| **Max Mastery** | 200 |
| **Power** | 3 |
| **Radius** | 5 |
| **Duration** | 8s |
| **Damage/Tick** | 1.0 |
| **Pull Strength** | 0.4 |

Summons a whirlpool at the target location that pulls enemies in and damages them near the center.

**Options:**

| Option | Values |
|--------|--------|
| Radius | Small (4) / Medium (5) / Large (7) |
| Duration | Brief (5s) / Standard (8s) / Prolonged (12s) |
| Damage/Tick | Low (0.5) / Medium (1.0) / High (1.5) |
| Pull Strength | Gentle (0.3) / Strong (0.5) / Violent (0.7) |

### Wind Barrier

| Property | Value |
|----------|-------|
| **Internal ID** | `wind_barrier` |
| **Element** | Air |
| **Code** | `RRSSR` |
| **Mana Cost** | 80 |
| **Cooldown** | 25s |
| **Cast Time** | 2s |
| **Max Mastery** | 150 |
| **Hitpoints** | 30 |
| **Radius** | 3 |
| **Duration** | 30s |

Creates a barrier of wind that deflects incoming projectiles.

**Options:**

| Option | Values |
|--------|--------|
| Barrier Size | Small (3) / Medium (4) / Large (5) |
| Barrier Duration | Short (15s) / Medium (30s) / Long (45s) |
| Follow Player | Stationary / Mobile (requires max Wind Barrier mastery) |

---

## Circle 5

> **Note:** All Circle 5 spells have a **wind-up phase** before the spell activates. The caster must remain in range during this phase.

### Meteor Shower

| Property | Value |
|----------|-------|
| **Internal ID** | `meteor_shower` |
| **Element** | Fire |
| **Code** | `SSRLL` |
| **Mana Cost** | 100 |
| **Cooldown** | 30s |
| **Cast Time** | 1.5s |
| **Max Mastery** | 100 |
| **Power** | 8 |
| **Wind-Up Duration** | 2s |

Calls down a rain of fiery meteors from the sky, devastating a large area.

**Options:**

| Option | Values |
|--------|--------|
| Radius | Tight (4) / Normal (6) / Wide (8) |

### Tsunami

| Property | Value |
|----------|-------|
| **Internal ID** | `tsunami` |
| **Element** | Water |
| **Code** | `LLRSS` |
| **Mana Cost** | 90 |
| **Cooldown** | 25s |
| **Cast Time** | 1.5s |
| **Max Mastery** | 100 |
| **Power** | 7 |
| **Wind-Up Duration** | 2s |

Summons a massive wave that surges forward, placing water blocks and crushing everything in its path.

**Options:**

| Option | Values |
|--------|--------|
| Range | Short (12) / Normal (18) / Long (24) |

### Fissure

| Property | Value |
|----------|-------|
| **Internal ID** | `earthsplitter` |
| **Element** | Earth |
| **Code** | `SRRLL` |
| **Mana Cost** | 105 |
| **Cooldown** | 28s |
| **Cast Time** | 1.5s |
| **Max Mastery** | 100 |
| **Power** | 9 |
| **Wind-Up Duration** | 2s |

Cracks the earth open with a widening fissure that travels forward, launching enemies into the air.

**Options:**

| Option | Values |
|--------|--------|
| Range | Short (10) / Normal (15) / Long (20) |

### Tornado

| Property | Value |
|----------|-------|
| **Internal ID** | `tornado` |
| **Element** | Air |
| **Code** | `RRSRR` |
| **Mana Cost** | 110 |
| **Cooldown** | 35s |
| **Cast Time** | 1.5s |
| **Max Mastery** | 100 |
| **Radius** | 6 |
| **Duration** | 5s |
| **Damage/Tick** | 2.0 |
| **Pull Strength** | 0.5 |
| **Speed** | 0.4 |
| **Wind-Up Duration** | 2s |

Creates a violent vortex that pulls in and tears apart nearby enemies.

**Options:**

| Option | Values |
|--------|--------|
| Radius | Small (4) / Normal (6) / Large (8) |

### Radiance

| Property | Value |
|----------|-------|
| **Internal ID** | `radiance` |
| **Element** | Light |
| **Code** | `LRLRS` |
| **Mana Cost** | 95 |
| **Cooldown** | 30s |
| **Cast Time** | 1.5s |
| **Max Mastery** | 100 |
| **Heal Amount** | 8 |
| **Radius** | 8 |
| **Duration** | 5s |
| **Wind-Up Duration** | 3s |

A burst of holy light that heals allies and sears undead creatures (zombies, skeletons, phantoms, withers, etc.).

**Options:**

| Option | Values |
|--------|--------|
| Radius | Small (6) / Normal (8) / Large (10) |

### Shadow Realm

| Property | Value |
|----------|-------|
| **Internal ID** | `shadow_realm` |
| **Element** | Dark |
| **Code** | `SLLSR` |
| **Mana Cost** | 115 |
| **Cooldown** | 35s |
| **Cast Time** | 1.5s |
| **Max Mastery** | 100 |
| **Radius** | 10 |
| **Duration** | 5s |
| **Damage/Tick** | 3.0 |
| **Wind-Up Duration** | 2s |

Envelops an area in pure darkness, corrupting all who enter with BLINDNESS, SLOW, and WEAKNESS debuffs.

**Options:**

| Option | Values |
|--------|--------|
| Radius | Small (5) / Normal (7) / Large (9) |

---

## Spell Codes

Codes are entered by performing the listed actions in order:

| Spell | Code | Sequence |
|-------|------|----------|
| Magic Missile | `RRRRR` | Right, Right, Right, Right, Right |
| Air Burst | `RRLLS` | Right, Right, Left, Left, Swap |
| Earth Throw | `SSRRR` | Swap, Swap, Right, Right, Right |
| Fireball | `LLLLL` | Left, Left, Left, Left, Left |
| Water Sphere | `RRSLL` | Right, Right, Swap, Left, Left |
| Air Blades | `RLSRS` | Right, Left, Swap, Right, Swap |
| Buff | `SRLSS` | Swap, Right, Left, Swap, Swap |
| Debuff | `LSLSS` | Left, Swap, Left, Swap, Swap |
| Detect | `LSLRS` | Left, Swap, Left, Right, Swap |
| Earth Spike | `RLRSR` | Right, Left, Right, Swap, Right |
| Fire Blast | `RRLSR` | Right, Right, Left, Swap, Right |
| Lesser Heal | `LRRSS` | Left, Right, Right, Swap, Swap |
| Stealth | `SSLRS` | Swap, Swap, Left, Right, Swap |
| Swift | `RLLRS` | Right, Left, Left, Right, Swap |
| Water Pulse | `RSLLR` | Right, Swap, Left, Left, Right |
| Wind Vortex | `SRLRS` | Swap, Right, Left, Right, Swap |
| Barrier | `RRRSL` | Right, Right, Right, Swap, Left |
| Dark Tendrils | `RLRLS` | Right, Left, Right, Left, Swap |
| Disguise | `RRLRS` | Right, Right, Left, Right, Swap |
| Fire Wall | `SSSRR` | Swap, Swap, Swap, Right, Right |
| Geyser | `LSRLS` | Left, Swap, Right, Left, Swap |
| Heal | `RSRRS` | Right, Swap, Right, Right, Swap |
| Tremor | `SLLRS` | Swap, Left, Left, Right, Swap |
| Blink | `SSRRS` | Swap, Swap, Right, Right, Swap |
| Earthen Wall | `LLRSR` | Left, Left, Right, Swap, Right |
| Flaming Volley | `RLRRR` | Right, Left, Right, Right, Right |
| Light Buff | `RRRLS` | Right, Right, Right, Left, Swap |
| Summon Zombies | `SRSRS` | Swap, Right, Swap, Right, Swap |
| Whirlpool | `RLLSR` | Right, Left, Left, Swap, Right |
| Wind Barrier | `RRSSR` | Right, Right, Swap, Swap, Right |
| Meteor Shower | `SSRLL` | Swap, Swap, Right, Left, Left |
| Tsunami | `LLRSS` | Left, Left, Right, Swap, Swap |
| Fissure | `SRRLL` | Swap, Right, Right, Left, Left |
| Tornado | `RRSRR` | Right, Right, Swap, Right, Right |
| Radiance | `LRLRS` | Left, Right, Left, Right, Swap |
| Shadow Realm | `SLLSR` | Swap, Left, Left, Swap, Right |

> **Legend:** R = Right Click, L = Left Click, S = Hand Swap

---

## Notes

- **Fissure** is internally named `earthsplitter` but displays as "Fissure" in-game.
- **Circle 5 spells** have wind-up durations: 2 seconds for Meteor Shower, Tsunami, Fissure, Tornado, and Shadow Realm; 3 seconds for Radiance.
- **Stealth** has no cooldown but drains mana continuously while active. The mana drain rate increases with circle level.
- **Buff** and **Debuff** use a pooled-slot system where you configure up to 3 effects from a pool of available options.
- **Barrier** and **Wind Barrier** can be set to follow the player (Mobile) with enough mastery.
- **Earth Spike** and **Earthen Wall** have optional self-destruct that restores blocks after a set time.
- **Detect** range scales automatically with circle level (10 blocks at Circle 2, up to 65 blocks at Circle 9).

---

## Spell Options

Spell options are configured via the `/spells` menu. Each spell may have one or more options that change its behavior. Options are per-player and saved to your profile.

Some options have **requirements** (e.g., minimum circle level or mastery) and are marked with a lock icon until the requirement is met.
