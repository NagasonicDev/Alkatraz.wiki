> [!WARNING]
> Scrolls are currently **not obtainable** and **do not function** as intended in Alkatraz. They are listed on wiki pages for reference only — do not rely on them.

# Scrolls

Scrolls are single-use consumable items that teach (permanently unlock) a spell when right-clicked. They work similarly to spellbooks, and are consumed only when they successfully teach a spell you do not already know.

---

## Available Scrolls

| Scroll | Spell ID | Element | Description |
|--------|----------|---------|-------------|
| **Scroll of Fireball** | `fireball` | Fire | A blazing scroll containing the secrets of fire magic. |
| **Scroll of Magic Missile** | `magic_missile` | None | A basic scroll for the aspiring arcane archer. |
| **Scroll of Earth Spike** | `earth_spike` | Earth | A sturdy scroll etched with the strength of the earth. |
| **Scroll of Air Burst** | `air_burst` | Air | A crackling scroll holding the force of the wind. |
| **Scroll of Healing** | `heal` | Light | A soothing scroll imbued with restorative magic. |

---

## Scroll Mechanics

### Usage
1. Right-click the scroll from your inventory (any hand)
2. The scroll teaches you the associated spell permanently
3. The scroll is consumed only after successfully teaching the spell. If you already know the spell (or do not meet its requirements), you get a message instead and the scroll is **not** consumed.

### Components
All scrolls have the `scroll` component, which marks them as items that teach a spell on right-click.

### Spell Reference
Each scroll references a spell by `spell_id`. When used, the scroll teaches the spell defined in the spell registry, permanently unlocking it for the player.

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
- **Element**: None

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

## Obtaining Scrolls

Scrolls currently have no crafting recipes and do not appear in any shipped loot tables or villager trades. Obtain them with `/alkatraz give`, the Item Editor, or custom content added by your server.
