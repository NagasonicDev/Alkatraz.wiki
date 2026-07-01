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

A short burst of mana that deals small damage to enemies. Your first and most reliable spell.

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

A burst of air that launches enemies backward. Does no damage but excellent for crowd control.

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
| **Options** | Speed, Block Breaking, Size |

A small ball of fire shot at an enemy. The classic fire spell with configurable speed, size, and block-breaking.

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

Applies your configured buffs for a set duration. Sneak to buff another player.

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

Uses magic power to search the surroundings. Detection range scales with circle level (10-65 blocks).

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

Heal yourself (sneak) or any target. A lighter version of Heal.

### Stealth
| Property | Value |
|----------|-------|
| **Element** | None |
| **Code** | `SSLRS` |
| **Mana Cost** | 75 |
| **Cooldown** | 0s |
| **Cast Time** | 1.5s |
| **Max Mastery** | 200 |
| **Options** | Armor Visibility |

Hide yourself, costing mana every second. Mana cost scales with circle level. Cast again to deactivate.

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

Generates a gust of air behind the caster, propelling you forward. Great for mobility.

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

Create a powerful vortex that pulls enemies toward you. Enemies caught take damage and are left vulnerable.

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

Creates a shield of mana to block incoming attacks. Useful for defense.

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
| **Options** | Teleport Distance (Short/Medium/Long) |

Teleports you a short distance in the direction you're facing. Configurable distance via options.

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
| **Options** | Wall Height, Wall Length |

Raises a wall of earth to block and damage enemies. Height and length are configurable.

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
| **Options** | Arrow Count, Block Ignition |

Fires a volley of flaming arrows that ignite enemies on impact. Choose 3, 5, or 7 arrows.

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
| **Options** | Zombie Count (2/3/4) |

Summons zombies from the ground to attack your enemies. Configurable count.

### Water Ball
| Property | Value |
|----------|-------|
| **Element** | Water |
| **Code** | `RRSRR` |
| **Mana Cost** | 65 |
| **Cooldown** | 12s |
| **Cast Time** | 1.5s |
| **Max Mastery** | 200 |
| **Power** | 4 |
| **Explosion Radius** | 4 |
| **Detonation Delay** | 3s |
| **Options** | Explosion Size |

Creates a sphere of water that detonates to push and damage enemies. Configurable explosion size.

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
| **Options** | Barrier Size, Barrier Duration |

Creates a barrier of wind that deflects incoming projectiles. Size and duration are configurable.

---

## Spell Options

Many spells have **configurable options** that can be changed from the Spell Menu:

1. Open `/spells`
2. Click a discovered spell
3. Configure options like speed, size, count, and more

Options are per-player and persist across sessions.
