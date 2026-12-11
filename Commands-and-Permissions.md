# Commands & Permissions

---

## Commands

### /spells

Opens the Spell Menu where you can view all spells, configure options, and set up your hotbar.

| Permission | For |
|------------|-----|
| *(none)* | Opens your own spell menu |
| `alkatraz.command.spells.other` | Deprecated: declared but not checked by any code (kept for compatibility) |

> **Implementation note:** `/spells` takes no arguments -- passing any argument (including a player name) just shows the usage message and never opens a menu. There is no permission check for viewing another player's spells; `alkatraz.command.spells.other` is declared but unused.

### /recipes

Opens the **Recipe Manager** -- a category-based GUI for browsing, searching, editing, and crafting magic item recipes. See [Recipes](https://github.com/NagasonicDev/Alkatraz/wiki/Recipes) for full details.

With no arguments, opens the Recipe Manager GUI (players only).

| Subcommand | Syntax | Permission | Description |
|------------|--------|------------|-------------|
| `unlock` | `/recipes unlock <id> [player]` | `alkatraz.recipe.unlock` | Unlock a recipe for a player |
| `lock` | `/recipes lock <id> [player]` | `alkatraz.recipe.lock` | Lock a recipe for a player |
| `give` | `/recipes give <id> [player]` | `alkatraz.recipe.give` | Grant a recipe to a player |
| `check` | `/recipes check <player> <id>` | `alkatraz.recipe.check` | Check a player's unlock status |
| `reload` | `/recipes reload` | `alkatraz.recipe.reload` | Reload recipe definitions from disk |

| Permission | For |
|------------|-----|
| `alkatraz.recipes.view` | Open the Recipe Manager (default: true) |
| `alkatraz.recipebook` | Legacy recipe book access (default: true) |
| `alkatraz.recipes.view.locked` | View recipes that are hidden while locked (default: op) |
| `alkatraz.recipes.edit` | Edit any recipe (default: op) |
| `alkatraz.recipes.edit.<category>` | Edit recipes in one category (`crafting`, `furnace`, `blast_furnace`, `smoker`, `campfire`, `brewing`, `smithing`, `stonecutter`, `other`; default: false) |
| `alkatraz.recipes.delete` | Delete recipes (default: op) |
| `alkatraz.recipes.create` | Create and duplicate recipes (default: op) |

### /alkatraz

The main admin command with several subcommands.

| Subcommand | Syntax | Permission | Description |
|------------|--------|------------|-------------|
| `help` | `/alkatraz help` (or bare `/alkatraz`) | *(none)* | Prints permission-filtered help |
| `discoverspell` | `/alkatraz discoverspell <spell> [player]` | `alkatraz.command.discoverspell` | Unlocks a spell for a player |
| `undiscoverspell` | `/alkatraz undiscoverspell <spell> [player]` | `alkatraz.command.undiscoverspell` | Removes a spell from a player |
| `give` | `/alkatraz give <item> [count] [player]` (also accepts `[player] [count]`; count 1-4096, clamped to 64 for non-stackables) | `alkatraz.command.give` | Gives a magic item or engraving to a player (drops overflow items) |
| `gencode` | `/alkatraz gencode` | `alkatraz.command.debug` | Generates a random 5-character spell click code (R/L/S) not already used by an existing spell |
| `arcaneknowledge` | `/alkatraz arcaneknowledge set\|add <amount> [player]` | `alkatraz.command.experience` | Sets or adds arcane knowledge |
| `ak` | Alias for `arcaneknowledge` | `alkatraz.command.experience` | -- |
| `experience` | Alias for `arcaneknowledge` | `alkatraz.command.experience` | -- |
| `circle` | `/alkatraz circle set\|add <level> [player]` | `alkatraz.command.circle` | Sets or adds circle level (0-9). The legacy misspelling `alkatraz.command.cirlce` is still accepted. |
| `mastery` | `/alkatraz mastery <spell> set\|add <amount> [player]` | `alkatraz.command.mastery` | Sets or adds spell mastery |
| `stats` | `/alkatraz stats [player]` | `alkatraz.command.stats.other` (for others) | Opens stats GUI |
| `reload` | `/alkatraz reload` | `alkatraz.command.reload` | Reloads all configuration |
| `summon` | `/alkatraz summon <mob> [count] [location\|player]` | `alkatraz.command.summon` | Spawns magic mobs; `location` is `x,y,z` coordinates |
| `castmode` | `/alkatraz castmode code\|hotbar` | *(none)* | Switches casting mode |
| `mode` | Alias for `castmode` | *(none)* | -- |
| `teleportconsent` | `/alkatraz teleportconsent` | *(none)* | Toggles whether other players' spells may teleport you |
| `tpconsent` | Alias for `teleportconsent` | *(none)* | -- |
| `equipment` | `/alkatraz equipment [player]` | `alkatraz.command.equipment` | Opens the Equipment Menu (implementation note: currently only opens the sender's menu; the optional player argument is ignored) |
| `eq` | Alias for `equipment` | `alkatraz.command.equipment` | -- |
| `editor` | `/alkatraz editor` | `alkatraz.command.editor` | Opens the Item Editor GUI |
| `convert` | `/alkatraz convert [player]` | `alkatraz.command.convert` | Converts legacy NBT wands to new magic item system |
| `profile` | `/alkatraz profile [player] [page]` (or `[page]` for yourself) | `alkatraz.command.profile` (others only; your own profile needs no permission) | Views a player's full profile |
| `modifier` | `/alkatraz modifier revoke\|list\|inspect\|show ...` | `alkatraz.command.modifier` | Manage temporary stat/attribute modifiers |
| `effect` | `/alkatraz effect [player]`, `effect list\|inspect\|show [player]` (alias `effects`) | `alkatraz.command.debug` | Lists active effects (there is no clear/remove path) |
| `booster` | `/alkatraz booster start\|stop\|list ...` | `alkatraz.command.booster` | Manage boosters; command-started boosts are permanent until stopped (see Boosters) |
| `config` | `/alkatraz config show\|list\|validate\|diagnose` | `alkatraz.command.config` (`diagnose` also requires `alkatraz.command.diagnose`) | Inspect and validate configuration |
| `diagnostics` | `/alkatraz diagnostics (diag, diagnose)` | `alkatraz.command.diagnose` | Run plugin diagnostics |

> For timed boosters and modifiers see [Boosters](Boosters) and [Modifiers](Modifiers).

---

## Permissions

Permissions declared in `plugin.yml` use the defaults shown in the tables above: `alkatraz.recipebook`, `alkatraz.recipes.view`, and `alkatraz.command.equipment` default to **true**; the nine `alkatraz.recipes.edit.<category>` nodes default to **false**; every other node, including the admin command and bypass permissions, defaults to **op**.

| Permission Node | Description |
|----------------|-------------|
| `alkatraz.allspells` | Bypass discovery requirement -- cast any spell |
| `alkatraz.nocooldown` | Bypass spell cooldowns |
| `alkatraz.bypass.regions` | Bypass WorldGuard region constraints for spells and engravings (default: op) |
| `alkatraz.recipebook` | Legacy: Open the Recipe Book |
| `alkatraz.recipes.view` | Open the Recipe Manager GUI |
| `alkatraz.recipes.edit` | Edit any recipe in the Recipe Manager |
| `alkatraz.recipes.edit.<category>` | Edit recipes in a single category |
| `alkatraz.recipes.delete` | Delete recipes in the Recipe Manager |
| `alkatraz.recipes.create` | Create and duplicate recipes |
| `alkatraz.recipe.unlock` | Unlock recipes via command |
| `alkatraz.recipe.lock` | Lock recipes via command |
| `alkatraz.recipe.give` | Grant recipes via command |
| `alkatraz.recipe.check` | Check recipe unlock status |
| `alkatraz.recipe.reload` | Reload recipe definitions |
| `alkatraz.command.spells.other` | Deprecated/unused (declared, never checked) |
| `alkatraz.command.give` | Give items via /alkatraz give |
| `alkatraz.command.mastery` | Modify spell mastery |
| `alkatraz.command.experience` | Modify arcane knowledge |
| `alkatraz.command.circle` | Modify circle level (legacy alias: `alkatraz.command.cirlce`) |
| `alkatraz.command.discoverspell` | Unlock spells for players |
| `alkatraz.command.undiscoverspell` | Remove spells from players |
| `alkatraz.command.stats.other` | View another player's stats |
| `alkatraz.command.reload` | Reload plugin configuration |
| `alkatraz.command.summon` | Spawn magic mobs |
| `alkatraz.command.equipment` | Open the Equipment Menu |
| `alkatraz.command.editor` | Open the Item Editor |
| `alkatraz.command.convert` | Convert legacy wands |
| `alkatraz.command.profile` | View player profiles |
| `alkatraz.command.modifier` | Manage temporary stat/attribute modifiers |
| `alkatraz.command.debug` | Debug commands: `/alkatraz effect`, `/alkatraz gencode` |
| `alkatraz.command.booster` | Manage timed boosters |
| `alkatraz.command.config` | Inspect and validate configuration |
| `alkatraz.command.diagnose` | Run plugin diagnostics |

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
      alkatraz.command.circle: true
      alkatraz.command.discoverspell: true
      alkatraz.command.undiscoverspell: true
      alkatraz.command.stats.other: true
      alkatraz.command.reload: true
      alkatraz.command.summon: true
      alkatraz.command.spells.other: true
      alkatraz.command.equipment: true
      alkatraz.command.editor: true
      alkatraz.command.convert: true
      alkatraz.command.profile: true
      alkatraz.allspells: true
      alkatraz.recipe.unlock: true
      alkatraz.recipe.lock: true
      alkatraz.recipe.give: true
      alkatraz.recipe.check: true
      alkatraz.recipe.reload: true
```

### Grant all spells to donators

```yaml
permissions:
  donor.allspells:
    default: false
    children:
      alkatraz.allspells: true
```
