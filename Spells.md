# Spells

Alkatraz features **30 spells** across **7 elements**. Each spell has configurable options that can be adjusted from the Spell Menu (`/spells`).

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

### Magic Missile
| Property | Value |
|----------|-------|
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
| **Element** | Air |
| **Code** | `RRLLS` |
| **Mana Cost** | 15 |
| **Cooldown** | 3s |
| **Cast Time** | 0.5s |
| **Max Mastery** | 100 |
| **Power** | 1.5 |

A burst of air that launches enemies backward.

**Options:**
| Option | Values |
|--------|--------|
| Blast Size | Small (0.75) / Normal (1.0) / Large (1.3) |
| Range | Extra Low (5) / Low (7.5) / Normal (10) / Extended (12.5) |

### Earth Throw
| Property | Value |
|----------|-------|
| **Element** | Earth |
| **Code** | `SSRRR` |
| **Mana Cost** | 15 |
| **Cooldown** | 4s |
| **Cast Time** | 0.75s |
| **Max Mastery** | 100 |
| **Power** | 4 |

Throws a chunk of earth forward. Launches enemies upward on landing.

**Options:**
| Option | Values |
|--------|--------|
| Throw Force | Lob (0.7) / Normal (1.0) / Hurl (1.35) |
| Impact Radius | Tight (2) / Standard (3) / Wide (4) |

### Fireball
| Property | Value |
|----------|-------|
| **Element** | Fire |
| **Code** | `LLLLL` |
| **Mana Cost** | 15 |
| **Cooldown** | 3s |
| **Cast Time** | 0.5s |
| **Max Mastery** | 100 |
| **Power** | 2 |

A small ball of fire shot at an enemy.

**Options:**
| Option | Values |
|--------|--------|
| Speed | Slow (0.3) / Normal (0.5) / Fast (0.8) / Blazing (1.2) |
| Breaks Blocks | Breaks Blocks / Blocks Protected |
| Size | Small (1.0) / Normal (1.5) / Large (2.0) |

### Water Sphere
| Property | Value |
|----------|-------|
| **Element** | Water |
| **Code** | `RRSLL` |
| **Mana Cost** | 15 |
| **Cooldown** | 5s |
| **Cast Time** | 0.5s |
| **Max Mastery** | 100 |
| **Power** | 2 |

A small ball of water propelled in a direction. Splashes on impact.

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
| **Element** | Air |
| **Code** | `RLSRS` |
| **Mana Cost** | 40 |
| **Cooldown** | 6s |
| **Cast Time** | 0.8s |
| **Max Mastery** | 100 |
| **Power** | 4.5 |
| **Blade Speed** | 1.2 |
| **Blade Range** | 24 |
| **Blade Spread** | 30° |

Arm yourself with blades of wind, releasing a fan of cutting air toward your foes.

**Options:**
| Option | Values |
|--------|--------|
| Blade Count | Single (1) / Tri-Blade (3) / Five Blades (5) |
| Size | Small (0.4) / Normal (0.6) / Large (0.8) |

### Buff
| Property | Value |
|----------|-------|
| **Element** | Light |
| **Code** | `SRLSS` |
| **Mana Cost** | 40 |
| **Cooldown** | 30s |
| **Cast Time** | 1.5s |
| **Max Mastery** | 100 |
| **Base Duration** | 30s |
| **Target Range** | 20 |

Applies your configured buffs for a set duration.

**Options:**
| Option | Values |
|--------|--------|
| Duration | Short (15s) / Normal (30s) / Extended (60s) |
| Buff Slots | 3 slots — assign from: Strength (+15%/+25%), Speed (+20%/+35%), Defence (+15%/+25%), Mana Regen (+20%), Magic Power (+20%), Cast Speed (+15%), Affinity (+10) |

### Debuff
| Property | Value |
|----------|-------|
| **Element** | Dark |
| **Code** | `LSLSS` |
| **Mana Cost** | 45 |
| **Cooldown** | 25s |
| **Cast Time** | 1.5s |
| **Max Mastery** | 100 |
| **Base Duration** | 20s |
| **Target Range** | 24 |

Applies your configured debuffs to a target you're looking at.

**Options:**
| Option | Values |
|--------|--------|
| Duration | Short (10s) / Normal (20s) / Extended (40s) |
| Debuff Slots | 3 slots — assign from: Weakness (-15%/-25%), Slow (-20%/-35%), Vulnerability (-15%/-25%), Mana Suppression (-20%), Magic Suppression (-20%), Cast Slow (-15%), Affinity Drain (-10) |

