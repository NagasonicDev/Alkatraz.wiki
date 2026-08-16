# Magic Mobs

Alkatraz adds elemental affinities and resistances to vanilla mobs, making some enemies naturally stronger or weaker against certain spell types. Some mobs can also cast spells.

---

## How It Works

Each mob has:

- **Affinity** (per element) -- How much extra damage their attacks deal (player-facing)
- **Resistance** (per element) -- How much incoming spell damage is reduced
- **Spells** -- A list of spells the mob can cast

The damage formula applies to mobs too:

```
Final Damage = Base Damage x (1 + (Caster Affinity - Target Resistance) / 100)
```

Negative resistance means the mob takes **extra** damage from that element. Affinity boosts the damage of spells the mob casts.

---

## Hostile Mobs

### Blaze

| Fire Aff | Fire Res | Water Aff | Water Res | Earth Aff | Earth Res | Air Aff | Air Res | Light Aff | Light Res | Dark Aff | Dark Res | Magic Aff | Magic Res |
|----------|----------|-----------|-----------|-----------|-----------|---------|---------|-----------|-----------|----------|----------|-----------|-----------|
| 60 | 100 | 0 | -50 | 0 | 0 | 0 | 10 | 0 | 0 | 0 | 0 | 20 | 0 |

**Spells:** Fireball, Fire Blast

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

**Spells:** Geyser, Water Pulse, Water Sphere

### Enderman

| Fire Aff | Fire Res | Water Aff | Water Res | Earth Aff | Earth Res | Air Aff | Air Res | Light Aff | Light Res | Dark Aff | Dark Res | Magic Aff | Magic Res |
|----------|----------|-----------|-----------|-----------|-----------|---------|---------|-----------|-----------|----------|----------|-----------|-----------|
| 0 | 20 | 0 | -100 | 40 | 30 | 30 | 20 | 0 | -40 | 0 | 30 | 60 | 50 |

### Evoker

| Fire Aff | Fire Res | Water Aff | Water Res | Earth Aff | Earth Res | Air Aff | Air Res | Light Aff | Light Res | Dark Aff | Dark Res | Magic Aff | Magic Res |
|----------|----------|-----------|-----------|-----------|-----------|---------|---------|-----------|-----------|----------|----------|-----------|-----------|
| 20 | 15 | 10 | 20 | 30 | 40 | 20 | 30 | 0 | -30 | 0 | 40 | 90 | 95 |

**Spells:** Fireball, Fire Blast, Air Blades, Lesser Heal, Stealth

### Ghast

| Fire Aff | Fire Res | Water Aff | Water Res | Earth Aff | Earth Res | Air Aff | Air Res | Light Aff | Light Res | Dark Aff | Dark Res | Magic Aff | Magic Res |
|----------|----------|-----------|-----------|-----------|-----------|---------|---------|-----------|-----------|----------|----------|-----------|-----------|
| 70 | 50 | 0 | -40 | 0 | -10 | 60 | 40 | 0 | 10 | 0 | 10 | 20 | 15 |

### Guardian

| Fire Aff | Fire Res | Water Aff | Water Res | Earth Aff | Earth Res | Air Aff | Air Res | Light Aff | Light Res | Dark Aff | Dark Res | Magic Aff | Magic Res |
|----------|----------|-----------|-----------|-----------|-----------|---------|---------|-----------|-----------|----------|----------|-----------|-----------|
| 0 | -30 | 50 | 40 | 10 | 15 | 0 | -15 | 0 | 15 | 0 | 5 | 40 | 20 |

**Spells:** Water Pulse, Water Sphere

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

**Spells:** Air Blades, Magic Missile, Air Burst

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

**Spells:** Fireball, Geyser, Water Pulse, Lesser Heal, Fire Blast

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

### Zombie Horse

| Fire Aff | Fire Res | Water Aff | Water Res | Earth Aff | Earth Res | Air Aff | Air Res | Light Aff | Light Res | Dark Aff | Dark Res | Magic Aff | Magic Res |
|----------|----------|-----------|-----------|-----------|-----------|---------|---------|-----------|-----------|----------|----------|-----------|-----------|
| 0 | -20 | 0 | 0 | 10 | 5 | 0 | 0 | -50 | 0 | 0 | 40 | 0 | 10 |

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

