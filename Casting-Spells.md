# Casting Spells

Alkatraz has two casting modes: **Code Casting** (default) and **Hotbar Mode**.

---

## Code Casting Mode

When holding a wand, you build a **5-click code** using three actions:

| Action | Symbol | Key |
|--------|--------|-----|
| **Right-click** | ◆ (R) | Right mouse button |
| **Left-click** | ◈ (L) | Left mouse button |
| **Swap hand** | ❖ (S) | F key |

### How It Works

1. Hold your wand in the main hand.
2. Input a 5-click sequence (e.g., `RRRRR`, `RLSRS`, `SSSRR`).
3. The action bar shows your current code with symbols.
4. After the 5th click, the spell matching your code is cast.
5. The code resets when you switch held items.

### Example: Casting Magic Missile

1. Hold your wand.
2. Right-click **5 times** (`RRRRR`).
3. A magic circle appears, then Magic Missile fires.

### Cast Time

Each spell has a base cast time (e.g., Magic Missile: 0.25s, Heal: 2.0s). Final cast time is:

```
castTime = wandMult × spellCastTime
```

At **max mastery**, cast time is reduced by **25%**.

### Cooldowns

Each spell has its own cooldown. Cooldowns are tracked per-spell and shown in the action bar when attempting to cast too soon.

### Mana Cost

Mana is deducted immediately when casting begins. If you don't have enough mana, the cast is cancelled with a warning. Mana cost can be modified by spell options.

---

## Hotbar Mode

Hotbar mode lets you assign spells to hotbar slots and cast with a single click.

### Activation

```
/alkatraz castmode hotbar
```

To switch back:
```
/alkatraz castmode code
```

### Configuration

1. Run `/spells` to open the Spell Menu.
2. Click **"Configure Spell Hotbar"** (Comparator icon, slot 49).
3. Click a slot (0-7) to focus it.
4. Click a spell from the pool to assign it.
5. Right-click a slot to clear it.

### Casting in Hotbar Mode

1. Hold your wand. Your inventory is replaced with the hotbar layout.
   - Slots **0-7**: Your assigned spells
   - Slot **8**: The wand (click to exit hotbar mode)
2. Right-click a spell item to cast it.
3. All inventory interactions are locked while in hotbar mode.

### Exiting Hotbar Mode

- Right-click the wand in slot 8.
- Type `/alkatraz castmode code`.
- Die (inventory is restored on respawn).

---

## Spell Codes

Here are the codes for all spells:

| Spell | Code | Level |
|-------|------|-------|
| Magic Missile | `RRRRR` | 0 |
| Fireball | `LLLLL` | 1 |
| Air Burst | `RRLLS` | 1 |
| Earth Throw | `SSRRR` | 1 |
| Water Sphere | `RRSLL` | 1 |
| Air Blades | `RLSRS` | 2 |
| Buff | `SRLSS` | 2 |
| Debuff | `LSLSS` | 2 |
| Detect | `LSLRS` | 2 |
| Fire Blast | `RRLSR` | 2 |
| Lesser Heal | `LRRSS` | 2 |
| Stealth | `SSLRS` | 2 |
| Swift | `RLLRS` | 2 |
| Water Pulse | `RSLLR` | 2 |
| Wind Vortex | `SRLRS` | 2 |
| Barrier | `RRRSL` | 3 |
| Blink | `RRRSL` | 3 |
| Dark Tendrils | `RLRLS` | 3 |
| Disguise | `RRLRS` | 3 |
| Fire Wall | `SSSRR` | 3 |
| Geyser | `LSRLS` | 3 |
| Heal | `RSRRS` | 3 |
| Tremor | `SLLRS` | 3 |
| Earthen Wall | `SSSRR` | 4 |
| Flaming Volley | `RLRRR` | 4 |
| Light Buff | `RRRLS` | 4 |
| Summon Zombies | `SRSRS` | 4 |
| Water Ball | `RRSRR` | 4 |
| Wind Barrier | `RRSSR` | 4 |