### Detect
| Property | Value |
|----------|-------|
| **Element** | None |
| **Code** | `LSLRS` |
| **Mana Cost** | 75 |
| **Cooldown** | 15s |
| **Cast Time** | 1.5s |
| **Max Mastery** | 200 |
| **Detect Duration** | 7.5s |

Uses magic power to search the surroundings. Detection range scales with circle level.

**Options:**
| Option | Values |
|--------|--------|
| Scan Range | Focused (0.75x) / Normal (1.0x) / Wide (1.5x) |
| Glow Duration | Brief (10s) / Standard (15s) / Lingering (25s) |

### Fire Blast
| Property | Value |
|----------|-------|
| **Element** | Fire |
| **Code** | `RRLSR` |
| **Mana Cost** | 75 |
| **Cooldown** | 7.5s |
| **Cast Time** | 1.5s |
| **Max Mastery** | 150 |
| **Power** | 5 |

A large ball of fire shot at an enemy that ignites the surroundings.

**Options:**
| Option | Values |
|--------|--------|
| Speed | Heavy (0.35) / Normal (0.5) / Fast (0.75) |
| Fire Spread | Contained (1.5) / Normal (3.0) / Wildfire (4.5) |

### Lesser Heal
| Property | Value |
|----------|-------|
| **Element** | Light |
| **Code** | `LRRSS` |
| **Mana Cost** | 75 |
| **Cooldown** | 20s |
| **Cast Time** | 1.5s |
| **Max Mastery** | 150 |
| **Base Heal** | 2 |
| **Max Heal** | 5 |

Heal yourself (sneak) or any target.

**Options:**
| Option | Values |
|--------|--------|
| Potency | Minor (0.6x) / Normal (1.0x) / Greater (1.5x) |
| Range | Short (8) / Normal (20) / Long (35) |

### Stealth
| Property | Value |
|----------|-------|
| **Element** | None |
| **Code** | `SSLRS` |
| **Mana Cost** | 75 |
| **Cooldown** | 0s |
| **Cast Time** | 1.5s |
| **Max Mastery** | 200 |

Hide yourself, costing mana every second. Cast again to deactivate.

**Options:**
| Option | Values |
|--------|--------|
| Armor Visibility | Armor Shown / Armor Hidden |

### Swift
| Property | Value |
|----------|-------|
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

Create a powerful vortex that pulls enemies toward you.

**Options:**
| Option | Values |
|--------|--------|
| Pull Strength | Gentle (0.3) / Normal (0.4) / Strong (0.6) |
| Radius | Small (5) / Normal (8) / Large (12) |
| Duration | Brief (3s) / Normal (5s) / Extended (8s) |

### Earth Spike
| Property | Value |
|----------|-------|
| **Element** | Earth |
| **Code** | `RLRSR` |
| **Mana Cost** | 45 |
| **Cooldown** | 10s |
| **Cast Time** | 1.25s |
| **Max Mastery** | 200 |
| **Power** | 5 |

Creates a spike of condensed rock, launching enemies up and dealing damage.

**Options:**
| Option | Values |
|--------|--------|
| Reach | Close (12) / Normal (20) / Far (28) |
| Height | Low (0.75x) / Standard (1.0x) / High (1.3x) |

---

## Circle 3

### Barrier
| Property | Value |
|----------|-------|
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
| Duration | Brief (30s) / Standard (60s) / Enduring (90s) |
| Hitpoints | Fragile (14) / Standard (20) / Reinforced (28) |

### Dark Tendrils
| Property | Value |
|----------|-------|
| **Element** | Dark |
| **Code** | `RLRLS` |
| **Mana Cost** | 50 |
| **Cooldown** | 15s |
| **Cast Time** | 1.5s |
| **Max Mastery** | 200 |
| **Power** | 4 |
| **Tendril Duration** | 30s |
| **Tendril Speed** | 0.3 |
| **Lock-on Range** | 10 |
| **Effect Duration** | 5s |

Summon tendrils of dark mana that hunt nearby targets and inflict debilitating effects.

**Options:**
| Option | Values |
|--------|--------|
| Speed | Slow (0.2) / Normal (0.3) / Fast (0.5) |
| Duration | Short (15s) / Normal (30s) / Extended (60s) |
| Effects | Normal (5s) / Strong (10s) |
| Count | Single (1) / Double (2) / Triple (3) |

