# Magic Mobs

Alkatraz adds elemental affinities and resistances to vanilla mobs, making some enemies naturally stronger or weaker against certain spell types. Some mobs can also cast spells.

---

## How It Works

Each mob has:
- **Affinity** (per element) -- How much extra damage their attacks deal (player-facing)
- **Resistance** (per element) -- How much incoming spell damage is reduced
- **Spells** -- A list of spells the mob can cast (used by enhanced variants)

The damage formula applies to mobs too:
```
Final Damage = Base Damage x (1 + (Caster Affinity - Target Resistance) / 100)
```

---

## Mob Resistances

Values shown are **Resistance** (damage reduction). Higher = takes less damage from that element.

### Nether Mobs

| Mob | Fire | Water | Earth | Air | Light | Dark | Magic |
|-----|------|-------|-------|-----|-------|------|-------|
| Blaze | 100 | -50 | 0 | 10 | 0 | 0 | 0 |
| Ghast | 100 | -50 | 0 | 10 | 0 | 0 | 0 |
| Magma Cube | 100 | -50 | 0 | 10 | 0 | 0 | 0 |
| Piglin | -25 | 0 | 15 | 10 | 0 | 0 | 20 |
| Piglin Brute | -25 | 0 | 15 | 10 | 0 | 0 | 20 |
| Wither Skeleton | 100 | 0 | 0 | 0 | 0 | 50 | 0 |
| Wither | 100 | 0 | 0 | 0 | 0 | 100 | 50 |

### Overworld Mobs

| Mob | Fire | Water | Earth | Air | Light | Dark | Magic |
|-----|------|-------|-------|-----|-------|------|-------|
| Creeper | -40 | 0 | 40 | 10 | -10 | 0 | 40 |
| Drowned | -25 | 0 | 0 | 10 | -30 | 0 | 0 |
| Enderman | 20 | -100 | 30 | 20 | -40 | 30 | 50 |
| Evoker | 0 | 0 | 0 | 0 | -40 | 30 | 40 |
| Skeleton | 0 | 0 | 0 | 0 | -20 | 30 | 0 |
| Spider | -25 | 0 | 0 | 0 | -20 | 0 | 0 |
| Cave Spider | -25 | 0 | 0 | 0 | -20 | 0 | 0 |
| Witch | 20 | 20 | 20 | 20 | 20 | 20 | 40 |
| Zombie | -25 | 0 | 15 | 0 | 0 | 50 | 20 |

### Aquatic Mobs

| Mob | Fire | Water | Earth | Air | Light | Dark | Magic |
|-----|------|-------|-------|-----|-------|------|-------|
| Guardian | 0 | 50 | 0 | 0 | 0 | 30 | 40 |
| Elder Guardian | 0 | 50 | 0 | 0 | 0 | 30 | 40 |
| Drowned | -25 | 0 | 0 | 10 | -30 | 0 | 0 |

### Other Mobs

| Mob | Fire | Water | Earth | Air | Light | Dark | Magic |
|-----|------|-------|-------|-----|-------|------|-------|
| Hoglin | 0 | 0 | 15 | 0 | 0 | 0 | 0 |
| Zoglin | 0 | 0 | 15 | 0 | 0 | 0 | 0 |
| Slime | -40 | 0 | 40 | 10 | -10 | 0 | 40 |

---

## Spell-Casting Mobs

Some mob variants can cast spells:

### Blaze
- Casts: Fireball, Fire Blast
- Highly resistant to Fire (100), vulnerable to Water (-50)

### Witch
- Casts: Fireball, Geyser, Water Pulse, Lesser Heal, Fire Blast
- Balanced resistances (20 to all elements)

### Skeletal Mage (Spawn Replacement)
- **Replaces:** Skeleton (4% chance on natural spawn)
- Casts: Magic Missile, Stealth
- Dark affinity, Fire weakness

### Zombie Fighter (Spawn Replacement)
- **Replaces:** Zombie (3% chance on natural spawn)
- Casts: Buff
- Earth affinity, Light weakness

### Zombie Mage (Spawn Replacement)
- **Replaces:** Zombie (5% chance on natural spawn)
- Casts: Fireball, Earth Spike, Water Sphere
- Dark affinity, Light weakness

---

## Strategy Tips

- **Fire spells** are very effective against Overworld mobs (most have negative fire resistance)
- **Water spells** destroy Nether mobs (Blaze, Ghast, Magma Cube have -50 water resistance)
- **Endermen** hate water (-100 resistance) but resist dark and magic
- **Witches** are balanced -- no easy elemental weakness
- **Light spells** are weak against most hostile mobs (they have negative light resistance, meaning they take MORE damage -- use them!)
- **Dark spells** work well on undead (skeletons, zombies)
