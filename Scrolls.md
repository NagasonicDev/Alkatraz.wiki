> [!WARNING]
> Scrolls are currently **not obtainable** and **do not function** as intended in Alkatraz. They are listed on wiki pages for reference only — do not rely on them.

# Scrolls

Scrolls are single-use consumable items that cast a specific spell when used. They are equipped in the off-hand slot and consumed upon activation.

---

## Available Scrolls

| Scroll | Spell ID | Element | Description |
|--------|----------|---------|-------------|
| **Scroll of Fireball** | `fireball` | Fire | A blazing scroll containing the secrets of fire magic. |
| **Scroll of Magic Missile** | `magic_missile` | Arcane | A basic scroll for the aspiring arcane archer. |
| **Scroll of Earth Spike** | `earth_spike` | Earth | A sturdy scroll etched with the strength of the earth. |
| **Scroll of Air Burst** | `air_burst` | Air | A crackling scroll holding the force of the wind. |
| **Scroll of Healing** | `heal` | Light | A soothing scroll imbued with restorative magic. |

---

## Scroll Mechanics

### Usage
1. Equip the scroll in your **off-hand** slot
2. Activate the scroll to cast its associated spell
3. The scroll is consumed upon use

### Components
All scrolls have the `scroll` component, which marks them as single-use consumables.

### Spell Reference
Each scroll references a spell by `spell_id`. The scroll casts the exact spell defined in the spell registry, using the scroll's inherent power.

---

## Scroll Details

### Scroll of Fireball
> *A blazing scroll containing the secrets of fire magic.*

- **Material**: Paper
- **Spell**: `fireball`
- **Element**: Fire

### Scroll of Magic Missile
> *A basic scroll for the aspiring arcane archer.*

- **Material**: Paper
- **Spell**: `magic_missile`
- **Element**: Arcane

### Scroll of Earth Spike
> *A sturdy scroll etched with the strength of the earth.*

- **Material**: Paper
- **Spell**: `earth_spike`
- **Element**: Earth

### Scroll of Air Burst
> *A crackling scroll holding the force of the wind.*

- **Material**: Paper
- **Spell**: `air_burst`
- **Element**: Air

### Scroll of Healing
> *A soothing scroll imbued with restorative magic.*

- **Material**: Paper
- **Spell**: `heal`
- **Element**: Light

---

## Crafting

Scrolls are crafted using paper as the base material. Each scroll requires specific reagents corresponding to its spell's element. Scrolls are consumable -- once used, they must be crafted again.
