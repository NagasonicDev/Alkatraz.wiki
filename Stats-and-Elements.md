# Stats & Elements

Your magical power is defined by stats you can invest and customize.

---

## Stat Points

Earn stat points by advancing through circles and mastering spells:

| Source | Points |
|--------|--------|
| Circle 1 | 5 |
| Circle 2 | 5 |
| Circle 3 | 7 |
| Circle 4 | 10 |
| Circle 5 | 10 |
| Circle 6 | 15 |
| Circle 7 | 15 |
| Circle 8 | 20 |
| Circle 9 | 25 |
| Max Mastery (per spell) | 1-10 (based on level) |

### Viewing and Investing

1.  Run `/alkatraz stats` to open the Stats Menu.
2.  Your **Stat Points** (available) are shown at the top.
3.  Click an element (Fire, Water, Earth, Air, Light, or Dark) to invest **1 point**.
4.  Investing in an element grants **Affinity** and **Resistance** for that element.

### Resetting Stats

-   Click **"Reset Stats"** (Barrier, slot 49) to refund all invested points.
-   Each reset costs **1 Reset Token** (the cost is fixed).
-   You start with 1 reset token by default (`default_reset_tokens` in `config.yml`).

---

## Affinity

**Affinity** increases the damage of your spells for a given element.

-   Affinity has **diminishing returns**: each point is worth less than the one before. The value is `affinity_per_point x points ^ affinity_exponent`, with defaults of 10 and 0.65 in `config.yml`.
-   With the defaults: 1 point = 10 Affinity, 5 points = 28, 10 points = 45, 20 points = 70, 112 points = 215.
-   Affinity is per-element (Fire, Water, Earth, Air, Light, Dark).
-   **Magic Affinity** affects unaligned (None) spells.

---

## Resistance

**Resistance** reduces incoming damage from a given element.

-   Resistance uses the same diminishing-returns curve as Affinity (`resistance_per_point x points ^ resistance_exponent`, defaults 10 and 0.65).
-   Resistance is per-element.
-   **Magic Resistance** reduces unaligned (None) spell damage.

---

## Damage Formula

```
Final Damage = Base Damage x Wand Power x (1 + (Caster Affinity - Target Resistance) / 100)
```

-   Your Affinity increases your spell damage.
-   The target's Resistance reduces damage from your element.
-   **Spell Power** (from your wand and equipment) adds a percentage bonus: damage is multiplied by `1 + Spell Power / 100`.
-   A higher circle level does NOT directly increase damage -- only stats and equipment do.
-   Caster Affinity and target Resistance are each clamped to the range 0-215 before the difference is taken, so negative resistance never adds bonus damage.
-   Spell-specific damage modifiers from spell options are applied first, then per-spell PvP damage caps.
-   **Light amplification:** Light spells deal double damage (x2.0) to undead targets. Against other targets, the caster's Dark affinity minus Light affinity (capped at 150) can raise Light damage up to x2.5; if Dark affinity does not exceed Light affinity, there is no bonus.

---

## Elements

| Element | Color | Description |
|---------|-------|-------------|
| Fire | Orange | Aggressive, damage-over-time |
| Water | Blue | Control, knockback, area denial |
| Earth | Brown | Heavy single-target damage |
| Air | White | Mobility, positioning |
| Light | Yellow | Healing, support, buffs |
| Dark | Dark gray | Debuffs, stealth, summons |
| None | Gray | Raw magic, utility |

---

## Equipment Stats

Wands and equipment can provide additional bonuses:

-   **Spell Power** -- Percentage bonus to spell damage/effectiveness (multiplied by `1 + Spell Power / 100`)
-   **Cast Time Multiplier** -- Reduces cast time (lower = faster)
-   **Max Circle** -- Limits which circle spells the wand can cast
-   **Elemental Affinity** -- Adds flat affinity for specific elements

See [Equipment & Items](Equipment-and-Items) for details on equipment.
