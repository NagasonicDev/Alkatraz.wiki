# Equipment and Items

Alkatraz features a data-driven magic item system with equipment slots, components, modifiers, and trigger-based engravings.

---

## Equipment Slots

Alkatraz supports **11 equipment slots** -- 6 vanilla and 5 virtual:

| Slot | Type | Description |
|------|------|-------------|
| **Main Hand** | Vanilla | Wand or weapon |
| **Off Hand** | Vanilla | Shield, scroll, or secondary item |
| **Head** | Vanilla | Helmet |
| **Chest** | Vanilla | Chestplate or robe |
| **Legs** | Vanilla | Leggings |
| **Feet** | Vanilla | Boots |
| **Body** | Virtual | Registered/API-only — no in-game equip path (no menu entry) |
| **Ring** | Virtual | Accessory slot |
| **Necklace** | Virtual | Accessory slot |
| **Bracelet** | Virtual | Accessory slot |
| **Pendant** | Virtual | Accessory slot |

### Virtual Slots

Body (Tunic), Ring, Necklace, Bracelet, and Pendant are **virtual slots** not backed by vanilla inventory. Open the Equipment Menu with:

```
/alkatraz equipment
```

The menu manages 4 virtual slots (Ring, Necklace, Bracelet, Pendant); the Body slot is registered but has no menu entry. Click an empty slot, then click an equipment item in your inventory to equip it. Click a filled slot to unequip.

---

## Item Types

Magic items are categorized by component type:

| Component | Description | Examples |
|-----------|-------------|----------|
| **wand** | Channeling tool for spellcasting | Wooden Wand, Reinforced Wand |
| **mana_container** | Provides mana pool | Included in all wands |
| **equipment** | Wearable equipment behavior | Armor, accessories, imbued items |
| **scroll** | Consumable that teaches a spell | Scroll items |
| **grimoire** | Spell storage and page-menu item | Grimoire items |
| **spell_focus** | Registered but unused by shipped content | — |
| **durability** | Registered but unused by shipped content | — |

---

## Equipment Categories

### [Wands](https://github.com/NagasonicDev/Alkatraz/wiki/Wands)
Essential tools for casting spells. Wands determine spell power, max circle, cast time, and elemental affinities. Tiered from basic wooden wands to powerful elemental wands.

### [Accessories](https://github.com/NagasonicDev/Alkatraz/wiki/Accessories)
Virtual-slot equipment (ring, pendant, necklace, bracelet) organized into element families. Each family has multiple tiers with increasing power, from basic jewelry to legendary artifacts.

### [Armor](https://github.com/NagasonicDev/Alkatraz/wiki/Armor)
Leather-based magical robes and boots worn in vanilla armor slots. Four sets: Apprentice, Scholar, Enchanter, and Archmage, each providing mana bonuses and set bonuses.

### [Grimoires](https://github.com/NagasonicDev/Alkatraz/wiki/Grimoires)
Spell books that open a chest-style page menu for casting and page management. Each grimoire stores spells and provides stat bonuses similar to wands, with a page count for spell storage.

### [Scrolls](https://github.com/NagasonicDev/Alkatraz/wiki/Scrolls)
Consumable items that permanently teach a spell when right-clicked, similar to spellbooks but single-use.

---

## Attributes

Magic items can have custom attributes beyond vanilla Minecraft stats:

| Attribute | Description |
|-----------|-------------|
| `spell_power` | Increases spell power by a percentage |
| `max_circle` | Maximum spell circle the item can use |
| `cast_time_multiplier` | Multiplies cast time (lower is faster) |
| `max_mana` | Increases maximum mana pool |
| `mana_regeneration` | Increases mana regen rate |
| `magic_damage` | Adds magic damage |
| `fire_affinity` | Adds fire spell damage |
| `water_affinity` | Adds water spell damage |
| `earth_affinity` | Adds earth spell damage |
| `air_affinity` | Adds air spell damage |
| `light_affinity` | Adds light spell damage |
| `dark_affinity` | Adds dark spell damage |
| `magic_affinity` | Adds magic spell damage |
| `magic_resistance` and the 6 elemental `*_resistance` | Registered but unused by shipped content |

