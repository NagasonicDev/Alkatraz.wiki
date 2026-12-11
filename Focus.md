# Focus

Focus is a resource mages must manage in order to cast spells. You need enough focus to begin a cast, and you must maintain that focus for the entire cast — otherwise the spell is cancelled.

Focus is **not consumed** when you cast. It acts as a **threshold**: your current focus must be at or above a spell's required focus to cast it, and dropping below that threshold mid-cast cancels the spell.

---

## How Focus Works

- You start with **100 focus** and a **100 maximum focus**.
- Each spell has a **required focus**. If your current focus is below it, you cannot cast (an action bar message appears and the cast fails).
- Focus **regenerates** over time (faster the longer you stand still) and **drops** while you move and when you take damage.
- Casting **pauses** focus regeneration. If your focus drops below a spell's required focus while casting, the spell is **cancelled** and no mana is refunded.

---

## Focus Regeneration

While standing still, focus regenerates every second. The regeneration rate is **exponential**, based on how long you have been stationary:

```
focusRate = min(regenBase x growthFactor^stationarySeconds, regenMax)
```

| Setting | Default | Description |
|---------|---------|-------------|
| `regen_base` | 2.0 | Base focus regained per second |
| `regen_growth_factor` | 1.5 | Multiplies the rate each second spent stationary |
| `regen_max` | 25.0 | Cap on focus gained per second |
| `max_focus` | 250 | Absolute cap on maximum focus |

Key regeneration rules:

- The exponential bonus only builds while **standing still** (stationary time is capped at 60 seconds); while moving, only the base rate applies and the movement penalty lowers your effective maximum.
- Regeneration **pauses while casting**.
- Below **3 hearts (6 HP)**, regeneration is **halved**.

---

## Losing Focus

Focus drops in two ways:

### Movement

While moving, focus drops based on your **speed** — running, falling, and rising all drain focus (vertical movement counts at half the weight of horizontal movement). The faster you move, the faster focus drains.

The penalty is a **fixed amount** computed against a base of 100 focus — it does not scale with your max focus, so running drains the same absolute amount of focus at any circle (and is less punishing proportionally the higher your focus is).

```
penaltyRatio = min(speed x penalty_per_speed, max_penalty_ratio)
penalty = 100 x penaltyRatio x 2
```

| Setting | Default | Description |
|---------|---------|-------------|
| `movement.penalty_per_speed` | 0.02 | Penalty ratio per unit of speed |
| `movement.max_penalty_ratio` | 0.55 | Maximum penalty ratio before the ×2 multiplier (55%) |

You keep the movement penalty until you have been still for **more than 0.5 seconds**, at which point it resets and your focus cap returns to full. The check runs on the one-second regeneration tick, so the reset can take up to about 1.5 seconds to happen.

While you are **channeling** a Circle 6+ spell, neither movement nor damage drains Focus — moving or taking damage interrupts the channel instead.

### Damage

When you take damage, focus is lost proportional to the damage taken:

```
focusLoss = maxFocus x damageFactor x (damage / maxHealth)
```

| Setting | Default | Description |
|---------|---------|-------------|
| `damage.factor` | 1.0 | Scales how much focus is lost on damage |

---

## Low Health

Below **3 hearts** (`threshold`, default 6 HP), your focus regeneration is **halved**:

| Setting | Default | Description |
|---------|---------|-------------|
| `low_health.threshold` | 6.0 | Health threshold (3 hearts) |
| `low_health.multiplier` | 0.5 | Focus rate multiplier below the threshold |

---

## Focus Boss Bar

While holding a **wand** or a **grimoire** (or while the spell hotbar is active), a boss bar displaying your current focus appears above your hotbar.

- The **title** shows `Focus <current>/<max>` (e.g. `Focus 120/150`).
- The **bar color** reflects how much focus you have, measured against your maximum:
  - **Green** — at or above 50%
  - **Yellow** — between 25% and 50%
  - **Red** — below 25%

---

## Required Focus Per Spell

Each spell demands a minimum focus to cast. You must be at or above this value to begin casting, and you must maintain it for the whole cast.

