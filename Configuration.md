# Configuration

This page is for server administrators who want to configure Alkatraz.

---

## Plugin Configuration (config.yml)

Located at `plugins/Alkatraz/config.yml`:

```yaml
# Update Checker
check_updates: true

# Additional Debugging messages
debug: true

# The amount of stat points a player starts with. DEFAULT: 5
default_stat_points: 5

# The amount of stat reset tokens a player starts with. DEFAULT: 1
default_reset_tokens: 1

# How much affinity you gain from investing 1 stat point. DEFAULT: 10
affinity_per_point: 10

# How much resistance you gain from investing 1 stat point. DEFAULT: 10
resistance_per_point: 10

# The delay (ticks) of spawning the magic circle particles. DEFAULT: 10
circle_ticks: 10

# Unused - keep false
resource_pack_override: false
```

---

## Spell Configuration

Spells are configured in `plugins/Alkatraz/spells/<spell_id>.yml`. Each file defines:

```yaml
id: 'fireball'
display_name: '&6Fireball'
description:
  - '&7A small ball of fire that can be shot'
  - '&7at an enemy.'
enabled: true              # Set to false to disable a spell
element: 'FIRE'
code: 'LLLLL'              # 5-character cast code (R/L/S)
level: 1
cooldown: 3                # Seconds
cast_time: 0.5             # Seconds
mana_cost: 15
maximum_mastery: 100
power: 2                   # Base damage
mastery_bar_color: 'RED'
gui_item: 'FIRE_CHARGE'
```

Type-specific fields (e.g., `power`, `max_hitpoints`, `base_heal`, `radius`, `duration`) vary by spell.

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
- **requirements** -- Conditions to unlock the value (circle level, mastery, permission)
- **impacts** -- Effects when the value is selected (stat modifiers, mana cost changes, tags)

### Requirement Types

| Type | Description |
|------|-------------|
| `number_stat` | Requires a stat to meet a minimum value (e.g., circleLevel >= 2) |
| `boolean_stat` | Requires a boolean stat to be true |
| `permission` | Requires a Bukkit permission node |
| `option_value` | Requires another option to have a specific value |
| `composite` | AND/OR combination of requirements |

### Impact Types

| Type | Description |
|------|-------------|
| `stat_modifier` | Modifies a spell stat (ADD/MULTIPLY/SET) |
| `mana_cost` | Changes mana cost |
| `tag` | Applies a tag to the spell |
| `cast_modifier` | Applies attribute/stat/potion effect during cast |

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
        # ...

research_points:
  sources:
    spell_cast:
      enabled: true
      amount: 1
    mob_kill:
      enabled: true
      amount: 3

circle:
  auto_advance: true
  levels:
    1:
      stat_points: 5
      max_mana: 200
      mana_regeneration: 2
      requirements:
        - type: arcane_knowledge
          amount: 300
        - type: spell_mastery
          spell: magic_missile
          mastery: 250
```

---

## Mob Configuration

Mob resistances and spell lists are in `plugins/Alkatraz/mobs/<mob>.yml`:

```yaml
# Simple mob
fire_resistance:  -40.0
water_resistance: 0.0
earth_resistance: 40.0
# ...
spells: []

# Replacement mob (spawns instead of vanilla)
replaces: zombie
spawn_chance: 5              # Percentage
spawn_reasons:
  - NATURAL
# ... resistances ...
spells:
  - fireball
```

---

## Wand Configuration

Wands are defined in `plugins/Alkatraz/wands/<wand>.yml`:

```yaml
id: 'wooden_wand'
item_name: '&r&fWooden Wand'
material: STICK
lore:
  - '&7A plain old wand.'
  - ''
circle_limit: 2
power: 1
cast_time: 1
fire_damage: 0
air_damage: 0
water_damage: 0
earth_damage: 0
light_damage: 0
dark_damage: 0
recipe:
  shape:
    - '   '
    - ' L '
    - 'S  '
  values:
    - 'L:LAPIS_LAZULI'
    - 'S:STICK'
```

---

## Research Configuration

Research nodes are defined in `plugins/Alkatraz/research.yml`. Each node has:

- `display_name` -- Colored name
- `category` -- One of: magic, fire, water, earth, air, light, dark
- `icon` -- Material
- `research_points_cost` -- Cost to unlock
- `position` -- Grid position in the research tree
- `parents` -- Prerequisite nodes
- `objectives` -- Tasks to complete (event type, amount, optional filters)
- `rewards` -- Bonuses granted on completion
- `visibility` -- `hidden_until_available` controls if locked nodes are visible