Attributes are sourced from:
1. The item's base definition
2. Applied modifiers / engravings
3. Set bonuses (at 2 and 4 matching pieces)

---

## Set Bonuses

Wearing matching equipment grants bonus effects at 2-piece and 4-piece thresholds. See individual category pages for specific set bonus details.

---

## Arcane Table

Right-click any **Enchanting Table** to open a **choice menu** with two options:

- **Arcane Table** -- Opens the Alkatraz hub with Research Library, Magic Engineering (engravings), and Progression
- **Enchanting Table** -- Opens the vanilla enchanting table GUI

This lets one block serve both the Alkatraz arcane system and vanilla enchanting. See [Arcane Table](https://github.com/NagasonicDev/Alkatraz/wiki/Arcane-Table) for details.

---

## Imbuing

**Imbuing** converts a vanilla tool, weapon, or armor piece into a **magic item** by infusing it with **Magic Stones** in a crafting grid. Imbued items keep their vanilla material and durability, gain an Imbued name marker, and become usable in the **Engraving Table**.

### How to Imbue

1. Obtain **Magic Stones** (dropped by magic mobs; librarian villagers also take them as part of spellbook and grimoire trades).
2. Place **1 vanilla item + N Magic Stones** in a crafting grid (shapeless recipe).
3. The result is the same item, now imbued.

The stone cost depends on the item's **tier**, determined by its material:

| Tier | Materials | Stone Cost |
|------|-----------|------------|
| 1 | Wooden, Leather, Golden | 1 |
| 2 | Stone, Chainmail | 2 |
| 3 | Iron, Bow, Shield | 3 |
| 4 | Diamond, Crossbow, Trident | 4 |
| 5 | Netherite, Turtle Helmet, Mace | 5 |

> Tier 1 (2 items), Tier 2 (3) and Tier 3 (4) fit in the player's 2x2 inventory grid; Tier 4 (5) and Tier 5 (6) require a crafting table.

### Imbued Item Tiers

Each tier corresponds to an item definition. Armor/tool imbued items grant Max Mana, while sword, axe, mace and trident imbued items grant Magic Damage. Bows, crossbows, and shields are not weapons for imbuing purposes and use the Max Mana tiers:

**Armor/Tool Imbued Tiers:**

| Definition | Max Mana |
|------------|----------|
| `alkatraz:imbued_tier1` | +10 |
| `alkatraz:imbued_tier2` | +25 |
| `alkatraz:imbued_tier3` | +50 |
| `alkatraz:imbued_tier4` | +75 |
| `alkatraz:imbued_tier5` | +100 |

**Weapon Imbued Tiers:**

| Definition | Magic Damage |
|------------|-------------|
| `alkatraz:imbued_tier1_weapon` | +2 |
| `alkatraz:imbued_tier2_weapon` | +4 |
| `alkatraz:imbued_tier3_weapon` | +6 |
| `alkatraz:imbued_tier4_weapon` | +8 |
| `alkatraz:imbued_tier5_weapon` | +10 |

Imbued items can hold **1 engraving** by default. The stone costs are configurable under `imbuing.stone_costs` in `config.yml` (see [Configuration](https://github.com/NagasonicDev/Alkatraz/wiki/Configuration)).

> **Note:** Imbue recipes are plain Bukkit recipes and do **not** appear in the `/recipes` Recipe Manager. Giving an `alkatraz:imbued_tierN` item via `/alkatraz give` produces a placeholder barrier item -- real imbuing happens through the crafting recipe.

---

## Item Configuration

Items are defined in YAML files under `magic/items/`:

```yaml
key: alkatraz:reinforced_wand
display_name: '&r&fReinforced Wand'
material: BLAZE_ROD
lore:
  - '&7A reinforced wand capable of'
  - '&7holding engraved upgrades.'
components:
  - alkatraz:wand
  - alkatraz:mana_container
attributes:
  alkatraz:spell_power: 10
  alkatraz:max_circle: 5
  alkatraz:cast_time_multiplier: 0.8
max_engravings: 2
```

Recipes are defined in `magic/recipes/` and can target 11 recipe types with optional unlock requirements. See [Recipes](https://github.com/NagasonicDev/Alkatraz/wiki/Recipes).
