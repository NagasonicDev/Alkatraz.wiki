# Commands & Permissions

---

## Commands

### /spells
Opens the Spell Menu where you can view all spells, configure options, and set up your hotbar.

| Permission | For |
|------------|-----|
| Self (no permission needed) | Opens your own spell menu |
| `alkatraz.command.spells.other` | `/spells <player>` to view another player's spells |

### /alkatraz
The main admin command with several subcommands.

| Subcommand | Syntax | Permission | Description |
|------------|--------|------------|-------------|
| `discoverspell` | `/alkatraz discoverspell <spell> [player]` | `alkatraz.command.discoverspell` | Unlocks a spell for a player |
| `undiscoverspell` | `/alkatraz undiscoverspell <spell> [player]` | `alkatraz.command.undiscoverspell` | Removes a spell from a player |
| `give` | `/alkatraz give <wand> [player]` | `alkatraz.command.give` | Gives a wand item to a player |
| `arcaneknowledge` | `/alkatraz arcaneknowledge set\|add <amount> [player]` | `alkatraz.command.experience` | Sets or adds arcane knowledge |
| `ak` | Alias for `arcaneknowledge` | `alkatraz.command.experience` | -- |
| `experience` | Alias for `arcaneknowledge` | `alkatraz.command.experience` | -- |
| `circle` | `/alkatraz circle set\|add <level> [player]` | `alkatraz.command.cirlce` | Sets or adds circle level (0-9) |
| `mastery` | `/alkatraz mastery <spell> set\|add <amount> [player]` | `alkatraz.command.mastery` | Sets or adds spell mastery |
| `stats` | `/alkatraz stats [player]` | `alkatraz.command.stats.other` (for others) | Opens stats GUI |
| `reload` | `/alkatraz reload` | `alkatraz.command.reload` | Reloads all configuration |
| `spawnmob` | `/alkatraz spawnmob <mob> [player]` | `alkatraz.command.spawnmob` | Spawns a magic mob |
| `castmode` | `/alkatraz castmode code\|hotbar` | None (any player) | Switches casting mode |
| `mode` | Alias for `castmode` | None | -- |
| `gencode` | `/alkatraz gencode` | None | Debug: generates a random spell code |

---

## Permissions

All permissions default to **false** (not granted to anyone unless explicitly given).

| Permission Node | Description |
|----------------|-------------|
| `alkatraz.allspells` | Bypass discovery requirement -- cast any spell |
| `alkatraz.command.spells.other` | View another player's spell menu |
| `alkatraz.command.give` | Give wands via /alkatraz give |
| `alkatraz.command.mastery` | Modify spell mastery |
| `alkatraz.command.experience` | Modify arcane knowledge |
| `alkatraz.command.cirlce` | Modify circle level |
| `alkatraz.command.discoverspell` | Unlock spells for players |
| `alkatraz.command.undiscoverspell` | Remove spells from players |
| `alkatraz.command.stats.other` | View another player's stats |
| `alkatraz.command.reload` | Reload plugin configuration |
| `alkatraz.command.spawnmob` | Spawn magic mobs |

---

## Permission Setup Examples

### Grant all commands to admins
```yaml
permissions:
  alkatraz.admin:
    default: op
    children:
      alkatraz.command.give: true
      alkatraz.command.mastery: true
      alkatraz.command.experience: true
      alkatraz.command.cirlce: true
      alkatraz.command.discoverspell: true
      alkatraz.command.undiscoverspell: true
      alkatraz.command.stats.other: true
      alkatraz.command.reload: true
      alkatraz.command.spawnmob: true
      alkatraz.command.spells.other: true
      alkatraz.allspells: true
```

### Grant all spells to donators
```yaml
permissions:
  donor.allspells:
    default: false
    children:
      alkatraz.allspells: true
```
