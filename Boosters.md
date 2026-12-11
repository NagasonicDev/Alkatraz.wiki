# Boosters

Boosters are timed multipliers that scale progression-related gains. They can be scoped to the whole server, a single world, or a group, and can run once or on a recurring schedule. Definitions live in `plugins/Alkatraz/boosters.yml`; active boosters are managed in-game with `/alkatraz booster`.

---

## Overview

- Boosters multiply progression throughput: `1.0` is normal, `2.0` doubles it, `0.5` halves it.
- A boost can be **instant** (started by an admin) or **scheduled** (recurring, wall-clock based).
- Boosts are tracked by `(scope, target)`. Only one boost occupies a slot at a time; a new start fails if the slot is already active.
- When a boost expires the previous multiplier is restored. Expired slots are pruned automatically.
- Missed scheduled runs during downtime are **skipped** (no catch-up burst) and durations are **not** paused.
- Active boosters survive `/alkatraz reload` (they stay in memory and their multipliers are re-applied) and are saved on shutdown and restored on startup.

---

## Scopes

| Scope | Target meaning |
|-------|----------------|
| `server` (alias `global`) | Whole server; target is ignored (stored empty) |
| `world` | A single world name |
| `group` | A configured progression group name |
| `player` | **Not implemented** -- rejected outright ("player boosters are not implemented yet"); a scheduled player boost never starts |

> The `/alkatraz booster` command only exposes `world` and `group` scopes; `server`/`global` are reachable through the API.

---

## Configuration (`boosters.yml`)

Located at `plugins/Alkatraz/boosters.yml`. The file is re-read on `/alkatraz reload`; invalid schedule entries are skipped (logged at debug) instead of aborting the load.

### Defaults

Applied when a booster definition omits a field:

| Key | Default |
|-----|---------|
| `defaults.type` | `progression` |
| `defaults.multiplier` | `2.0` |
| `defaults.duration_seconds` | `3600` |
| `defaults.stack_policy` | `strongest` |
| `defaults.scope` | `server` |
| `defaults.persistent` | `false` |
| `defaults.source` | `event` |
| `defaults.announce` | `true` |
| `defaults.countdown` | `true` |

### Booster definitions (`boosters:`)

Each key is a booster id. Example:

```yaml
boosters:
  double_arcane_knowledge:
    name: Double Arcane Knowledge
    type: arcane_knowledge
    multiplier: 2.0
    duration_seconds: 7200
    stack_policy: strongest
    scope: server
    source: event
    announce: true
    countdown: true
```

| Field | Type | Description |
|-------|------|-------------|
| `name` | string | Display name used in announcements (config constants suggest <= 64 chars, but this is not enforced) |
| `type` | string | Label only -- never consulted by the code. Every boost scales **both** arcane knowledge and research points, whatever the type says (shipped defaults use `progression`, `arcane_knowledge`, `research_points`) |
| `multiplier` | number | Gain multiplier (suggested range 0.1–100.0 in config constants, not enforced for schedules; `/alkatraz booster start` enforces (0, 100]) |
| `duration_seconds` | integer | How long the boost lasts (suggested range 1–2592000 in config constants, not enforced) |
| `stack_policy` | string | `replace`, `stack`, or `strongest` |
| `scope` | string | `server`, `world`, `group`, or `player` |
| `world` | string | Required when `scope: world`; the target world name |
| `source` | string | Origin label (`event`, `admin`, ...) shown in chat format |
| `announce` | boolean | Broadcast start/stop messages (see Announcements) |
| `countdown` | boolean | Announce the final 10 seconds once per second (see Announcements) |
| `persistent` | boolean | Unused -- never read anywhere; every active booster is persisted regardless |

> Definitions under `boosters:` are not started by any code yet; `/alkatraz booster start` takes its multiplier directly, and only `schedules:` are loaded automatically.

### Recurring schedules (`schedules:`)

Schedules start a boost on a wall-clock interval. Example:

