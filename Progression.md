# Progression & Circles

The Magic Circle system is Alkatraz's core progression path. Each circle unlocks more powerful spells and increases your magical capacity.

---

## Overview

Progress by accumulating **Arcane Knowledge** (gained from casting spells) and meeting circle-specific requirements. Circles 4-8 have no Arcane Knowledge gate; their other requirements still apply. By default (`circle.auto_advance: true` in `progression.yml`), you advance automatically as soon as you meet a circle's requirements on gaining Arcane Knowledge — no menu visit needed. You can also check and advance manually at the **Arcane Table**.

### How to Advance

1.  Right-click an **Enchanting Table**.
2.  Select **"Arcane Table"** from the choice menu.
3.  Click **"Progression"** (Nether Star).
4.  Circles 1-9 are shown as colored glass panes:
    -   **Green** -- Completed
    -   **Yellow** -- Working towards (the next circle; its lore says "Click for details" until the requirements are met)
    -   **Red** -- Locked
5.  Click a yellow pane to see its requirements. Advancement itself is automatic by default.

---

## Circle Levels

| Circle | Max Mana | Mana Regen/s | Stat Points | Magic Affinity | Magic Resistance | Arcane Knowledge Required |
|--------|----------|-------------|-------------|----------------|-----------------|--------------------------|
| 0 | 100 | 2.0 | 0 | 0 | 0 | -- |
| 1 | 200 | 3.0 | 5 | 2 | 1 | 300 |
| 2 | 400 | 5.0 | 5 | 3 | 2 | 1,040 |
| 3 | 800 | 9.0 | 7 | 6 | 4 | 2,636 |
| 4 | 1,250 | 13.5 | 10 | 9 | 7 | None |
| 5 | 2,000 | 21.0 | 10 | 13 | 10 | None |
| 6 | 2,750 | 28.5 | 15 | 18 | 14 | None |
| 7 | 4,000 | 41.0 | 15 | 24 | 18 | None |
| 8 | 7,500 | 76.0 | 20 | 30 | 24 | None |
| 9 | 10,000 | 101.0 | 25 | 37 | 30 | 50,000 |

Mana regeneration is **1% of your maximum mana per second plus 1 flat mana** (`mana.regeneration_percent` and each circle's `mana_regeneration`, both in `progression.yml`). The column above shows the resulting total; the flat value is what the circle-up menu displays as the reward.

---

## Circle Requirements

### Circle 0 > 1

-   300 Arcane Knowledge
-   Max Mastery Magic Missile (250 mastery)
-   New capabilities: elemental bolts — burst with air, throw earth, fire a fireball, cast a light bolt, and form a water sphere.

### Circle 1 > 2

-   1,040 Arcane Knowledge
-   1 max-mastered Circle 1 spell
-   New capabilities: blades, buffs and debuffs, detection, spikes, fire blasts, lesser healing, stealth, swiftness, water pulses, and wind vortices.

### Circle 2 > 3

-   2,636 Arcane Knowledge
-   2 max-mastered Circle 2 spells
-   New capabilities: barriers, dark tendrils, disguise, dispel, fire walls, geysers, healing, tremors, and updrafts.

### Circle 3 > 4

-   No Arcane Knowledge gate
-   3 max-mastered Circle 3 spells
-   Research: **Awakened Focus**
-   New capabilities: blink, earthen walls, flaming volleys, light buffs, zombie summoning, whirlpools, and wind barriers.

### Circle 4 > 5

-   No Arcane Knowledge gate
-   4 max-mastered Circle 4 spells
-   Research: **Ritual Geometry**
-   New capabilities: survey runes, stone bridges, forge-fire, sanctuary blooms, soul lanterns, skyglass glides, and undertow veils.

### Circle 5 > 6

-   No Arcane Knowledge gate
-   21 max-mastered spells (any circles)
-   Research: **Spellcraft Field Notes**
-   New capabilities: foldstep travel, quarry stone, phoenix reprieve, accord beacons, wraithbound retinues, skyhooks, and riptide convoys.

### Circle 6 > 7

-   No Arcane Knowledge gate
-   28 max-mastered spells (any circles)
-   Research: **Mana Conservation**
-   New capabilities: wayfarer recall, stone bastions, dragon's wake, dawn chorus, unseen veils, tempest roads, and leviathan passages.

### Circle 7 > 8

-   No Arcane Knowledge gate
-   35 max-mastered spells (any circles)
-   Research: **Disciplined Channel**
-   New capabilities: chronicle anchors, tectonic verdicts, starfall crucibles, worldtree beacons, eventide collapses, firmament flight, and leviathan wakes.

### Circle 8 > 9

-   50,000 Arcane Knowledge
-   53 max-mastered spells (any circles)
-   Research: **Depth Oath**, **Bulwark Vow**, **Storm Eye**, **Radiant Oath**, **Eclipse Compact**
-   New capabilities: world gates and elemental Domains (Primordial Bastion, Infernal Sovereignty, Empyrean Ascendance, Umbral Oblivion, Celestial Expanse, Abyssal Dominion). Domains expand radially, transform terrain temporarily, do not overlap, and dampen opposing-element effects at borders.

---

## Stat Points from Mastery

Earning max mastery on a spell grants bonus stat points based on the spell's circle level:

| Spell Level | Stat Points |
|-------------|-------------|
| 0 | 1 |
| 1 | 2 |
| 2 | 3 |
| 3 | 4 |
| 4 | 5 |
| 5 | 6 |
| 6 | 7 |
| 7 | 8 |
| 8 | 9 |
| 9 | 10 |

---

## Arcane Knowledge Sources

| Source | Amount |
|--------|--------|
| Spell Cast (Circle 0) | 1 |
| Spell Cast (Circle 1) | 2 |
| Spell Cast (Circle 2) | 4 |
| Spell Cast (Circle 3) | 7 |
| Spell Cast (Circle 4) | 14 |
| Spell Cast (Circle 5) | 26 |
| Spell Cast (Circle 6) | 50 |
| Spell Cast (Circle 7) | 94 |
| Spell Cast (Circle 8) | 179 |
| Spell Cast (Circle 9) | 340 |
