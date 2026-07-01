# Wands & Items

Wands are essential tools for channeling magic. Better wands mean stronger, faster spells.

---

## Wooden Wand

The basic wand every mage starts with.

| Property | Value |
|----------|-------|
| **Material** | Stick |
| **Circle Limit** | 2 |
| **Power Multiplier** | 1.0x |
| **Cast Time Multiplier** | 1.0x |
| **Elemental Affinity** | None |

### Crafting Recipe

```
  Lapis Lazuli
  Stick
```

---

## Reinforced Wand

A stronger wand capable of casting higher-circle spells.

| Property | Value |
|----------|-------|
| **Material** | Stick |
| **Circle Limit** | 5 |
| **Power Multiplier** | 1.5x |
| **Cast Time Multiplier** | 1.25x |
| **Elemental Affinity** | None |

### Crafting Recipe

```
  Lapis Lazuli | Iron Ingot | Stick
  Iron Ingot   | Stick      | Iron Ingot
  Stick        | Iron Ingot | Lapis Lazuli
```

---

## New Magic Item System (v2)

Alkatraz also features a data-driven magic item system with upgrade sockets, modifiers, and trigger effects.

### Wooden Wand (v2)

| Property | Value |
|----------|-------|
| **Material** | Stick |
| **Spell Power** | 1 |
| **Max Circle** | 2 |
| **Cast Time Multiplier** | 1.0x |
| **Components** | wand, mana_container |

### Reinforced Wand (v2)

| Property | Value |
|----------|-------|
| **Material** | Blaze Rod |
| **Spell Power** | 10 |
| **Max Circle** | 5 |
| **Cast Time Multiplier** | 0.8x |
| **Components** | wand, mana_container, socket_holder |

---

## Modifiers

Modifiers are upgrades that can be attached to magic items to enhance their properties.

### Fire Rune

| Property | Value |
|----------|-------|
| **Key** | alkatraz:fire_rune |
| **Affinity Bonus** | +10 Fire Affinity |
| **Trigger** | On spell hit with Fire element |
| **Effect** | Ignites target for 80 ticks (4 seconds) |

---

## Wand Mechanics

### Circle Limit
A wand's **circle limit** determines the highest circle spell it can cast. For example, a Wooden Wand (limit 2) cannot cast Circle 3+ spells.

### Cast Time
Cast time is calculated as:
```
Final Cast Time = Wand Cast Time Multiplier x Spell Cast Time
```
At max mastery, cast time is further reduced by 25%.

### Power
Wand power multiplies the base damage/effectiveness of spells. A higher power wand makes all spells stronger.

### Mana Display
While holding a wand, your XP bar shows your current mana status:
- **Bar fill** = mana / max mana
- **Level number** = current mana (integer)

### Wand Table
Right-click an **Enchanting Table** while holding a wand to access:
- **Research Library** -- View and progress through the research tree
- **Progression** -- Advance through magic circles