```yaml
schedules:
  weekend_progression:
    booster_id: swift_progression
    scope: server
    target: progression
    multiplier: 1.5
    duration_seconds: 3600
    interval_seconds: 604800
    stack_policy: strongest
    enabled: true
```

| Field | Type | Description |
|-------|------|-------------|
| `booster_id` | string | Fallback target label (defaults to the schedule id); a matching booster definition, if any, is read for its display name and announcement flags |
| `scope` | string | Scope of the started boost |
| `scope_key` / `world` / `group` | string | Concrete scope target |
| `target` | string | Boost target label (falls back to `booster_id`/`kind`) |
| `multiplier` | number | Multiplier for this run (defaults to `1.0` if omitted) |
| `duration_seconds` | integer | Duration of each run |
| `interval_seconds` | integer | Time between runs (`0` = one-shot) |
| `stack_policy` | string | How overlapping runs are handled |
| `enabled` | boolean | Whether the schedule is active |
| `first_run_at` / `start_at` | number or epoch millis | First run time |
| `end_at` / `until` | number or epoch millis | Stop scheduling after this time |

Stack policies for schedules:

- `replace` / `refresh` — stop any overlapping boost, then start this one.
- `strongest` — only start if this multiplier is strictly greater than all overlapping boosts; otherwise skip.
- `ignore` — skip if an overlapping boost is active.
- `stack` — like `ignore` in practice: the schedule parser rewrites it to `ignore` before starting, because only one boost can occupy a slot, so the run is skipped while the slot is busy.

---

## Commands

Permission: `alkatraz.command.booster` (default op).

```
/alkatraz booster start [world|group] [target] [multiplier]
/alkatraz booster stop  [world|group] [target]
/alkatraz booster list  [world|group]
```

Usage text: `/alkatraz booster start|stop|list [world|group] [target] [multiplier]`.

- `start` with no explicit scope defaults to `world`; if `target` is omitted the sender's current world is used.
- `multiplier` defaults to `2.0`.
- Boosts started by command have **no expiry** -- they run until `/alkatraz booster stop` ends them (or another boost replaces the slot).
- `stop` removes the boost and restores the previous multiplier.
- `list` prints `scope | target | x multiplier` for each active boost.

---

## Announcements and countdowns

Scheduled boosts announce their start when `announce` is true, announce their end when the last scheduled boost in the slot ends, and announce the remaining seconds once per second during the final 10 seconds when `countdown` is true. The flags fall back to the `defaults` section.

Start and stop messages use these language keys:

| Key | Default |
|-----|---------|
| `boosters.title_start` | booster start title |
| `boosters.subtitle_start` | booster start subtitle |
| `boosters.announce_start` | `&a[Booster] &f%name% &7started (%multiplier%x for %duration%).` |
| `boosters.announce_stop` | `&c[Booster] &f%name% &7has ended.` |
| `boosters.countdown_title` | countdown title |
| `boosters.countdown_subtitle` | countdown subtitle |
| `boosters.chat_format` | `&6[Booster] &f%name% &7- &e%multiplier%x &8(%source%)` |

---

## Persistence

Active boosters are saved to `plugins/Alkatraz/boosters_active.yml` on shutdown and restored on startup (each entry stores `scope`, `target`, `multiplier`, `started_at`, `expires_at`, and `id`). A booster restored from disk has no scheduler record, so it gets no end announcement.

---

## Configuration validation

`/alkatraz config validate boosters.yml` checks that the file loads and that every top-level key from the bundled default is present. It does not validate individual booster or schedule fields (names, stack policies, scopes, multipliers or durations); invalid schedule entries are skipped at load time with a debug log.

---

## See also

- [Commands & Permissions](https://github.com/NagasonicDev/Alkatraz/wiki/Commands-and-Permissions)
- [Configuration](https://github.com/NagasonicDev/Alkatraz/wiki/Configuration)
- [Progression](https://github.com/NagasonicDev/Alkatraz/wiki/Progression)