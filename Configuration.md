# Configuration

This page is for server administrators who want to configure Alkatraz. On first run the plugin extracts these files into `plugins/Alkatraz/`: `config.yml`, `progression.yml`, `research.yml`, `boosters.yml` (plus the runtime `boosters_active.yml`), `modifiers.yml`, `loot.yml`, `texturepack.yml`, `spells/domains.yml`, `mobs/*.yml`, `brains/*.yml`, `magic/items/*.yml`, `magic/recipes/*.yml`, `magic/engravings/*.yml`, and `lang/*.lang`.

---

## Plugin Configuration (config.yml)

Located at `plugins/Alkatraz/config.yml`:

```yaml
# Update Checker
check_updates: true

# Determines how much info is logged.
# Allowed values: low, normal, high, very_high, debug
verbose: normal

# The amount of stat points a player starts with. DEFAULT: 5
default_stat_points: 5

# The amount of stat reset tokens a player starts with. DEFAULT: 1
default_reset_tokens: 1

# How much affinity you gain from investing 1 stat point. DEFAULT: 10
affinity_per_point: 10

# How much resistance you gain from investing 1 stat point. DEFAULT: 10
resistance_per_point: 10

# Diminishing-returns exponent applied to invested stat points.
# affinity = affinity_per_point * points ^ affinity_exponent. DEFAULT: 0.65
affinity_exponent: 0.65
# Same formula for resistance. DEFAULT: 0.65
resistance_exponent: 0.65

# The delay (ticks) of spawning the magic circle particles. DEFAULT: 10
circle_ticks: 10

# Unused at the moment, but keep false, otherwise some names/titles will appear weird.
resource_pack_override: false

# Whether to show the first-join tutorial to new players
first_join_tutorial: true

# Spellbook circle weights (rarity in random spellbooks)
spellbook:
  circle_weights:
    circle_1: 10000
    circle_2: 5000
    circle_3: 2500
    circle_4: 1250
    circle_5: 750
    circle_6: 375
    circle_7: 150
    circle_8: 75
    circle_9: 30

# Magic Stone drops from magic mobs
magic_stone:
  base_drop_chance: 0.75
  looting_bonus: 0.10

# Villager spellbook trading
villager_trading:
  enabled: true
  chance_two_trades: 20
  chance_one_trade: 40
  max_trades_per_villager: 2
  trade_max_uses: 3
  tiers:
    1:
      emerald_min: 4
      emerald_max: 7
      stone_min: 1
      stone_max: 1
    2:
      emerald_min: 8
      emerald_max: 13
      stone_min: 1
      stone_max: 2
    3:
      emerald_min: 14
      emerald_max: 21
      stone_min: 2
      stone_max: 3
    4:
      emerald_min: 22
      emerald_max: 31
      stone_min: 3
      stone_max: 5
    5:
      emerald_min: 32
      emerald_max: 47
      stone_min: 5
      stone_max: 8

# Imbuing system -- converts vanilla tools/weapons/armor into magic items
# using magic stones in a crafting table
imbuing:
  # Stone cost per tier (tier determined by material). DEFAULT: 1-5
  stone_costs:
    1: 1
    2: 2
    3: 3
    4: 4
    5: 5

# Recipe unlock notifications
recipes:
  unlock_check_interval_ticks: 60  # How often (ticks) the passive unlock sweep runs
  unlock_notifications:
    chat: true
    title: true
    actionbar: false
    sound: true
    particles: true

# PlaceholderAPI integration settings
placeholders:
  leaderboard:
    enabled: true
    refresh_interval_minutes: 5
    max_entries: 10

# Focus system (FocusConfig). Gates, regen, penalties and the bossbar are disabled when enabled:false.
focus:
  enabled: true
  max_focus: 250
  regen_base: 2.0
  regen_growth_factor: 1.5
  regen_max: 25.0
  movement:
    penalty_per_speed: 0.02
    max_penalty_ratio: 0.55
  damage:
    factor: 1.0
  low_health:
    threshold: 6.0
    multiplier: 0.5

# Particle performance (ParticleConfig).
particles:
  enabled: true
  dense_radius: 12
  max_radius: 32
  min_scale: 0.25
  caster_full_density: true

# ==============================
# Combat
# ==============================
combat:
  # Multiplier applied to spell damage dealt to boss entities. 1.0 disables the guard.
  boss_damage_multiplier: 0.6

# ==============================
# Magic mobs
# ==============================
mobs:
  strength_scaling:
    enabled: true
    # Half-extent of the box scanned for nearby players at spawn.
    radius: 50
    affinity_factor: 0.25
    resistance_factor: 0.25
```