**Spells:** Geyser

### Warden

| Fire Aff | Fire Res | Water Aff | Water Res | Earth Aff | Earth Res | Air Aff | Air Res | Light Aff | Light Res | Dark Aff | Dark Res | Magic Aff | Magic Res |
|----------|----------|-----------|-----------|-----------|-----------|---------|---------|-----------|-----------|----------|----------|-----------|-----------|
| 20 | 30 | 0 | 20 | 60 | 50 | 0 | 20 | -40 | -30 | 30 | 60 | 20 | 60 |

### Wither

| Fire Aff | Fire Res | Water Aff | Water Res | Earth Aff | Earth Res | Air Aff | Air Res | Light Aff | Light Res | Dark Aff | Dark Res | Magic Aff | Magic Res |
|----------|----------|-----------|-----------|-----------|-----------|---------|---------|-----------|-----------|----------|----------|-----------|-----------|
| 0 | 75 | 40 | 60 | 20 | 15 | 30 | 50 | 0 | -50 | 30 | 55 | 50 | 100 |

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

- **Ender Dragon** -- 150 Fire Resistance, 90 Air Resistance, 60 Dark/Magic Resistance. Immune to most magic except Light (vulnerable at -75) and Earth (-70)
- **Elder Guardian** -- 150 Magic Resistance, 70 Water Resistance. Nearly immune to magic; use Fire, Air, or Light spells
- **Wither** -- 100 Magic Resistance, 75 Fire Resistance, 60 Water Resistance. Weak to Light (-50)
- **Warden** -- 60 Dark/Magic Resistance, 50 Earth Resistance. Vulnerable to Light (-30)
- **Blaze** -- 100 Fire Resistance, completely immune to fire spells. Use Water (-50 vulnerability)
- **Snow Golem** -- -100 Fire Resistance, instantly destroyed by fire spells

### Extreme Vulnerabilities

- **Enderman** -- -100 Water Resistance, takes massive water damage. Also weak to Light (-40)
- **Drowned** -- -50 Fire AND -50 Light Resistance, extremely vulnerable to both
- **Phantom** -- -70 Light Resistance, -30 Fire, -20 Earth. Use Light spells for massive damage
- **Husk** -- -60 Light Resistance, -30 Water Resistance
- **Zombified Piglin** -- -60 Light Resistance, -40 Water Resistance
- **Stray** -- -50 Light Resistance, -30 Fire Resistance

### Spell-Casting Mobs

- **Evoker** -- The most dangerous spellcaster. Casts Fireball, Fire Blast, Air Blades, Lesser Heal, and Stealth. 90 Magic Affinity/95 Resistance makes it nearly immune to magic attacks
- **Witch** -- Versatile caster with 5 spells (Fireball, Geyser, Water Pulse, Lesser Heal, Fire Blast). Balanced 20 resistance to all elements with 70 Magic Affinity
- **Drowned** -- Casts Geyser, Water Pulse, Water Sphere. Water-themed attacks with 50 Water Resistance
- **Guardian** -- Casts Water Pulse, Water Sphere. 50 Water Affinity/40 Resistance
- **Elder Guardian** -- Casts Geyser. 90 Water Affinity with 150 Magic Resistance
- **Skeleton** -- Casts Air Blades, Magic Missile, Air Burst. Air-themed attacks
- **Skeletal Mage** (replaces Skeleton 10%) -- Casts Magic Missile, Stealth. Dark/Magic focused
- **Zombie Mage** (replaces Zombie 7.5%) -- Casts Fireball, Earth Spike, Water Sphere. Multi-element
- **Zombie Fighter** (replaces Zombie 10%) -- Casts Buff. Earth-focused melee enhancer

### Spawn Replacements

Some mobs have enhanced variants that replace them on natural spawn:

| Base Mob | Variant | Spawn Chance | Notable Differences |
|----------|---------|-------------|---------------------|
| Zombie | Zombie Mage | 7.5% | Gains 3 offensive spells, higher resistances |
| Zombie | Zombie Fighter | 10% | Gains Buff spell, same stats as base zombie |
| Skeleton | Skeletal Mage | 10% | Dark affinity, gains Magic Missile and Stealth |
