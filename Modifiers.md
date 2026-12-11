# Modifiers

Modifiers are reusable, temporary changes to a player's stats or Bukkit attributes. Definitions live in `plugins/Alkatraz/modifiers.yml`; active modifiers can be inspected and revoked with `/alkatraz modifier`. Modifier instances are created by code through `ModifierManager` rather than being handed out as commands, so the command surface is inspection-focused.

---

## Overview

- A modifier targets one value: either an Alkatraz **stat** (e.g. a magic affinity) or a vanilla **attribute** (e.g. max health).
- Modifiers are temporary and expire automatically when their duration elapses.
- Each modifier carries a source label, operation, amount, duration, scope, and stack policy.
- Modifiers are tracked per holder; lists and revocation are available to admins.
- `/alkatraz reload` re-reads `modifiers.yml` and clears active modifier instances; per-player spell modifiers are snapshotted and re-applied afterwards.

---

## Kinds

### `stat`

Changes a stat stored on the player's magic profile. Stat ids are open-ended, lowercase `snake_case` keys (`^[a-z][a-z0-9_]*$`). Operations:

- `ADD` — add the amount.
- `MULTIPLY` — multiply by the amount.
- `SET` — replace with the amount.

### `attribute`

Changes a vanilla Bukkit attribute on the entity. The attribute name must be a valid `org.bukkit.attribute.Attribute` constant (case-insensitive). Operations:

- `ADD_NUMBER`, `ADD_SCALAR`, `MULTIPLY_SCALAR_1` — the Bukkit operations.
- `MULTIPLY` and `MULTIPLY_SCALAR` are legacy aliases mapped to the matching Bukkit operation (`MULTIPLY` to the base-value operation, `MULTIPLY_SCALAR` to the final operation).
- `DIVIDE` is rejected with a clear error.

---

## Scopes

| Scope | Meaning |
|-------|---------|
| `player` | A single player (default) |
| `group` | A progression group |
| `world` | A world |
| `global` | The whole server |

---

## Stack policies

When two modifiers touch the same target:

- `replace` — replaces the existing modifier with the same id (default).
- `stack` — both modifiers remain; the new entry gets a fresh instance id.
- `ignore` — the new grant is skipped if a modifier with the same id is already active.
- `refresh` — currently handled the same as `replace`.
- `strongest` — keeps whichever modifier has the larger amount; a weaker or equal re-grant leaves the existing modifier unchanged.

The shipped `modifiers.yml` lists `replace`, `stack`, and `strongest`.

---

## Configuration (`modifiers.yml`)

Located at `plugins/Alkatraz/modifiers.yml`. Re-read on `/alkatraz reload`; entries are loaded as-is, with no per-entry validation on load.

### Validation limits

| Key | Default | Description |
|-----|---------|-------------|
| `limits.stat_id_pattern` | `^[a-z][a-z0-9_]*$` | Accepted stat id shape |
| `limits.amount_min` | `-1000000.0` | Smallest allowed amount |
| `limits.amount_max` | `1000000.0` | Largest allowed amount |
| `limits.duration_min_seconds` | 1 | Shortest duration |
| `limits.duration_max_seconds` | 2592000 | Longest duration (30 days) |

### Accepted operations

```yaml
operations:
  stat:       [ADD, MULTIPLY, SET]
  attribute:  [ADD_NUMBER, ADD_SCALAR, MULTIPLY_SCALAR_1, MULTIPLY, MULTIPLY_SCALAR]
```

`MULTIPLY` and `MULTIPLY_SCALAR` are accepted by the parser as legacy aliases (they are not listed in the shipped `modifiers.yml`); `DIVIDE` is not supported.

### Defaults

| Key | Default |
|-----|---------|
| `defaults.kind` | `stat` |
| `defaults.operation` | `ADD` |
| `defaults.amount` | `1.0` |
| `defaults.duration_seconds` | `300` |
| `defaults.stack_policy` | `replace` |
| `defaults.persistent` | `false` |
| `defaults.scope` | `player` |

### Modifier definitions (`modifiers:`)

Each key is a modifier id. Example:

```yaml
modifiers:
  example_magic_affinity:
    kind: stat
    stat: magic_affinity
    operation: ADD
    amount: 5.0
    duration_seconds: 300
    stack_policy: replace
    persistent: false
    scope: player
    source: admin

  example_max_health:
    kind: attribute
    attribute: generic_max_health
    operation: ADD_NUMBER
    amount: 4.0
    duration_seconds: 120
    stack_policy: strongest
    persistent: false
    scope: player
    source: admin
```

| Field | Type | Description |
|-------|------|-------------|
| `kind` (alias `type`) | `stat` or `attribute` | What the modifier touches |
| `stat` | string | Required for `kind: stat`; the stat id |
| `attribute` | string | Required for `kind: attribute`; a Bukkit attribute |
| `operation` | string | How the amount is combined |
| `amount` | number | Value to apply |
| `duration_seconds` | integer | Lifetime of the modifier |
| `stack_policy` | string | Override behavior on repeat grants |
| `persistent` | boolean | Stored on the instance; not currently read (no persistence is implemented) |
| `scope` | string | Where the modifier applies |
| `source` | string | Origin label shown in inspection |
| `scope_key` | string | Concrete target for non-player scopes |

> Definitions are loaded for reference, but no code grants a modifier by definition id yet; ids currently appear only in `/alkatraz modifier grant` tab completion.

---

## Commands

Permission: `alkatraz.command.modifier` (default op).

```
/alkatraz modifier revoke <uuid> [player]
/alkatraz modifier list|inspect|show [player]
```

Usage text: `/alkatraz modifier grant|revoke|list|inspect [player]`. The `grant` form appears in tab completion/usage strings but the handler currently implements `revoke` and `list`/`inspect`/`show`.

- `revoke` removes a modifier by its instance UUID (optionally targeting another player's bucket).
- `list`/`inspect`/`show` prints each modifier as:
  `source | target | operation | amount | duration | type`.
  Permanent modifiers display `permanent` for the remaining duration.

---

## Inspection output

Active modifiers are stored in-memory and expire through `ModifierManager`. Revocation removes the entry from its bucket; the `revoke(LivingEntity, ...)` overload also applies the modifier's undo handle (if any). The `/alkatraz modifier revoke` command uses the bucket-only path.

---

## Configuration validation

`/alkatraz config validate modifiers.yml` checks that the file loads and that every top-level key from the bundled default is present. It does not validate individual modifier definitions (kind, stat/attribute ids, operations, amounts or durations).

---

## See also

- [Commands & Permissions](https://github.com/NagasonicDev/Alkatraz/wiki/Commands-and-Permissions)
- [Configuration](https://github.com/NagasonicDev/Alkatraz/wiki/Configuration)
- [Stats and Elements](https://github.com/NagasonicDev/Alkatraz/wiki/Stats-and-Elements)