One optional key is not shipped in the default `config.yml`: `language` (default `english`), the language file stem under `plugins/Alkatraz/language/`. Add it only if you install an extra language file.

---

## Spell Configuration

Spells are configured in `plugins/Alkatraz/spells/<spell_id>.yml`. Each file defines:

```yaml
id: 'fireball'
enabled: true              # Set to false to disable a spell
element: 'FIRE'            # NONE means damage scales only with magic damage
code: 'LLLLL'              # 5-character cast code (R/L/S)
level: 1                   # Magic circle required to cast
required_focus: 20
cooldown: 4                # Seconds
cast_time: 0.5             # Seconds
mana_cost: 15
maximum_mastery: 100
power: 3.0                 # Base damage
role: 'BURST'              # What the spell is judged on (used by SpellBudgetTest)
mastery_bar_color: 'RED'
gui_item: 'FIRE_CHARGE'
gui_custom_model_data: 4102
cast_sound: 'ITEM_FIRECHARGE_USE'
```

Type-specific fields (e.g., `max_hitpoints`, `base_heal`, `radius`, `duration`, `damage_per_tick`, `pull_strength`) vary by spell. Spell display names and descriptions are **not** in these files: they come from the language files (`spells.<id without underscores>.name` / `spells.<id without underscores>.description`).

---

## Spell Options

Spell options are configured in `plugins/Alkatraz/spells/<spell_id>_options.yml`. Example:

```yaml
options:
  speed:
    description: "Adjust fireball velocity"
    icon: FEATHER
    default_index: 1

    values:
      slow:
        display_name: "Slow"
        description: "Slower projectile"
        icon: SOUL_SAND
        value_type: double
        value: 0.3
        impacts:
          - type: stat_modifier
            stat: projectile_speed
            value: 0.3
            modifier: SET
```

Option values can have:

-   **requirements** -- Conditions to unlock the value (circle level, mastery, permission)
-   **impacts** -- Effects when the value is selected (stat modifiers, mana cost changes, tags)

### Player-versus-player damage cap

Damaging spells can declare `pvp_damage_cap` in their `*_options.yml` files. It is the per-spell ceiling on health damage that spell may deal to another player; PvE damage is unaffected. The value is defined per spell in that spell's own options file.

| Spell options file | Default |
|--------------------|---------|
| `dragons_wake_options.yml` | 4.0 HP |
| `abyssal_dominion_options.yml` | 6.0 HP |
| `phoenix_reprieve_options.yml` | 4.0 HP (health floor) |
| `riptide_convoy_options.yml` | 2.0 HP |
| `infernal_sovereignty_options.yml` | 12.0 HP |
| `starfall_crucible_options.yml` | 9.0 HP |
| `titans_causeway_options.yml` | 9.0 HP |

Domain spells additionally define per-element PvP caps in `spells/domains.yml`.

### Requirement Types

| Type | Description |
|------|-------------|
| `number_stat` | Requires a stat to meet a minimum value (e.g., circleLevel >= 2) |
| `boolean_stat` | Requires a boolean stat to be true |
| `permission` | Requires a Bukkit permission node |
| `option_value` | Requires another option to have a specific value |
| `composite` | AND/OR combination of requirements |
| `arcane_knowledge` | Requires minimum arcane knowledge |
| `research` | Requires completed research |
| `spell_mastery` | Requires mastery of a specific spell |
| `spell_discovered` | Requires a specific spell to be discovered |
| `mastered_spell_count` | Requires N mastered spells of a given circle |
| `xp_level` | Requires a minimum XP level |
| `playtime` | Requires a minimum playtime |
| `world` | Requires being in a specific world |
| `recipe_unlocked` | Requires a recipe to be unlocked |

### Impact Types