| Circle | Spell | Required Focus |
|--------|-------|----------------|
| 0 | Magic Missile | 0 |
| 1 | Air Burst | 20 |
| 1 | Earth Throw | 20 |
| 1 | Fireball | 20 |
| 1 | Light Bolt | 20 |
| 1 | Water Sphere | 20 |
| 2 | Air Blades | 40 |
| 2 | Buff | 40 |
| 2 | Debuff | 40 |
| 2 | Detect | 40 |
| 2 | Earth Spike | 40 |
| 2 | Fire Blast | 40 |
| 2 | Lesser Heal | 40 |
| 2 | Stealth | 40 |
| 2 | Swift | 40 |
| 2 | Water Pulse | 40 |
| 2 | Wind Vortex | 40 |
| 3 | Barrier | 65 |
| 3 | Dark Tendrils | 65 |
| 3 | Disguise | 65 |
| 3 | Dispel | 65 |
| 3 | Fire Wall | 65 |
| 3 | Geyser | 65 |
| 3 | Heal | 65 |
| 3 | Tremor | 65 |
| 3 | Updraft | 65 |
| 4 | Blink | 90 |
| 4 | Earthen Wall | 90 |
| 4 | Flaming Volley | 90 |
| 4 | Light Buff | 90 |
| 4 | Summon Zombies | 90 |
| 4 | Whirlpool | 90 |
| 4 | Wind Barrier | 90 |
| 5 | Emberforge | 115 |
| 5 | Runic Survey | 115 |
| 5 | Sanctuary Bloom | 115 |
| 5 | Skyglass Glide | 115 |
| 5 | Soul Lantern | 115 |
| 5 | Stonebridge | 115 |
| 5 | Undertow Veil | 115 |
| 6 | Beacon of Accord | 135 |
| 6 | Foldstep | 135 |
| 6 | Phoenix Reprieve | 135 |
| 6 | Quarryheart | 135 |
| 6 | Riptide Convoy | 135 |
| 6 | Skyhook | 135 |
| 6 | Wraithbound Retinue | 135 |
| 7 | Dawn Chorus | 144 |
| 7 | Dragons Wake | 144 |
| 7 | Leviathans Passage | 144 |
| 7 | Stone Bastion | 144 |
| 7 | Tempest Road | 144 |
| 7 | Veil of the Unseen Court | 144 |
| 7 | Wayfarers Call | 144 |
| 8 | Chronicle Anchor | 153 |
| 8 | Eventide Collapse | 153 |
| 8 | Eye of the Firmament | 153 |
| 8 | Leviathans Wake | 153 |
| 8 | Starfall Crucible | 153 |
| 8 | Tectonic Verdict | 153 |
| 8 | Worldtree Beacon | 153 |
| 9 | Primordial Bastion | 161 |
| 9 | Empyrean Ascendance | 161 |
| 9 | Celestial Expanse | 161 |
| 9 | Umbral Oblivion | 161 |
| 9 | Abyssal Dominion | 161 |
| 9 | Infernal Sovereignty | 161 |
| 9 | World Gate | 161 |

> **Note:** Required focus is a **gate**, not a cost. Casting does not consume focus; it only requires that your current focus be high enough.

---

## Increasing Maximum Focus

Your maximum focus grows through **circles** and **research**:

| Source | Max Focus |
|--------|-----------|
| Base (Circle 0) | 100 |
| Circle 1 | 110 |
| Circle 2 | 120 |
| Circle 3 | 130 |
| Circle 4 | 140 |
| Circle 5 | 150 |
| Circle 6 | 160 |
| Circle 7 | 170 |
| Circle 8 | 180 |
| Circle 9 | 190 |
| Research: Awakened Focus | +20 |
| Research: Focus Discipline | +10 |

Advancing to **Circle 4** also requires the **Awakened Focus** research.

The absolute cap on maximum focus is **250** (set by `focus.max_focus` in `config.yml`).

---

## Placeholders

See [PlaceholderAPI](PlaceholderAPI) for full documentation. Focus placeholders:

| Placeholder | Description |
|-------------|-------------|
| `%alkatraz_focus_value%` | Current focus |
| `%alkatraz_focus_max%` | Maximum focus |
| `%alkatraz_focus_percent%` | Focus as a percentage (0-100) |

---

## Configuration

The whole Focus system can be tuned in `config.yml` under the `focus:` block. See [Configuration](Configuration) for details.

`focus.enabled` (default `true`) is the master switch. Setting it to `false` disables the required-focus gate, regeneration, the movement and damage penalties, and the focus boss bar.