### Disguise
| Property | Value |
|----------|-------|
| **Element** | None |
| **Code** | `RRLRS` |
| **Mana Cost** | 105 |
| **Cooldown** | 60s |
| **Cast Time** | 2.5s |
| **Max Mastery** | 100 |

Uses mana to change your appearance to another player.

**Options:**
| Option | Values |
|--------|--------|
| Target Scope | All Players / Nearby Players (24 blocks) |

### Fire Wall
| Property | Value |
|----------|-------|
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
| Height | Short (5) / Normal (10) / Tall (18) |
| Power | Weak (0.6) / Normal (1.0) / Strong (1.6) |
| Radius | Narrow (1.0) / Normal (2.5) / Wide (4.5) |

### Heal
| Property | Value |
|----------|-------|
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
| Potency | Minor (0.6x) / Normal (1.0x) / Greater (1.5x) |
| Range | Short (8) / Normal (20) / Long (35) |

### Tremor
| Property | Value |
|----------|-------|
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
| **Element** | None |
| **Code** | `RRRSL` |
| **Mana Cost** | 40 |
| **Cooldown** | 8s |
| **Cast Time** | 0.5s |
| **Max Mastery** | 100 |
| **Base Distance** | 12 |

Teleports you a short distance in the direction you're facing.

**Options:**
| Option | Values |
|--------|--------|
| Teleport Distance | Short (8) / Medium (12) / Long (16^) |

^ Requires Circle Level 3.

### Earthen Wall
| Property | Value |
|----------|-------|
| **Element** | Earth |
| **Code** | `SSSRR` |
| **Mana Cost** | 70 |
| **Cooldown** | 15s |
| **Cast Time** | 2s |
| **Max Mastery** | 200 |
| **Power** | 3 |
| **Duration** | 10s |

Raises a wall of earth to block and damage enemies.

**Options:**
| Option | Values |
|--------|--------|
| Wall Height | Low (3) / Medium (4) / High (5^) |
| Wall Length | Short (15) / Medium (20) / Long (25^) |

^ Requires Circle Level 4.

### Flaming Volley
| Property | Value |
|----------|-------|
| **Element** | Fire |
| **Code** | `RLRRR` |
| **Mana Cost** | 60 |
| **Cooldown** | 10s |
| **Cast Time** | 1.5s |
| **Max Mastery** | 200 |
| **Power** | 3 |
| **Arrow Speed** | 0.8 |
| **Arrow Range** | 30 |
| **Arrow Spread** | 20° |

Fires a volley of flaming arrows that ignite enemies on impact.

**Options:**
| Option | Values |
|--------|--------|
| Arrow Count | 3 Arrows / 5 Arrows / 7 Arrows^ |
| Fire Blocks | Disabled / Enabled |

^ Requires Circle Level 5.

### Light Buff
| Property | Value |
|----------|-------|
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
| Duration | Short (8s) / Normal (15s) / Extended (30s^) |
| Buff Radius | Close (5) / Standard (8) / Far (12^) |

^ Requires Circle Level 5.

### Summon Zombies
| Property | Value |
|----------|-------|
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
| Zombie Count | Two (2) / Three (3) / Four (4^) |

^ Requires Circle Level 5.

### Whirlpool
| Property | Value |
|----------|-------|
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
| Radius | Small (4) / Medium (5) / Large (7^) |
| Duration | Brief (5s) / Standard (8s) / Prolonged (12s^) |
| Damage/Tick | Low (0.5) / Medium (1.0) / High (1.5^) |
| Pull Strength | Gentle (0.3) / Strong (0.5) / Violent (0.7^) |

^ Requires Circle Level 5.

### Wind Barrier
| Property | Value |
|----------|-------|
| **Element** | Air |
| **Code** | `RRSSR` |
| **Mana Cost** | 80 |
| **Cooldown** | 25s |
| **Cast Time** | 2s |
| **Max Mastery** | 150 |
| **Hitpoints** | 30 |
| **Radius** | 3 |
| **Duration** | 30s |

Creates a barrier of wind that deflects incoming projectiles and blocks spells. Size and duration are configurable.

**Options:**
| Option | Values |
|--------|--------|
| Barrier Size | Small (3) / Medium (4) / Large (5^) |
| Barrier Duration | Short (15s) / Medium (30s) / Long (45s^) |

^ Requires Circle Level 5.

---

## Spell Options

Many spells have **configurable options** that can be changed from the Spell Menu:

1. Open `/spells`
2. Click a discovered spell
3. Configure options like speed, size, count, and more

Options are per-player and persist across sessions. Some higher-tier options require a minimum Circle Level to use.