| Type | Description |
|------|-------------|
| `stat_modifier` | Modifies a spell stat (ADD/MULTIPLY/SET) |
| `mana_cost` | Changes mana cost |
| `tag` | Applies a tag to the spell |
| `cast_modifier` | Applies attribute/stat/potion effect during cast |
| `cooldown` | Modifies the spell cooldown |

---

## Progression Configuration

`plugins/Alkatraz/progression.yml` defines circle requirements and rewards:

```yaml
arcane_knowledge:
  sources:
    spell_cast:
      enabled: true
      amount: 1
      circle_amounts:       # Bonus per caster circle level
        0: 1
        1: 2
        2: 4
        3: 7
        4: 14
        5: 26
        6: 50
        7: 94
        8: 179
        9: 340

# Mana recovers by this percentage of the maximum pool every second.
mana:
  regeneration_percent: 1.0

research_points:
  sources:
    mastery_max:
      enabled: true
      amount: 10
    magic_mob_kill:
      enabled: true
      amount: 3
    circle_up_bonus:
      enabled: true
      amount: 130

circle:
  auto_advance: true
  levels:
    1:
      stat_points: 5
      max_mana: 200
      max_focus: 110
      mana_regeneration: 1
      magic_affinity: 2
      magic_resistance: 1
      requirements:
        - type: arcane_knowledge
          amount: 300
        - type: spell_mastery
          spell: magic_missile
          mastery: 250
          description: "Requires max mastery Magic Missile"
```

The file also ships a top-level `multipliers:` block (`global: 1.0`, `worlds: {}`, `groups: {}`) scaling arcane knowledge/research gains per world or progression group; the groups named there are what the `group` booster scope targets.

---

## Magic Item Configuration

Items are defined in YAML files under `magic/items/`:

```yaml
key: alkatraz:reinforced_wand   # Required, namespaced
material: BLAZE_ROD
custom_model_data: 1002
display_name: '&r&fReinforced Wand'
lore:
  - '&7A reinforced wand capable of'
  - '&7holding engraved upgrades.'
max_engravings: 2
components:
  - alkatraz:wand
  - alkatraz:mana_container
attributes:
  alkatraz:spell_power: 10
  alkatraz:max_circle: 5
  alkatraz:cast_time_multiplier: 0.8
triggers:
  - trigger: on_equip
    conditions:
      - type: always
    effects:
      - type: potion_effect
        effect: HASTE
        duration_ticks: 200
        amplifier: 0
```

Item files do not define crafting recipes -- recipes live in `magic/recipes/<id>.yml` (see Recipe Configuration below). For example, the wand above is crafted by:

```yaml
# magic/recipes/reinforced_wand.yml
recipe:
  shape:
    - "  I"
    - " M "
    - "S  "
  ingredients:
    I: IRON_INGOT
    M: MAGIC_STONE
    S: STICK
```

---

## Engraving Configuration

Engravings are defined in `magic/engravings/<engraving_id>.yml`:

```yaml
key: frost_rune
allowed_item_types:
  - sword
  - axe
  - wand
triggers:
  - on_damage_dealt
  - on_kill
item:
  material: ICE
  custom_model_data: 3002
  display_name: '&bFrost Rune'
  lore:
    - '&7&oA shard of eternal ice, humming with cold.'
    - '&7&oApplies slowness effect to targets.'
attributes:
  alkatraz:water_affinity: 10
effects:
  - type: potion_effect
    effect: SLOWNESS
    duration_ticks: 100
    amplifier: 1
recipe:
  shape:
    - " I "
    - "SMS"
    - " M "
  ingredients:
    M: alkatraz:magic_stone
    I: ICE
    S: SNOWBALL
```

---

## Recipe Configuration

Recipes are defined in YAML files under `magic/recipes/`. Each recipe targets one crafting station (`type`) and can be gated behind requirements and permissions.

