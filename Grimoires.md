# Grimoires

Grimoires are spell books that can be carried as equipment. Each grimoire stores spells on enchanted pages and provides stat bonuses similar to wands. Right-clicking a grimoire opens the 54-slot chest-style page menu for casting and page management.

---

## Grimoire Stats

| Tier | Material | Spell Power | Max Circle | Cast Time Multiplier | Affinities | Max Engravings | Page Count |
|------|----------|-------------|------------|---------------------|------------|----------------|------------|
| **Leather** | Book | 1 | 2 | 0.6x | All 0 | 1 | 3 |
| **Runic** | Book | 15 | 7 | 0.7x | All +3 | 2 | 5 |
| **Blaze** | Book | 10 | 7 | 0.7x | Fire +15 | 2 | 5 |
| **Glacier** | Book | 10 | 7 | 0.7x | Water +15 | 2 | 5 |
| **Storm** | Book | 10 | 7 | 0.7x | Air +15 | 2 | 5 |
| **Void** | Book | 10 | 7 | 0.7x | Dark +15 | 2 | 5 |
| **Luminous** | Book | 10 | 7 | 0.7x | Light +15 | 2 | 5 |
| **Mountain** | Book | 10 | 7 | 0.7x | Earth +15 | 2 | 5 |

---

## Grimoire Details

### Leather Grimoire
> *A grimoire that stores spells on its enchanted pages.*

The basic grimoire. Limited to Circle 2 spells with 3 pages for spell storage. Has the fastest cast time multiplier (0.6x) but lowest spell power.

### Runic Grimoire
> *A grimoire bound in runic leather, saturated with raw magical power.*

The highest raw spell power grimoire with small bonuses to all elements equally. Ideal for generalist mages who want maximum flexibility.

### Elemental Grimoires
Each elemental grimoire focuses power into a single element, granting +15 affinity in that element.

| Grimoire | Element | Description |
|----------|---------|------|
| **Blaze** | Fire | *Wreathed in embers, its pages smolder with fiery secrets.* |
| **Glacier** | Water | *Frozen in time, its pages drip with oceanic wisdom.* |
| **Storm** | Air | *Crackles with wind, its pages turning on their own.* |
| **Void** | Dark | *Bound in shadow, its pages filled with dark whispers.* |
| **Luminous** | Light | *Glows with inner light, illuminating the path to mastery.* |
| **Mountain** | Earth | *Etched in stone, its pages weigh with earthen power.* |

---

## Grimoire Mechanics

### Spell Storage
Each grimoire has a **page count** that determines how many spells it can store:
- **Leather**: 3 pages
- **All others**: 5 pages

### Cast Time
Only the Leather Grimoire casts faster than its wand counterpart (0.6x vs the Wooden Wand's 1.0x). Runic and elemental grimoires match their wand counterparts at 0.7x:
- Leather: **0.6x** (fastest)
- All others: **0.7x** (same as their wand counterparts)

### Stat Comparison with Wands
Grimoires mirror wand stats closely; only the Leather Grimoire is faster than its wand counterpart. The main differences:
- Grimoires provide the `grimoire` component instead of `wand`
- Grimoires have a page count for spell storage
- Grimoires open the chest-style page menu for spell casting and page management

### Page Menu
Right-click a grimoire to open the 54-slot chest-style Page Menu, with or without sneaking. See [Casting Spells](Casting-Spells) for full details.

---

## Components

All grimoires provide the `grimoire` component, which enables:
- Spell storage on enchanted pages
- Chest-style page menu for casting and page management
- Stat bonuses when held

---

## Crafting

Grimoires are crafted using shaped recipes:
- **Runic Grimoire** -- Diamond + Book + Magic Stone + Blaze Rod (requires Circle 6)
- **Elemental Grimoires** -- Built from a Runic Grimoire plus element-specific reagents (requires Circle 6)

The Leather Grimoire has no crafting recipe and is obtained through other means (loot, trades, etc.).
