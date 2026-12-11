# Magic Mobs

Alkatraz adds elemental affinities and resistances to vanilla mobs, making some enemies naturally stronger or weaker against certain spell types. Some mobs can also cast spells.

---

## How It Works

Each mob has:

- **Affinity** (per element) -- scales the damage of spells the mob casts. It does not affect melee attacks, and it has no effect on vanilla mobs because they never cast spells.
- **Resistance** (per element) -- how much incoming spell damage is reduced
- **Spells** -- the spells a mob can cast. Only Alkatraz's magic mobs actually cast; a vanilla mob may have a spell list in its config, but it has no AI brain to use it.

The damage formula applies to mobs too:

```
Final Damage = Base Damage x (1 + (Caster Affinity - Target Resistance) / 100)
```

Affinity and resistance are each clamped to the range 0-215 (the circle-9 budget) when spell damage is calculated, so negative values count as 0 in the formula -- a negative resistance does **not** make a mob take extra damage, and if the target's resistance exceeds the caster's affinity by 100 or more, that element deals no damage at all. Light spells get an extra multiplier on top: x2.0 against undead targets, and up to x2.5 against non-undead targets invested in Dark (scaled by how much the target's Dark affinity exceeds its Light affinity, capped at a 150 gap). Spell damage against boss entities (Ender Dragon, Wither) is further scaled by `combat.boss_damage_multiplier` in `config.yml` (default x0.6).

**Player-strength scaling.** When a mob spawns, its affinity and resistance grow by a fraction of the strongest nearby player's matching stat, per element: it gains 25% of the highest Fire Affinity of any player inside a box extending 50 blocks on each axis from the spawn point as extra Fire Affinity, and so on for every element (negative player stats never count). For example, a Blaze spawning near a player with 200 Fire Resistance ends up with 150 Fire Resistance (100 base + 50), and a Zombie with 0 Fire Affinity spawning near a 200-Fire-Affinity player gains 50 Fire Affinity. This applies to vanilla and magic mobs alike, is fixed at spawn (it does not change as players come and go), and with no player nearby the values in this page apply unchanged. Tune it with `mobs.strength_scaling` in `config.yml`: `enabled` (true), `radius` (50), `affinity_factor` (0.25) and `resistance_factor` (0.25).

All mob stats are config-driven (`mobs/<entity>.yml`, `brains/<id>.yml`) and reload with `/alkatraz reload`; brains re-attach to tracked mobs live, while affinity/resistance changes apply to newly spawned mobs.

---

## Hostile Mobs

### Blaze

| Fire Aff | Fire Res | Water Aff | Water Res | Earth Aff | Earth Res | Air Aff | Air Res | Light Aff | Light Res | Dark Aff | Dark Res | Magic Aff | Magic Res |
|----------|----------|-----------|-----------|-----------|-----------|---------|---------|-----------|-----------|----------|----------|-----------|-----------|
| 60 | 100 | 0 | -50 | 0 | 0 | 0 | 10 | 0 | 0 | 0 | 0 | 20 | 0 |

### Bogged

| Fire Aff | Fire Res | Water Aff | Water Res | Earth Aff | Earth Res | Air Aff | Air Res | Light Aff | Light Res | Dark Aff | Dark Res | Magic Aff | Magic Res |
|----------|----------|-----------|-----------|-----------|-----------|---------|---------|-----------|-----------|----------|----------|-----------|-----------|
| 0 | -25 | 20 | 15 | 10 | 5 | 0 | 0 | -50 | 0 | 0 | 50 | 10 | 20 |

### Breeze

| Fire Aff | Fire Res | Water Aff | Water Res | Earth Aff | Earth Res | Air Aff | Air Res | Light Aff | Light Res | Dark Aff | Dark Res | Magic Aff | Magic Res |
|----------|----------|-----------|-----------|-----------|-----------|---------|---------|-----------|-----------|----------|----------|-----------|-----------|
| 0 | 0 | -30 | 10 | 0 | -20 | 50 | 40 | 10 | 0 | 0 | 0 | 20 | 30 |

### Cave Spider

| Fire Aff | Fire Res | Water Aff | Water Res | Earth Aff | Earth Res | Air Aff | Air Res | Light Aff | Light Res | Dark Aff | Dark Res | Magic Aff | Magic Res |
|----------|----------|-----------|-----------|-----------|-----------|---------|---------|-----------|-----------|----------|----------|-----------|-----------|
| 0 | -20 | 0 | -15 | 30 | 20 | 0 | -10 | 0 | -20 | 0 | 10 | 10 | 30 |

### Creeper

| Fire Aff | Fire Res | Water Aff | Water Res | Earth Aff | Earth Res | Air Aff | Air Res | Light Aff | Light Res | Dark Aff | Dark Res | Magic Aff | Magic Res |
|----------|----------|-----------|-----------|-----------|-----------|---------|---------|-----------|-----------|----------|----------|-----------|-----------|
| 0 | -40 | 0 | 0 | 20 | 40 | 0 | 10 | 0 | -10 | 0 | 0 | 0 | 40 |

### Drowned

| Fire Aff | Fire Res | Water Aff | Water Res | Earth Aff | Earth Res | Air Aff | Air Res | Light Aff | Light Res | Dark Aff | Dark Res | Magic Aff | Magic Res |
|----------|----------|-----------|-----------|-----------|-----------|---------|---------|-----------|-----------|----------|----------|-----------|-----------|
| 0 | -50 | 30 | 50 | 10 | 10 | 0 | -20 | 0 | -50 | 0 | 50 | 0.1 | 40 |

### Enderman

| Fire Aff | Fire Res | Water Aff | Water Res | Earth Aff | Earth Res | Air Aff | Air Res | Light Aff | Light Res | Dark Aff | Dark Res | Magic Aff | Magic Res |
|----------|----------|-----------|-----------|-----------|-----------|---------|---------|-----------|-----------|----------|----------|-----------|-----------|
| 0 | 20 | 0 | -100 | 40 | 30 | 30 | 20 | 0 | -40 | 0 | 30 | 60 | 50 |

### Evoker

| Fire Aff | Fire Res | Water Aff | Water Res | Earth Aff | Earth Res | Air Aff | Air Res | Light Aff | Light Res | Dark Aff | Dark Res | Magic Aff | Magic Res |
|----------|----------|-----------|-----------|-----------|-----------|---------|---------|-----------|-----------|----------|----------|-----------|-----------|
| 20 | 15 | 10 | 20 | 30 | 40 | 20 | 30 | 0 | -30 | 0 | 40 | 90 | 95 |

### Ghast

| Fire Aff | Fire Res | Water Aff | Water Res | Earth Aff | Earth Res | Air Aff | Air Res | Light Aff | Light Res | Dark Aff | Dark Res | Magic Aff | Magic Res |
|----------|----------|-----------|-----------|-----------|-----------|---------|---------|-----------|-----------|----------|----------|-----------|-----------|
| 70 | 50 | 0 | -40 | 0 | -10 | 60 | 40 | 0 | 10 | 0 | 10 | 20 | 15 |

### Guardian

| Fire Aff | Fire Res | Water Aff | Water Res | Earth Aff | Earth Res | Air Aff | Air Res | Light Aff | Light Res | Dark Aff | Dark Res | Magic Aff | Magic Res |
|----------|----------|-----------|-----------|-----------|-----------|---------|---------|-----------|-----------|----------|----------|-----------|-----------|
| 0 | -30 | 50 | 40 | 10 | 15 | 0 | -15 | 0 | 15 | 0 | 5 | 40 | 20 |

### Hoglin

| Fire Aff | Fire Res | Water Aff | Water Res | Earth Aff | Earth Res | Air Aff | Air Res | Light Aff | Light Res | Dark Aff | Dark Res | Magic Aff | Magic Res |
|----------|----------|-----------|-----------|-----------|-----------|---------|---------|-----------|-----------|----------|----------|-----------|-----------|
| 0 | 25 | 0 | -20 | 30 | 20 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |

### Husk

| Fire Aff | Fire Res | Water Aff | Water Res | Earth Aff | Earth Res | Air Aff | Air Res | Light Aff | Light Res | Dark Aff | Dark Res | Magic Aff | Magic Res |
|----------|----------|-----------|-----------|-----------|-----------|---------|---------|-----------|-----------|----------|----------|-----------|-----------|
| 20 | 25 | 0 | -30 | 15 | 20 | 0 | -15 | -60 | 0 | 0 | 40 | 0 | 10 |

### Illusioner

| Fire Aff | Fire Res | Water Aff | Water Res | Earth Aff | Earth Res | Air Aff | Air Res | Light Aff | Light Res | Dark Aff | Dark Res | Magic Aff | Magic Res |
|----------|----------|-----------|-----------|-----------|-----------|---------|---------|-----------|-----------|----------|----------|-----------|-----------|
| 0 | 0 | 0 | 0 | 0 | 5 | 10 | 10 | -20 | -10 | 30 | 30 | 30 | 40 |

### Magma Cube

| Fire Aff | Fire Res | Water Aff | Water Res | Earth Aff | Earth Res | Air Aff | Air Res | Light Aff | Light Res | Dark Aff | Dark Res | Magic Aff | Magic Res |
|----------|----------|-----------|-----------|-----------|-----------|---------|---------|-----------|-----------|----------|----------|-----------|-----------|
| 40 | 35 | 0 | -60 | 30 | 20 | 0 | 0 | 0 | 0 | 0 | 10 | 0 | 10 |

### Phantom

| Fire Aff | Fire Res | Water Aff | Water Res | Earth Aff | Earth Res | Air Aff | Air Res | Light Aff | Light Res | Dark Aff | Dark Res | Magic Aff | Magic Res |
|----------|----------|-----------|-----------|-----------|-----------|---------|---------|-----------|-----------|----------|----------|-----------|-----------|
| 0 | -30 | 0 | -10 | 0 | -20 | 40 | 30 | -70 | -20 | 30 | 50 | 20 | 20 |

### Piglin

| Fire Aff | Fire Res | Water Aff | Water Res | Earth Aff | Earth Res | Air Aff | Air Res | Light Aff | Light Res | Dark Aff | Dark Res | Magic Aff | Magic Res |
|----------|----------|-----------|-----------|-----------|-----------|---------|---------|-----------|-----------|----------|----------|-----------|-----------|
| 10 | 30 | 0 | -30 | 10 | 15 | 0 | 0 | 0 | 0 | 0 | 10 | 0 | 0 |

### Piglin Brute

| Fire Aff | Fire Res | Water Aff | Water Res | Earth Aff | Earth Res | Air Aff | Air Res | Light Aff | Light Res | Dark Aff | Dark Res | Magic Aff | Magic Res |
|----------|----------|-----------|-----------|-----------|-----------|---------|---------|-----------|-----------|----------|----------|-----------|-----------|
| 20 | 40 | 0 | -25 | 20 | 20 | 0 | 0 | 0 | 0 | 0 | 20 | 10 | 15 |

### Pillager

| Fire Aff | Fire Res | Water Aff | Water Res | Earth Aff | Earth Res | Air Aff | Air Res | Light Aff | Light Res | Dark Aff | Dark Res | Magic Aff | Magic Res |
|----------|----------|-----------|-----------|-----------|-----------|---------|---------|-----------|-----------|----------|----------|-----------|-----------|
| 0 | 0 | 0 | 0 | 10 | 10 | 10 | 10 | -10 | -10 | 10 | 20 | 0 | 10 |

### Ravager

| Fire Aff | Fire Res | Water Aff | Water Res | Earth Aff | Earth Res | Air Aff | Air Res | Light Aff | Light Res | Dark Aff | Dark Res | Magic Aff | Magic Res |
|----------|----------|-----------|-----------|-----------|-----------|---------|---------|-----------|-----------|----------|----------|-----------|-----------|
| 10 | 10 | 0 | 0 | 40 | 35 | 0 | 0 | -10 | -10 | 0 | 10 | 0 | 30 |

### Shulker

| Fire Aff | Fire Res | Water Aff | Water Res | Earth Aff | Earth Res | Air Aff | Air Res | Light Aff | Light Res | Dark Aff | Dark Res | Magic Aff | Magic Res |
|----------|----------|-----------|-----------|-----------|-----------|---------|---------|-----------|-----------|----------|----------|-----------|-----------|
| 0 | 20 | 0 | 10 | 30 | 30 | 0 | 0 | 10 | 10 | 20 | 20 | 30 | 50 |

### Silverfish

| Fire Aff | Fire Res | Water Aff | Water Res | Earth Aff | Earth Res | Air Aff | Air Res | Light Aff | Light Res | Dark Aff | Dark Res | Magic Aff | Magic Res |
|----------|----------|-----------|-----------|-----------|-----------|---------|---------|-----------|-----------|----------|----------|-----------|-----------|
| 0 | -20 | 0 | -15 | 30 | 25 | 0 | 0 | -10 | -10 | 10 | 10 | 0 | -10 |

### Skeleton

| Fire Aff | Fire Res | Water Aff | Water Res | Earth Aff | Earth Res | Air Aff | Air Res | Light Aff | Light Res | Dark Aff | Dark Res | Magic Aff | Magic Res |
|----------|----------|-----------|-----------|-----------|-----------|---------|---------|-----------|-----------|----------|----------|-----------|-----------|
| 0 | -20 | 0 | 15 | 15 | 10 | 20 | 10 | 0 | -50 | 0 | 50 | 10 | 20 |

### Skeletal Mage

*Replaces Skeleton (10% chance on natural spawn)*

| Fire Aff | Fire Res | Water Aff | Water Res | Earth Aff | Earth Res | Air Aff | Air Res | Light Aff | Light Res | Dark Aff | Dark Res | Magic Aff | Magic Res |
|----------|----------|-----------|-----------|-----------|-----------|---------|---------|-----------|-----------|----------|----------|-----------|-----------|
| 0 | -30 | 0 | 0 | 25 | 20 | 0 | 0 | -50 | 0 | 25 | 50 | 15 | 30 |

**Spells:** Magic Missile, Stealth

### Slime

| Fire Aff | Fire Res | Water Aff | Water Res | Earth Aff | Earth Res | Air Aff | Air Res | Light Aff | Light Res | Dark Aff | Dark Res | Magic Aff | Magic Res |
|----------|----------|-----------|-----------|-----------|-----------|---------|---------|-----------|-----------|----------|----------|-----------|-----------|
| 0 | -30 | 40 | 35 | 20 | 15 | 0 | 0 | 0 | 20 | 0 | 20 | 0 | 15 |

### Spider

| Fire Aff | Fire Res | Water Aff | Water Res | Earth Aff | Earth Res | Air Aff | Air Res | Light Aff | Light Res | Dark Aff | Dark Res | Magic Aff | Magic Res |
|----------|----------|-----------|-----------|-----------|-----------|---------|---------|-----------|-----------|----------|----------|-----------|-----------|
| 0 | -20 | 0 | -10 | 20 | 15 | 10 | 0 | 0 | -15 | 0 | 10 | 0 | 0 |

### Stray

| Fire Aff | Fire Res | Water Aff | Water Res | Earth Aff | Earth Res | Air Aff | Air Res | Light Aff | Light Res | Dark Aff | Dark Res | Magic Aff | Magic Res |
|----------|----------|-----------|-----------|-----------|-----------|---------|---------|-----------|-----------|----------|----------|-----------|-----------|
| 0 | -30 | 30 | 25 | 10 | 5 | 10 | 10 | -50 | 0 | 0 | 50 | 10 | 20 |

### Vex

| Fire Aff | Fire Res | Water Aff | Water Res | Earth Aff | Earth Res | Air Aff | Air Res | Light Aff | Light Res | Dark Aff | Dark Res | Magic Aff | Magic Res |
|----------|----------|-----------|-----------|-----------|-----------|---------|---------|-----------|-----------|----------|----------|-----------|-----------|
| 0 | 0 | 0 | -10 | 0 | -30 | 30 | 20 | -10 | -10 | 30 | 30 | 20 | 20 |

### Vindicator

| Fire Aff | Fire Res | Water Aff | Water Res | Earth Aff | Earth Res | Air Aff | Air Res | Light Aff | Light Res | Dark Aff | Dark Res | Magic Aff | Magic Res |
|----------|----------|-----------|-----------|-----------|-----------|---------|---------|-----------|-----------|----------|----------|-----------|-----------|
| 0 | 10 | 0 | 0 | 20 | 20 | 0 | 0 | -10 | 0 | 10 | 20 | 0 | 10 |

### Wither

| Fire Aff | Fire Res | Water Aff | Water Res | Earth Aff | Earth Res | Air Aff | Air Res | Light Aff | Light Res | Dark Aff | Dark Res | Magic Aff | Magic Res |
|----------|----------|-----------|-----------|-----------|-----------|---------|---------|-----------|-----------|----------|----------|-----------|-----------|
| 0 | 75 | 40 | 60 | 20 | 15 | 30 | 50 | 0 | -50 | 30 | 55 | 50 | 100 |

### Wither Skeleton

| Fire Aff | Fire Res | Water Aff | Water Res | Earth Aff | Earth Res | Air Aff | Air Res | Light Aff | Light Res | Dark Aff | Dark Res | Magic Aff | Magic Res |
|----------|----------|-----------|-----------|-----------|-----------|---------|---------|-----------|-----------|----------|----------|-----------|-----------|
| 30 | 50 | 0 | -35 | 20 | 15 | 0 | 0 | 0 | -50 | 10 | 20 | 30 | 25 |

### Witch

| Fire Aff | Fire Res | Water Aff | Water Res | Earth Aff | Earth Res | Air Aff | Air Res | Light Aff | Light Res | Dark Aff | Dark Res | Magic Aff | Magic Res |
|----------|----------|-----------|-----------|-----------|-----------|---------|---------|-----------|-----------|----------|----------|-----------|-----------|
| 30 | 20 | 30 | 20 | 30 | 20 | 30 | 20 | 30 | 20 | 30 | 20 | 70 | 40 |

### Zoglin

| Fire Aff | Fire Res | Water Aff | Water Res | Earth Aff | Earth Res | Air Aff | Air Res | Light Aff | Light Res | Dark Aff | Dark Res | Magic Aff | Magic Res |
|----------|----------|-----------|-----------|-----------|-----------|---------|---------|-----------|-----------|----------|----------|-----------|-----------|
| 0 | -15 | 0 | 0 | 20 | 15 | 0 | 0 | 0 | -50 | 0 | 30 | 0 | -10 |

### Zombie

| Fire Aff | Fire Res | Water Aff | Water Res | Earth Aff | Earth Res | Air Aff | Air Res | Light Aff | Light Res | Dark Aff | Dark Res | Magic Aff | Magic Res |
|----------|----------|-----------|-----------|-----------|-----------|---------|---------|-----------|-----------|----------|----------|-----------|-----------|
| 0 | -25 | 0 | 0 | 20 | 15 | 0 | 0 | -50 | 0 | 0 | 50 | 0 | 20 |

### Zombie Fighter

*Replaces Zombie (10% chance on natural spawn)*

| Fire Aff | Fire Res | Water Aff | Water Res | Earth Aff | Earth Res | Air Aff | Air Res | Light Aff | Light Res | Dark Aff | Dark Res | Magic Aff | Magic Res |
|----------|----------|-----------|-----------|-----------|-----------|---------|---------|-----------|-----------|----------|----------|-----------|-----------|
| 0 | -25 | 0 | 0 | 20 | 15 | 0 | 0 | -50 | 0 | 0 | 50 | 0 | 20 |

**Spells:** Buff

### Zombie Mage

*Replaces Zombie (7.5% chance on natural spawn)*

| Fire Aff | Fire Res | Water Aff | Water Res | Earth Aff | Earth Res | Air Aff | Air Res | Light Aff | Light Res | Dark Aff | Dark Res | Magic Aff | Magic Res |
|----------|----------|-----------|-----------|-----------|-----------|---------|---------|-----------|-----------|----------|----------|-----------|-----------|
| 10 | -25 | 10 | 0 | 25 | 20 | 10 | 0 | -50 | 0 | 0 | 55 | 0 | 40 |

**Spells:** Fireball, Earth Spike, Water Sphere

### Zombie Villager

| Fire Aff | Fire Res | Water Aff | Water Res | Earth Aff | Earth Res | Air Aff | Air Res | Light Aff | Light Res | Dark Aff | Dark Res | Magic Aff | Magic Res |
|----------|----------|-----------|-----------|-----------|-----------|---------|---------|-----------|-----------|----------|----------|-----------|-----------|
| 0 | -25 | 0 | 0 | 15 | 10 | 0 | 0 | -50 | 0 | 0 | 50 | 0 | 15 |

### Zombified Piglin

| Fire Aff | Fire Res | Water Aff | Water Res | Earth Aff | Earth Res | Air Aff | Air Res | Light Aff | Light Res | Dark Aff | Dark Res | Magic Aff | Magic Res |
|----------|----------|-----------|-----------|-----------|-----------|---------|---------|-----------|-----------|----------|----------|-----------|-----------|
| 25 | 40 | 0 | -40 | 10 | 10 | 0 | 0 | -60 | 0 | 0 | 40 | 0 | 10 |

---

## Passive Mobs

### Allay

| Fire Aff | Fire Res | Water Aff | Water Res | Earth Aff | Earth Res | Air Aff | Air Res | Light Aff | Light Res | Dark Aff | Dark Res | Magic Aff | Magic Res |
|----------|----------|-----------|-----------|-----------|-----------|---------|---------|-----------|-----------|----------|----------|-----------|-----------|
| 0 | 0 | 0 | -10 | 0 | -10 | 40 | 20 | 30 | 20 | 0 | -20 | 20 | 20 |

### Axolotl

| Fire Aff | Fire Res | Water Aff | Water Res | Earth Aff | Earth Res | Air Aff | Air Res | Light Aff | Light Res | Dark Aff | Dark Res | Magic Aff | Magic Res |
|----------|----------|-----------|-----------|-----------|-----------|---------|---------|-----------|-----------|----------|----------|-----------|-----------|
| 0 | -10 | 40 | 25 | 0 | 5 | 0 | -10 | 10 | 5 | 0 | 5 | 5 | 5 |

### Armadillo

| Fire Aff | Fire Res | Water Aff | Water Res | Earth Aff | Earth Res | Air Aff | Air Res | Light Aff | Light Res | Dark Aff | Dark Res | Magic Aff | Magic Res |
|----------|----------|-----------|-----------|-----------|-----------|---------|---------|-----------|-----------|----------|----------|-----------|-----------|
| 0 | 5 | 0 | 0 | 20 | 20 | 0 | 0 | 10 | 10 | 0 | 0 | 0 | 10 |

### Bat

| Fire Aff | Fire Res | Water Aff | Water Res | Earth Aff | Earth Res | Air Aff | Air Res | Light Aff | Light Res | Dark Aff | Dark Res | Magic Aff | Magic Res |
|----------|----------|-----------|-----------|-----------|-----------|---------|---------|-----------|-----------|----------|----------|-----------|-----------|
| 0 | 0 | 0 | -5 | 0 | 0 | 20 | 10 | -10 | 0 | 10 | 10 | 0 | 0 |

### Bee

| Fire Aff | Fire Res | Water Aff | Water Res | Earth Aff | Earth Res | Air Aff | Air Res | Light Aff | Light Res | Dark Aff | Dark Res | Magic Aff | Magic Res |
|----------|----------|-----------|-----------|-----------|-----------|---------|---------|-----------|-----------|----------|----------|-----------|-----------|
| 0 | -30 | 0 | -10 | 0 | 0 | 30 | 10 | 20 | 10 | 0 | -10 | 0 | 0 |

### Camel

| Fire Aff | Fire Res | Water Aff | Water Res | Earth Aff | Earth Res | Air Aff | Air Res | Light Aff | Light Res | Dark Aff | Dark Res | Magic Aff | Magic Res |
|----------|----------|-----------|-----------|-----------|-----------|---------|---------|-----------|-----------|----------|----------|-----------|-----------|
| 15 | 20 | 0 | -10 | 20 | 15 | 0 | 0 | 10 | 10 | 0 | 0 | 0 | 0 |

### Cat

| Fire Aff | Fire Res | Water Aff | Water Res | Earth Aff | Earth Res | Air Aff | Air Res | Light Aff | Light Res | Dark Aff | Dark Res | Magic Aff | Magic Res |
|----------|----------|-----------|-----------|-----------|-----------|---------|---------|-----------|-----------|----------|----------|-----------|-----------|
| 0 | 0 | 0 | 0 | 10 | 5 | 15 | 10 | 10 | 5 | 0 | 5 | 5 | 5 |

### Chicken

| Fire Aff | Fire Res | Water Aff | Water Res | Earth Aff | Earth Res | Air Aff | Air Res | Light Aff | Light Res | Dark Aff | Dark Res | Magic Aff | Magic Res |
|----------|----------|-----------|-----------|-----------|-----------|---------|---------|-----------|-----------|----------|----------|-----------|-----------|
| 0 | 0 | 0 | -5 | 0 | 0 | 5 | 5 | 5 | 5 | 0 | 0 | 0 | 0 |

### Cod

| Fire Aff | Fire Res | Water Aff | Water Res | Earth Aff | Earth Res | Air Aff | Air Res | Light Aff | Light Res | Dark Aff | Dark Res | Magic Aff | Magic Res |
|----------|----------|-----------|-----------|-----------|-----------|---------|---------|-----------|-----------|----------|----------|-----------|-----------|
| 0 | -10 | 30 | 20 | 0 | 0 | 0 | -10 | 0 | 0 | 0 | 0 | 0 | 0 |

### Cow

| Fire Aff | Fire Res | Water Aff | Water Res | Earth Aff | Earth Res | Air Aff | Air Res | Light Aff | Light Res | Dark Aff | Dark Res | Magic Aff | Magic Res |
|----------|----------|-----------|-----------|-----------|-----------|---------|---------|-----------|-----------|----------|----------|-----------|-----------|
| 0 | 0 | 0 | 5 | 10 | 10 | 0 | 0 | 5 | 5 | 0 | 0 | 0 | 0 |

### Dolphin

| Fire Aff | Fire Res | Water Aff | Water Res | Earth Aff | Earth Res | Air Aff | Air Res | Light Aff | Light Res | Dark Aff | Dark Res | Magic Aff | Magic Res |
|----------|----------|-----------|-----------|-----------|-----------|---------|---------|-----------|-----------|----------|----------|-----------|-----------|
| 0 | -20 | 50 | 30 | 0 | -10 | 20 | 0 | 10 | 10 | 0 | -20 | 0 | 0 |

### Donkey

| Fire Aff | Fire Res | Water Aff | Water Res | Earth Aff | Earth Res | Air Aff | Air Res | Light Aff | Light Res | Dark Aff | Dark Res | Magic Aff | Magic Res |
|----------|----------|-----------|-----------|-----------|-----------|---------|---------|-----------|-----------|----------|----------|-----------|-----------|
| 0 | 5 | 0 | 5 | 15 | 10 | 0 | 0 | 5 | 5 | 0 | 0 | 0 | 0 |

### Fox

| Fire Aff | Fire Res | Water Aff | Water Res | Earth Aff | Earth Res | Air Aff | Air Res | Light Aff | Light Res | Dark Aff | Dark Res | Magic Aff | Magic Res |
|----------|----------|-----------|-----------|-----------|-----------|---------|---------|-----------|-----------|----------|----------|-----------|-----------|
| 0 | 0 | 0 | 0 | 15 | 10 | 10 | 5 | 10 | 5 | 0 | 0 | 0 | 5 |

### Frog

| Fire Aff | Fire Res | Water Aff | Water Res | Earth Aff | Earth Res | Air Aff | Air Res | Light Aff | Light Res | Dark Aff | Dark Res | Magic Aff | Magic Res |
|----------|----------|-----------|-----------|-----------|-----------|---------|---------|-----------|-----------|----------|----------|-----------|-----------|
| 0 | 0 | 25 | 15 | 10 | 5 | 10 | 5 | 5 | 5 | 0 | 0 | 5 | 5 |

### Goat

| Fire Aff | Fire Res | Water Aff | Water Res | Earth Aff | Earth Res | Air Aff | Air Res | Light Aff | Light Res | Dark Aff | Dark Res | Magic Aff | Magic Res |
|----------|----------|-----------|-----------|-----------|-----------|---------|---------|-----------|-----------|----------|----------|-----------|-----------|
| 0 | 5 | 0 | 10 | 30 | 20 | 10 | 5 | 0 | 10 | 0 | 0 | 0 | 0 |

### Glow Squid

| Fire Aff | Fire Res | Water Aff | Water Res | Earth Aff | Earth Res | Air Aff | Air Res | Light Aff | Light Res | Dark Aff | Dark Res | Magic Aff | Magic Res |
|----------|----------|-----------|-----------|-----------|-----------|---------|---------|-----------|-----------|----------|----------|-----------|-----------|
| 0 | -10 | 30 | 20 | 0 | 0 | 0 | -10 | 20 | 15 | -10 | -10 | 10 | 10 |

### Horse

| Fire Aff | Fire Res | Water Aff | Water Res | Earth Aff | Earth Res | Air Aff | Air Res | Light Aff | Light Res | Dark Aff | Dark Res | Magic Aff | Magic Res |
|----------|----------|-----------|-----------|-----------|-----------|---------|---------|-----------|-----------|----------|----------|-----------|-----------|
| 0 | 0 | 0 | 5 | 15 | 10 | 10 | 5 | 5 | 5 | 0 | 0 | 0 | 0 |

### Llama

| Fire Aff | Fire Res | Water Aff | Water Res | Earth Aff | Earth Res | Air Aff | Air Res | Light Aff | Light Res | Dark Aff | Dark Res | Magic Aff | Magic Res |
|----------|----------|-----------|-----------|-----------|-----------|---------|---------|-----------|-----------|----------|----------|-----------|-----------|
| 0 | 0 | 0 | 0 | 10 | 10 | 0 | 5 | 0 | 5 | 0 | 0 | 0 | 0 |

### Mooshroom

| Fire Aff | Fire Res | Water Aff | Water Res | Earth Aff | Earth Res | Air Aff | Air Res | Light Aff | Light Res | Dark Aff | Dark Res | Magic Aff | Magic Res |
|----------|----------|-----------|-----------|-----------|-----------|---------|---------|-----------|-----------|----------|----------|-----------|-----------|
| 0 | 0 | 0 | 5 | 15 | 15 | 0 | 0 | 10 | 10 | -10 | -10 | 10 | 10 |

### Mule

| Fire Aff | Fire Res | Water Aff | Water Res | Earth Aff | Earth Res | Air Aff | Air Res | Light Aff | Light Res | Dark Aff | Dark Res | Magic Aff | Magic Res |
|----------|----------|-----------|-----------|-----------|-----------|---------|---------|-----------|-----------|----------|----------|-----------|-----------|
| 0 | 5 | 0 | 5 | 15 | 10 | 0 | 0 | 5 | 5 | 0 | 0 | 0 | 0 |

### Ocelot

| Fire Aff | Fire Res | Water Aff | Water Res | Earth Aff | Earth Res | Air Aff | Air Res | Light Aff | Light Res | Dark Aff | Dark Res | Magic Aff | Magic Res |
|----------|----------|-----------|-----------|-----------|-----------|---------|---------|-----------|-----------|----------|----------|-----------|-----------|
| 0 | 0 | 0 | 0 | 10 | 5 | 20 | 10 | 10 | 5 | 0 | 5 | 0 | 0 |

### Panda

| Fire Aff | Fire Res | Water Aff | Water Res | Earth Aff | Earth Res | Air Aff | Air Res | Light Aff | Light Res | Dark Aff | Dark Res | Magic Aff | Magic Res |
|----------|----------|-----------|-----------|-----------|-----------|---------|---------|-----------|-----------|----------|----------|-----------|-----------|
| 0 | 0 | 0 | 10 | 15 | 10 | 0 | 0 | 10 | 5 | 0 | 0 | 0 | 5 |

### Parrot

| Fire Aff | Fire Res | Water Aff | Water Res | Earth Aff | Earth Res | Air Aff | Air Res | Light Aff | Light Res | Dark Aff | Dark Res | Magic Aff | Magic Res |
|----------|----------|-----------|-----------|-----------|-----------|---------|---------|-----------|-----------|----------|----------|-----------|-----------|
| 0 | 0 | 0 | -10 | 0 | 0 | 25 | 15 | 15 | 10 | 0 | 0 | 5 | 5 |

### Pig

| Fire Aff | Fire Res | Water Aff | Water Res | Earth Aff | Earth Res | Air Aff | Air Res | Light Aff | Light Res | Dark Aff | Dark Res | Magic Aff | Magic Res |
|----------|----------|-----------|-----------|-----------|-----------|---------|---------|-----------|-----------|----------|----------|-----------|-----------|
| 0 | 0 | 0 | 5 | 10 | 5 | 0 | 0 | 5 | 5 | 0 | 0 | 0 | 0 |

### Polar Bear

| Fire Aff | Fire Res | Water Aff | Water Res | Earth Aff | Earth Res | Air Aff | Air Res | Light Aff | Light Res | Dark Aff | Dark Res | Magic Aff | Magic Res |
|----------|----------|-----------|-----------|-----------|-----------|---------|---------|-----------|-----------|----------|----------|-----------|-----------|
| 0 | -20 | 30 | 20 | 20 | 15 | 0 | 10 | 10 | 10 | 0 | 0 | 0 | 5 |

### Pufferfish

| Fire Aff | Fire Res | Water Aff | Water Res | Earth Aff | Earth Res | Air Aff | Air Res | Light Aff | Light Res | Dark Aff | Dark Res | Magic Aff | Magic Res |
|----------|----------|-----------|-----------|-----------|-----------|---------|---------|-----------|-----------|----------|----------|-----------|-----------|
| 0 | -20 | 40 | 30 | 0 | 0 | 0 | -20 | 0 | 0 | 0 | 10 | 10 | 10 |

### Rabbit

| Fire Aff | Fire Res | Water Aff | Water Res | Earth Aff | Earth Res | Air Aff | Air Res | Light Aff | Light Res | Dark Aff | Dark Res | Magic Aff | Magic Res |
|----------|----------|-----------|-----------|-----------|-----------|---------|---------|-----------|-----------|----------|----------|-----------|-----------|
| 0 | 0 | 0 | 0 | 10 | 5 | 10 | 5 | 5 | 5 | 0 | 0 | 0 | 0 |

### Salmon

| Fire Aff | Fire Res | Water Aff | Water Res | Earth Aff | Earth Res | Air Aff | Air Res | Light Aff | Light Res | Dark Aff | Dark Res | Magic Aff | Magic Res |
|----------|----------|-----------|-----------|-----------|-----------|---------|---------|-----------|-----------|----------|----------|-----------|-----------|
| 0 | -10 | 30 | 20 | 0 | 0 | 0 | -10 | 0 | 0 | 0 | 0 | 0 | 0 |

### Sheep

| Fire Aff | Fire Res | Water Aff | Water Res | Earth Aff | Earth Res | Air Aff | Air Res | Light Aff | Light Res | Dark Aff | Dark Res | Magic Aff | Magic Res |
|----------|----------|-----------|-----------|-----------|-----------|---------|---------|-----------|-----------|----------|----------|-----------|-----------|
| 0 | 0 | 0 | 5 | 10 | 5 | 0 | 0 | 5 | 5 | 0 | 0 | 0 | 0 |

### Skeleton Horse

| Fire Aff | Fire Res | Water Aff | Water Res | Earth Aff | Earth Res | Air Aff | Air Res | Light Aff | Light Res | Dark Aff | Dark Res | Magic Aff | Magic Res |
|----------|----------|-----------|-----------|-----------|-----------|---------|---------|-----------|-----------|----------|----------|-----------|-----------|
| 0 | -15 | 0 | 0 | 10 | 5 | 5 | 5 | -40 | 0 | 0 | 30 | 0 | 10 |

### Sniffer

| Fire Aff | Fire Res | Water Aff | Water Res | Earth Aff | Earth Res | Air Aff | Air Res | Light Aff | Light Res | Dark Aff | Dark Res | Magic Aff | Magic Res |
|----------|----------|-----------|-----------|-----------|-----------|---------|---------|-----------|-----------|----------|----------|-----------|-----------|
| 0 | 5 | 0 | 10 | 25 | 20 | 0 | 0 | 10 | 10 | 0 | 0 | 5 | 10 |

### Squid

| Fire Aff | Fire Res | Water Aff | Water Res | Earth Aff | Earth Res | Air Aff | Air Res | Light Aff | Light Res | Dark Aff | Dark Res | Magic Aff | Magic Res |
|----------|----------|-----------|-----------|-----------|-----------|---------|---------|-----------|-----------|----------|----------|-----------|-----------|
| 0 | -10 | 30 | 20 | 0 | 0 | 0 | -10 | 0 | 0 | 5 | 5 | 5 | 5 |

### Strider

| Fire Aff | Fire Res | Water Aff | Water Res | Earth Aff | Earth Res | Air Aff | Air Res | Light Aff | Light Res | Dark Aff | Dark Res | Magic Aff | Magic Res |
|----------|----------|-----------|-----------|-----------|-----------|---------|---------|-----------|-----------|----------|----------|-----------|-----------|
| 30 | 40 | 0 | -50 | 10 | 5 | 0 | 0 | -10 | 0 | 10 | 10 | 0 | 0 |

### Tadpole

| Fire Aff | Fire Res | Water Aff | Water Res | Earth Aff | Earth Res | Air Aff | Air Res | Light Aff | Light Res | Dark Aff | Dark Res | Magic Aff | Magic Res |
|----------|----------|-----------|-----------|-----------|-----------|---------|---------|-----------|-----------|----------|----------|-----------|-----------|
| 0 | -10 | 20 | 10 | 0 | 0 | 0 | 0 | 5 | 5 | 0 | 0 | 0 | 0 |

### Trader Llama

| Fire Aff | Fire Res | Water Aff | Water Res | Earth Aff | Earth Res | Air Aff | Air Res | Light Aff | Light Res | Dark Aff | Dark Res | Magic Aff | Magic Res |
|----------|----------|-----------|-----------|-----------|-----------|---------|---------|-----------|-----------|----------|----------|-----------|-----------|
| 0 | 0 | 0 | 0 | 10 | 10 | 0 | 5 | 0 | 5 | 0 | 0 | 0 | 0 |

### Tropical Fish

| Fire Aff | Fire Res | Water Aff | Water Res | Earth Aff | Earth Res | Air Aff | Air Res | Light Aff | Light Res | Dark Aff | Dark Res | Magic Aff | Magic Res |
|----------|----------|-----------|-----------|-----------|-----------|---------|---------|-----------|-----------|----------|----------|-----------|-----------|
| 0 | -10 | 30 | 20 | 0 | 0 | 0 | -10 | 10 | 5 | 0 | 0 | 0 | 0 |

### Turtle

| Fire Aff | Fire Res | Water Aff | Water Res | Earth Aff | Earth Res | Air Aff | Air Res | Light Aff | Light Res | Dark Aff | Dark Res | Magic Aff | Magic Res |
|----------|----------|-----------|-----------|-----------|-----------|---------|---------|-----------|-----------|----------|----------|-----------|-----------|
| 0 | 0 | 25 | 20 | 15 | 20 | 0 | 0 | 10 | 10 | 0 | 5 | 0 | 10 |

### Villager

| Fire Aff | Fire Res | Water Aff | Water Res | Earth Aff | Earth Res | Air Aff | Air Res | Light Aff | Light Res | Dark Aff | Dark Res | Magic Aff | Magic Res |
|----------|----------|-----------|-----------|-----------|-----------|---------|---------|-----------|-----------|----------|----------|-----------|-----------|
| 0 | 0 | 0 | 0 | 5 | 5 | 0 | 0 | 10 | 5 | 0 | -10 | 0 | 0 |

### Wandering Trader

| Fire Aff | Fire Res | Water Aff | Water Res | Earth Aff | Earth Res | Air Aff | Air Res | Light Aff | Light Res | Dark Aff | Dark Res | Magic Aff | Magic Res |
|----------|----------|-----------|-----------|-----------|-----------|---------|---------|-----------|-----------|----------|----------|-----------|-----------|
| 0 | 0 | 0 | 0 | 10 | 5 | 5 | 5 | 10 | 5 | 0 | 0 | 0 | 0 |

### Wolf

| Fire Aff | Fire Res | Water Aff | Water Res | Earth Aff | Earth Res | Air Aff | Air Res | Light Aff | Light Res | Dark Aff | Dark Res | Magic Aff | Magic Res |
|----------|----------|-----------|-----------|-----------|-----------|---------|---------|-----------|-----------|----------|----------|-----------|-----------|
| 0 | 0 | 0 | 0 | 20 | 15 | 10 | 10 | 10 | 5 | 0 | 0 | 0 | 5 |

### Zombie Horse

A neutral mount rather than a passive mob, but harmless unless ridden.

| Fire Aff | Fire Res | Water Aff | Water Res | Earth Aff | Earth Res | Air Aff | Air Res | Light Aff | Light Res | Dark Aff | Dark Res | Magic Aff | Magic Res |
|----------|----------|-----------|-----------|-----------|-----------|---------|---------|-----------|-----------|----------|----------|-----------|-----------|
| 0 | -20 | 0 | 0 | 10 | 5 | 0 | 0 | -50 | 0 | 0 | 40 | 0 | 10 |

---

## Boss Mobs

### Ender Dragon

| Fire Aff | Fire Res | Water Aff | Water Res | Earth Aff | Earth Res | Air Aff | Air Res | Light Aff | Light Res | Dark Aff | Dark Res | Magic Aff | Magic Res |
|----------|----------|-----------|-----------|-----------|-----------|---------|---------|-----------|-----------|----------|----------|-----------|-----------|
| 100 | 150 | 90 | 40 | 80 | -70 | 100 | 90 | 0 | -75 | 80 | 60 | 100 | 60 |

### Elder Guardian

| Fire Aff | Fire Res | Water Aff | Water Res | Earth Aff | Earth Res | Air Aff | Air Res | Light Aff | Light Res | Dark Aff | Dark Res | Magic Aff | Magic Res |
|----------|----------|-----------|-----------|-----------|-----------|---------|---------|-----------|-----------|----------|----------|-----------|-----------|
| 0 | -25 | 90 | 70 | 20 | 25 | 0 | -50 | 0 | 20 | 0 | 10 | 100 | 150 |

### Warden

| Fire Aff | Fire Res | Water Aff | Water Res | Earth Aff | Earth Res | Air Aff | Air Res | Light Aff | Light Res | Dark Aff | Dark Res | Magic Aff | Magic Res |
|----------|----------|-----------|-----------|-----------|-----------|---------|---------|-----------|-----------|----------|----------|-----------|-----------|
| 20 | 30 | 0 | 20 | 60 | 50 | 0 | 20 | -40 | -30 | 30 | 60 | 20 | 60 |

---

## Utility Mobs

### Iron Golem

| Fire Aff | Fire Res | Water Aff | Water Res | Earth Aff | Earth Res | Air Aff | Air Res | Light Aff | Light Res | Dark Aff | Dark Res | Magic Aff | Magic Res |
|----------|----------|-----------|-----------|-----------|-----------|---------|---------|-----------|-----------|----------|----------|-----------|-----------|
| 0 | 30 | 0 | 10 | 50 | 40 | 0 | 0 | 20 | 10 | 0 | -10 | 0 | 50 |

### Snow Golem

| Fire Aff | Fire Res | Water Aff | Water Res | Earth Aff | Earth Res | Air Aff | Air Res | Light Aff | Light Res | Dark Aff | Dark Res | Magic Aff | Magic Res |
|----------|----------|-----------|-----------|-----------|-----------|---------|---------|-----------|-----------|----------|----------|-----------|-----------|
| 0 | -100 | 40 | 30 | 0 | 0 | 10 | 10 | 10 | 10 | 0 | -10 | 0 | 0 |

---

## Notable Mobs

### Extreme Resistances

- **Ender Dragon** -- 150 Fire Resistance, 90 Air Resistance, 60 Dark/Magic Resistance. Fire, Air, Dark and Magic spells are heavily reduced (damage from an element reaches zero when the caster's affinity is 100+ points below the resistance). Light spells are amplified x1.8 by its Dark affinity, and Earth spells deal full damage (its -70 Earth Resistance counts as 0 in the formula)
- **Elder Guardian** -- 150 Magic Resistance, 70 Water Resistance. Magic and Water spells are heavily reduced; Fire and Air spells land at full effect (their -25/-50 resistances count as 0), and Light is resisted at +20
- **Wither** -- 100 Magic Resistance, 75 Fire Resistance, 60 Water Resistance. It is on the undead roster, so Light spells deal double damage (its -50 Light Resistance itself counts as 0)
- **Warden** -- 60 Dark/Magic Resistance, 50 Earth Resistance. Light spells deal full damage (its -30 Light Resistance counts as 0)
- **Blaze** -- 100 Fire Resistance, which fully cancels fire spells from casters with 0 Fire Affinity (a caster with Fire Affinity still deals damage). Water spells land at full effect (its -50 Water Resistance counts as 0)
- **Snow Golem** -- -100 Fire Resistance, which counts as 0 in the damage formula -- fire spells deal normal damage (not double, and not instant death)

### Extreme Vulnerabilities

Negative resistances count as 0 in the damage formula, so they do **not** make a mob take extra damage -- the values below are the config numbers, but only positive resistances reduce damage. Where noted below, these mobs still take double Light damage because they are on the undead roster (Light spells deal x2.0 against undead targets).

- **Enderman** -- -100 Water Resistance and -40 Light Resistance both count as 0: water and light spells deal normal damage
- **Drowned** -- -50 Fire and -50 Light Resistance count as 0. As an undead mob, it takes double Light damage
- **Phantom** -- -70 Light, -30 Fire and -20 Earth Resistance count as 0. As an undead mob, it takes double Light damage
- **Husk** -- -60 Light and -30 Water Resistance count as 0. As an undead mob, it takes double Light damage
- **Zombified Piglin** -- -60 Light and -40 Water Resistance count as 0. As an undead mob, it takes double Light damage
- **Stray** -- -50 Light and -30 Fire Resistance count as 0. As an undead mob, it takes double Light damage

### Spell-Casting Mobs

Only Alkatraz's magic mobs cast spells -- vanilla mobs never do, even when their config lists spells. The magic casters are:

- **Skeletal Mage** -- Magic Missile, Stealth
- **Zombie Mage** -- Fireball, Earth Spike, Water Sphere
- **Zombie Fighter** -- Buff
- **Cinderbound Hexer** -- Fireball, Debuff, Air Burst
- **Tideglass Acolyte** -- Water Sphere, Buff, Whirlpool
- **Runebound Warden** -- Earthen Wall, Wind Barrier, Earth Spike
- **Galehook Marauder** -- Blink, Air Burst, Magic Missile
- **Lanternless Penitent** -- Stealth, Debuff, Magic Missile

### Magic Mobs (Alkatraz)

Custom magic mobs. Seven replace vanilla mobs on natural spawn; the Runebound Warden is summon-only (see below). The older Skeletal Mage, Zombie Mage and Zombie Fighter are covered in their tables above. Stats below **replace** the base mob's stats, not add to them.

#### Cinderbound Hexer

*Replaces Zombie (1.5% chance on natural spawn)*

- **HP/Damage:** 28 HP, 7 attack damage
- **Affinities:** Fire 18, Dark 10
- **Resistances:** Fire 45, Dark 20, Magic 10; Water -30
- **Spells:** Fireball, Debuff, Air Burst
- **Behavior:** Ranged caster; maintains 10-16 blocks; casts at up to 18 blocks on a 140-tick cooldown; equipped with a wooden wand.

#### Tideglass Acolyte

*Replaces Drowned (100% chance on natural spawn)*

- **HP/Damage:** 32 HP, 6 attack damage
- **Affinities:** Water 28, Light 8
- **Resistances:** Water 50, Light 15, Magic 10; Earth -25
- **Spells:** Water Sphere, Buff, Whirlpool
- **Behavior:** Ranged caster; maintains 8-14 blocks; casts at up to 16 blocks on a 160-tick cooldown; equipped with a wooden wand.

#### Runebound Warden

*Summon-only: never spawns naturally*

- **HP/Damage/KB:** 80 HP, 10 attack damage, 0.8 knockback resistance
- **Affinities:** Earth 40, Magic 15
- **Resistances:** Earth 60, Fire 10; Air -25, Dark -20
- **Spells:** Earthen Wall, Wind Barrier, Earth Spike
- **Behavior:** Tanky melee caster; casts at up to 14 blocks on a 280-tick cooldown and also melee attacks; also targets villagers; equipped with a wooden wand.

#### Galehook Marauder

*Replaces Pillager (100% chance on natural spawn)*

- **HP/Damage:** 24 HP, 5 attack damage
- **Affinities:** Air 32, Magic 8
- **Resistances:** Air 50, Magic 10; Earth -30, Water -10
- **Spells:** Blink, Air Burst, Magic Missile
- **Behavior:** Skirmisher; maintains 12-20 blocks; casts at up to 22 blocks on a 120-tick cooldown; equipped with a wooden wand.

#### Lanternless Penitent

*Replaces Skeleton (50% chance on natural spawn)*

- **HP/Damage:** 30 HP, 4 attack damage
- **Affinities:** Dark 35, Magic 10
- **Resistances:** Dark 55, Magic 20; Light -35, Fire -10
- **Spells:** Stealth, Debuff, Magic Missile
- **Behavior:** Ranged caster; maintains 9-15 blocks; casts at up to 17 blocks on a 140-tick cooldown; equipped with a wooden wand.

### Spawn Replacements

Some mobs have enhanced variants that replace them on natural spawn (the Runebound Warden is the exception -- it is summon-only and never spawns naturally):

| Base Mob | Variant | Spawn Chance | Notable Differences |
|----------|---------|-------------|---------------------|
| Zombie | Zombie Mage | 7.5% | Gains 3 offensive spells, higher resistances |
| Zombie | Zombie Fighter | 10% | Gains Buff spell, same stats as base zombie |
| Zombie | Cinderbound Hexer | 1.5% | Fire/dark ranged caster; gains Fireball, Debuff, Air Burst |
| Drowned | Tideglass Acolyte | 100% | Water ranged caster; gains Water Sphere, Buff, Whirlpool |
| Skeleton | Skeletal Mage | 10% | Dark affinity, gains Magic Missile and Stealth |
| Skeleton | Lanternless Penitent | 50% | Dark skirmisher; gains Stealth, Debuff, Magic Missile |
| Iron Golem | Runebound Warden | Summon only | Earth tank; gains Earthen Wall, Wind Barrier, Earth Spike |
| Pillager | Galehook Marauder | 100% | Air skirmisher; gains Blink, Air Burst, Magic Missile |

---

## Summoning and Drops

- **Summon:** `/alkatraz summon <mob_id> [count] [player|x,y,z]` spawns magic mobs (count 1-100; from the console a target player or coordinates are required). Requires `alkatraz.command.summon`.
- **Magic stones:** magic mobs drop magic stones at a 75% base chance plus 10% per Looting level, dropping 1 to Looting+1 stones. Summoned zombies are excluded.
- **Spawn reasons:** which spawns a magic mob can replace is configurable per mob (`spawn_reasons`, default `NATURAL`).