```yaml
definition: alkatraz:reinforced_wand   # Required. Magic item key (alias: id)
type: shaped                           # shaped | shapeless | furnace | blast_furnace |
                                       # smoker | campfire | brewing | smithing |
                                       # stonecutter | anvil | custom
result:
  item: BLAZE_ROD                      # Material name, or a magic item key
  amount: 1
display_name: 'Reinforced Wand'        # Optional GUI/notification name
override_vanilla: false                # Remove the conflicting Bukkit recipe with this key
hidden_when_locked: false              # Hide this recipe in the Recipe Manager until unlocked (players with alkatraz.recipes.view.locked still see it)
experience: 0                          # Cooking experience default
cooking_time: 0                        # Cooking time default (native recipes use 200 if <= 0)
permissions:
  - some.permission.node               # Optional: gates crafting on a permission
unlock:
  message: '&dYou unlocked a powerful wand!'  # Optional per-recipe unlock message
requirements:
  - type: number_stat
    stat: circleLevel
    minimum: 5
    description: "Requires Circle Level 5"
```

### Ingredients

A single-character key in a shaped recipe (or an entry in a shapeless list) resolves to an ingredient:

| Form | Example | Description |
|------|---------|-------------|
| Material name | `M: MAGIC_STONE` or `- MAGIC_STONE` | A vanilla material |
| Type | `type:log` or `"type:log"` | Every material of an item type |
| Tag | `tag:minecraft:logs` or `"tag:minecraft:logs"` | A vanilla material tag |
| Magic item | `alkatraz:magic_stone` | An exact magic item (matched by definition key) |

### Station-specific fields

Station recipes use a section named after the type (or top-level `input` for cooking):

```yaml
# FURNACE / BLAST_FURNACE / SMOKER / CAMPFIRE
furnace:
  input: IRON_ORE
  experience: 0.7
  cooking_time: 200

# BREWING (potion input + brewing ingredient)
brewing:
  input: AWKWARD_POTION
  ingredient: MAGMA_CREAM

# SMITHING
smithing:
  base: DIAMOND_CHESTPLATE
  addition: NETHERITE_INGOT

# ANVIL
anvil:
  base: DIAMOND_SWORD
  addition: ENCHANTED_BOOK

# STONECUTTER
stonecutter:
  input: STONE
```

### Shaped vs Shapeless

Shaped recipes use a `shape` list plus an `ingredients` map of single characters:

```yaml
type: shaped
shape:
  - " L "
  - "IBI"
  - " S "
ingredients:
  L: LAPIS_LAZULI
  I: IRON_INGOT
  B: BLAZE_ROD
  S: STICK
```

Shapeless recipes use a plain list:

```yaml
type: shapeless
ingredients:
  - OAK_LOG
  - type:log
  - MAGIC_STONE
```

### Requirements

