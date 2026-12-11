# Spellbooks & Loot

Spellbooks are the primary way to discover new spells. Find them in loot chests, as mob drops, from villager trades, and more.

---

## Spellbook Types

### Regular Spellbooks

Regular spellbooks directly unlock a specific spell when right-clicked.

| Property | Value |
|----------|-------|
| **Material** | Knowledge Book |
| **NBT Tag** | `spellbook_type = regular` |
| **Behavior** | Right-click to permanently discover the spell |

Each spell has a custom-themed spellbook with unique name and lore:

| Spell | Spellbook Name |
|-------|---------------|
| Abyssal Dominion | Codex of the Drowned Crown |
| Air Blades | The Iron Fan Treatise |
| Air Burst | Tome of Wind Vol. 1 |
| Barrier | Aegis Codex Part I |
| Beacon of Accord | The Accord Beacon |
| Blink | Voidwalk Codex |
| Buff | Tome of Fortification |
| Celestial Expanse | Codex of the Open Road |
| Chronicle Anchor | Chronicle of the Return |
| Dark Tendrils | Grimoire of Shadows Chapter 1 |
| Dawn Chorus | Hymnal of the First Light |
| Debuff | Tome of Enfeeblement |
| Detect | Cypher's First Manual |
| Disguise | Illusionist's Guide I |
| Dispel | Scroll of the Unwritten Word |
| Dragons Wake | Tome of the Dragon's Wake |
| Earth Spike | Tome of the Blind Earthseer Section II |
| Earth Throw | Tome of the Blind Earthseer Section I |
| Earthen Wall | Gaia's Bulwark |
| Emberforge | Manual of the Patient Flame |
| Empyrean Ascendance | Codex of the First Dawn |
| Eventide Collapse | Grimoire of the Eventide |
| Eye of the Firmament | Codex of the Open Sky |
| Fire Blast | Scroll of Apollo II |
| Fire Wall | Record of Brunhild |
| Fireball | Scroll of the Apollo I |
| Flaming Volley | Inferno Volley Codex |
| Foldstep | Notes on Folding Space |
| Geyser | Scroll of the Tidal Arts |
| Heal | Asclepius' Pharmacopoeia 2nd Edition |
| Infernal Sovereignty | Codex of the Falling Sky |
| Lesser Heal | Asclepius' Pharmacopoeia 1st Edition |
| Leviathans Passage | Codex of the Leviathan |
| Leviathan's Wake | Codex of the Leviathan's Wake |
| Light Bolt | Scroll of the First Ray |
| Light Buff | Codex of Celestial Radiance |
| Phoenix Reprieve | The Burning Reprieve |
| Primordial Bastion | Codex of the Held World |
| Quarryheart | On the Patience of Stone |
| Riptide Convoy | Codex of the Riding Tide |
| Runic Survey | Codex of the Unseen Survey |
| Sanctuary Bloom | Codex of the Kind Hour |
| Skyglass Glide | Manual of the Glass Step |
| Skyhook | Tome of the Hooked Sky |
| Soul Lantern | Ledger of the Kindly Wisp |
| Starfall Crucible | Tome of the Starfall Crucible |
| Stealth | A Beginners Guide to Assassination |
| Stone Bastion | Codex of the Waking Mountain |
| Stonebridge | Tablet of the Long Crossing |
| Summon Zombies | Necronomicon Ex Mortis |
| Swift | Hermes' Tachys Manual |
| Tectonic Verdict | Tablet of the Final Verdict |
| Tempest Road | Codex of the Tempest Road |
| Tremor | Tome of the Blind Earthseer Section III |
| Umbral Oblivion | Codex of the Hollow Throne |
| Undertow Veil | Cowl of the Drowned Coast |
| Updraft | Tome of Wind Vol. 3 |
| Veil of the Unseen Court | Veil of the Unseen Court |
| Water Pulse | Water Sutra Vol. II |
| Water Sphere | Water Sutra Vol. I |
| Wayfarers Call | Wayfarer's Register |
| Whirlpool | Tome of the Maelstrom |
| Wind Barrier | Aegis of the Zephyr |
| Wind Vortex | Tome of Wind Vol. 2 |
| World Gate | Codex of the Unbroken Road |
| Worldtree Beacon | Codex of the Worldtree |
| Wraithbound Retinue | The Wraithbound Retinue |

**Note:** Magic Missile is not obtainable via spellbook -- it is automatically discovered for all new players.

### Random Spellbooks

Random spellbooks contain multiple possible spells. When right-clicked, one spell is selected via weighted random, and the item transforms into a regular spellbook of that spell.

| Property | Value |
|----------|-------|
| **Material** | Enchanted Book |
| **NBT Tag** | `spellbook_type = random` |
| **Behavior** | Right-click to transform into a random regular spellbook |

The lore lists all possible spells sorted by circle level, color-coded by element.

---

## How Discovery Works

1. **Obtain a spellbook** from loot, trades, or mob drops
2. **Right-click** the spellbook while holding it
3. For **random spellbooks**: A 2-second transformation animation plays (swirling portal particles), then a regular spellbook appears in your inventory
4. For **regular spellbooks**: A 3-second discovery animation plays (enchantment particles spiraling upward), then the spell is permanently unlocked
5. View your discovered spells via **`/spells`** -- undiscovered spells show as "???"

### Requirements

Some spellbooks have requirements shown in their lore:
- **Minimum Circle Level** -- You must have advanced to the required circle before using the spellbook

Shipped spellbooks use circle-level requirements only — and not every book has one: the Air Burst, Buff, Debuff, and Fireball books require nothing, the Earth Throw book requires Circle 2, and the Water Sphere book requires Circle 4. The requirement system also supports permission, option and composite requirements.

### Bonus Effects

Spellbooks can grant permanent stat bonuses on discovery, shown as "Effects:" in the spellbook lore. None of the shipped spellbooks currently grant one.

---

## Loot Sources

### Chest Loot

| Category | Where to Find | Spellbook Types |
|----------|--------------|-----------------|
| **Common** | Village chests, shipwrecks, buried treasure, igloo | Circle 1, Circle 1-2 |
| **Dungeon** | Simple dungeons, abandoned mineshafts | Circle 1-2, Circle 1-3, Circle 2-4 |
| **Nether** | Nether fortress bridges, bastions | Fire element, Circle 2-4, Circle 4-6 |
| **End** | End city treasure | Circle 2-4, Circle 4-6, Circle 6-9, Air element |

### Structure Loot

| Structure | Spellbook Types |
|-----------|-----------------|
| Desert Pyramid | Fire element, Circle 2-4 |
| Ocean Ruins | Water element, Circle 1-3 |
| Stronghold | Circle 2-4, Circle 4-6, Dark element |
| Woodland Mansion | Dark element, Circle 2-4 |

### Mob Drops

| Mob | Spellbook Types | Drop Chance |
|-----|----------------|-------------|
| Zombie | Circle 1-2 | ~5% |
| Stray | Circle 1-2 | ~5% |
| Skeleton | Circle 1-2, Circle 1-3 | ~5% |
| Witch | Circle 1-3, Circle 2-4, Dark element | ~26% |
| Piglin | Fire element, Circle 2-3 | ~9% |
| Hoglin | Circle 2-3 | ~10% |
| Phantom | Air element, Circle 1-2 | ~9% |
| Guardian | Water element, Circle 2-3 | ~13% |
| Evoker | Circle 2-4, Circle 4-6, Dark element | ~54% |
| Vindicator | Dark element, Circle 2-3 | ~29% |
| Ravager | Earth element, Circle 3-4, Circle 4-6 | ~53% |
| Wither Skeleton | Circle 2-4, Dark element | ~18% |
| Elder Guardian | Water element, Circle 5-7 | ~37% |
| Ender Dragon | Air element, Circle 4-6, Circle 7-9 | 100% |
| Wither | Dark element, Circle 4-6, Circle 7-9 | ~45% |
| Blaze | Fire element | ~30% |
| Drowned | Water element | ~14% |
| Enderman | Dark/Air element | ~11% |

**Specific drops** are weighted entries alongside the random books above. When one drops it is always a regular spellbook, never a random one:

| Mob | Signature Spellbook |
|-----|---------------------|
| Blaze | Fire Blast |
| Drowned | Water Pulse |
| Elder Guardian | Leviathans Passage |
| Ender Dragon | Celestial Expanse |
| Enderman | Blink |
| Evoker | Wraithbound Retinue |
| Ravager | Quarryheart |
| Wither | Umbral Oblivion |

### Fishing

Random spellbooks from fishing can contain:
- Circle 1-7 spells
- Water, Air, or Light element spells

### Piglin Bartering

Piglins can barter random spellbooks containing:
- Fire element spells
- Circle 3-7 spells

### Villager Trades

Librarian villagers can offer spellbook trades:

| Tier | Circle Range | Cost | Trades per Villager |
|------|-------------|------|-------------------|
| Tier 1 | Circle 1 | 4-7 emeralds + 1 Magic Stone | 1-2 |
| Tier 2 | Circle 1-2 | 8-13 emeralds + 1-2 Magic Stones | 1-2 |
| Tier 3 | Circle 2-3 | 14-21 emeralds + 2-3 Magic Stones | 1-2 |
| Tier 4 | Circle 3-4 | 22-31 emeralds + 3-5 Magic Stones | 1-2 |
| Tier 5 | Circle 4-5 | 32-47 emeralds + 5-8 Magic Stones | 1-2 |

Not all librarians get spellbook trades -- approximately 40% get 1 trade, 20% get 2 trades, and 40% get none. When a librarian gets fewer trades than the maximum, the remaining slot can be filled with a random grimoire trade instead — but only if at least one spellbook trade was added. A librarian with no spellbook trades gets no grimoire trade either.

---

## Circle Weights (Rarity)

When a random spellbook is generated, each circle's weight is divided evenly among the spells in that circle, so the circle is chosen by weighted random selection no matter how many spells it holds:

| Circle | Weight | Relative Rarity |
|--------|--------|----------------|
| 1 | 10,000 | Most common |
| 2 | 5,000 | Common |
| 3 | 2,500 | Uncommon |
| 4 | 1,250 | Rare |
| 5 | 750 | Very rare |
| 6 | 375 | Epic |
| 7 | 150 | Legendary |
| 8 | 75 | Mythic |
| 9 | 30 | Ultra rare |

---

## Configuration

Spellbook loot behavior can be configured:

- **`config.yml`** -- `spellbook.circle_weights.circle_1` to `circle_9` control rarity of each circle in random spellbooks
- **`loot.yml`** -- `loot_multiplier` scales the spellbook, element and specific weights (not filler or nothing weights), so raising it raises drop chances too (default: 1.0)

---

## Admin Commands

| Command | Description |
|---------|-------------|
| `/alkatraz discoverspell <spell> [player]` | Instantly discover a spell (bypasses requirements) |
| `/alkatraz undiscoverspell <spell> [player]` | Remove a discovered spell |

These require `alkatraz.command.discoverspell` and `alkatraz.command.undiscoverspell`. `/alkatraz give` only accepts registered magic item or engraving ids, not spellbooks.