See [Recipes](https://github.com/NagasonicDev/Alkatraz/wiki/Recipes#requirements) for the full list of built-in requirement types. Recipes with requirements are **locked** until the player unlocks them (via the GUI, `/recipes unlock`, or automatic evaluation). See [Crafting Gating](https://github.com/NagasonicDev/Alkatraz/wiki/Recipes#crafting-gating) for station-specific behavior.

---

## Set Bonuses

Set bonuses are defined in `magic/set_bonuses.yml`:

```yaml
set_bonuses:
  ember:            # Set name
    2:              # Number of equipped pieces required
      alkatraz:fire_affinity: 2
      alkatraz:max_mana: 15
    4:
      alkatraz:fire_affinity: 5
      alkatraz:spell_power: 0.5
      alkatraz:max_mana: 30
```

---

## Item Types

Item type categories are defined in `magic/item_types.yml`. These determine which equipment slot an item can occupy. `mace` and `artifact` are empty lists by default; add materials to populate them.

```yaml
types:
  wand:
    - STICK
    - BLAZE_ROD
    - END_ROD
  mace: []       # Empty by default
  artifact: []   # Empty by default; add materials to populate
```

---

## Texture Pack (texturepack.yml)

Separate file `plugins/Alkatraz/texturepack.yml`. Custom model data and ASCII codes live here; resource-pack auto-download settings:

```yaml
resource_pack:
  enabled: false
  url: ""                                    # Download URL
  hash: ""                                   # SHA-1 hash for verification
  prompt: "Alkatraz Texture Pack"            # Prompt title
```

(The loader only reads `enabled`, `url`, `hash`, and `prompt` -- there is no `message` key.) Other top-level sections in `texturepack.yml` cover ASCII codes, custom model data, GUI items, research node icons/arrows, and connector textures.

---

## Loot Configuration

Loot tables and spellbook drop rates are configured in `plugins/Alkatraz/loot.yml`:

```yaml
loot:
  loot_multiplier: 1.0    # Global multiplier for all loot weights

  chest_loot:
    enabled: true
    common:
      spellbook_weight: 100
      spellbook_1_2_weight: 30
      filler_weight: 100
      max_items: 5
    dungeon:
      spellbook_1_2_weight: 80
      spellbook_1_3_weight: 60
      spellbook_2_4_weight: 20
      max_items: 1
    nether:
      fire_element_weight: 100
      spellbook_2_4_weight: 50
      spellbook_4_6_weight: 20
      max_items: 1
    end:
      spellbook_2_4_weight: 100
      spellbook_4_6_weight: 80
      spellbook_6_9_weight: 40
      air_element_weight: 60
      max_items: 2

  structure_loot:
    enabled: true
    desert_pyramid:
      fire_element_weight: 100
      spellbook_2_4_weight: 40
    ocean_ruins:
      water_element_weight: 100
      spellbook_1_3_weight: 50
    stronghold:
      spellbook_2_4_weight: 100
      spellbook_4_6_weight: 60
      dark_element_weight: 40
    woodland_mansion:
      dark_element_weight: 100
      spellbook_2_4_weight: 80

  mob_drops:
    enabled: true
    zombie:
      spellbook_weight: 100
      filler_weight: 1900
    # ... more mobs ...

  fishing:
    enabled: true
    random_spellbook_weight: 40
    water_element_weight: 50
    air_element_weight: 30
    light_element_weight: 20

  piglin_bartering:
    enabled: true
    fire_element_weight: 60
    random_spellbook_weight: 40
    nothing_weight: 900
```

Element spellbook circle caps and per-source `enabled` flags (`loot.chest_loot.enabled`, each chest tier `enabled`, `structure_loot.<structure>.enabled`, `mob_drops.<mob>.enabled`, `fishing.enabled`, `piglin_bartering.enabled`) are also supported (examples below are abridged). `loot.yml` ships an `element_book_caps` block bounding random element spellbook circles per source:

```yaml
loot:
  element_book_caps:   # Must stay nested under loot:
    chest:
      nether: 6
      end: 9
    mob:
      blaze: 3
      enderman:
        dark: 4
        air: 4
    fishing:
      water: 7
      air: 7
      light: 7
```

See [Spellbooks & Loot](Spellbooks-and-Loot) for full details on loot sources and drop chances.

---

## Mob Configuration

Mob resistances and spell lists are in `plugins/Alkatraz/mobs/<mob>.yml`. A mob may also have a paired AI brain file at `plugins/Alkatraz/brains/<mob>.yml` (goal lists, sensors, memory); most mobs use the simple flat goal list, and only some brains use the full task/sensor/memory format -- see [Mobs](Mobs):

```yaml
# Simple mob
fire_resistance:  -40.0
water_resistance: 0.0
earth_resistance: 40.0
fire_affinity: 0.0
# ... one affinity/resistance pair per element (missing keys default to 0) ...
spells: []

# Replacement mob (spawns instead of vanilla)
replaces: zombie
spawn_chance: 5              # 5% -- a fraction (0.05) means the same
spawn_reasons:
  - NATURAL
max_health: 28.0             # Replacement mob only
attack_damage: 7.0           # Replacement mob only
knockback_resistance: 0.8    # Replacement mob only (optional)
# ... resistances ...
spells:
  - fireball
```

---

## Research Configuration

Research nodes are defined in `plugins/Alkatraz/research.yml`. Each node has:

-   `display_name` -- Colored name (falls back to the node id when omitted)
-   `description` -- Flavour text shown in the node's menu
-   `category` -- One of: magic, fire, water, earth, air, light, dark
-   `icon` -- Material
-   `research_points_cost` -- Cost to unlock
-   `position` -- Grid position in the research tree
-   `parents` -- Prerequisite nodes
-   `objectives` -- Tasks to complete (event type, amount, optional filters)
-   `rewards` -- Bonuses granted on completion
-   `unlocks` -- Text describing what the node unlocks
-   `visibility` -- `hidden_until_available` controls if locked nodes are visible
