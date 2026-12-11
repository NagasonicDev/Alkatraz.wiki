# Localization

Alkatraz includes a localization system that lets server owners override any user-facing string the plugin displays. All messages — menu titles, tooltips, spell names, error messages — are stored in `.lang` files using a simple `key = value` format.

## Overview

The plugin ships with a built-in English language file bundled inside the JAR. At startup, `LangManager` loads the bundled English strings first as a base layer, then the on-disk `plugins/Alkatraz/lang/english.lang` (if present), then the language configured in `config.yml`. Any key you define in your filesystem `.lang` files overrides the corresponding bundled key.

Additionally, research node and category names (and node descriptions) can be overridden using `override.research.*` keys within the `.lang` file. These are read through the same lang manager as every other key; only the keys themselves are separate. Spell names and descriptions use the normal `spells.<id>.*` keys (see below).

## File Location

**Bundled English (inside the plugin JAR):**
```
lang/english.lang          (loaded automatically as the base)
```

The bundled file is extracted to `plugins/Alkatraz/lang/english.lang` on first start, so you can read and edit the keys there.

**Custom (server filesystem):**
```
plugins/Alkatraz/lang/<language>.lang
```

For example, to create a French translation:
```
plugins/Alkatraz/lang/french.lang
```

## How to Configure

1. **Set the language** in `plugins/Alkatraz/config.yml` (the key is not in the default file; add it):
   ```yaml
   language: french
   ```
   The default value is `english` when the key is absent. The language name must match the filename (without `.lang`).

2. **Create your `.lang` file** at `plugins/Alkatraz/lang/<language>.lang`. You only need to include the keys you want to change — any missing keys fall back to the bundled English strings.

3. **Reload** the plugin with `/alkatraz reload`.

## How to Override

### Overriding UI strings

Copy the key from `english.lang` (bundled, or extracted to `plugins/Alkatraz/lang/english.lang`) and set your own value:

```properties
menu.spells = &5Hechizos
common.close = &cCerrar
spells.cast.not_enough_mana = &cNo hay suficiente maná
```

### Overriding spell names and descriptions

A spell's name and description come from the `spells.<id>.name` and `spells.<id>.description` keys. `<id>` is the spell's internal ID with the underscores removed (e.g. `fireball`, `airblades` for `air_blades`, `magicmissile` for `magic_missile`).

```properties
spells.fireball.name = &6Bola de Fuego
spells.fireball.description = &7Una pequeña bola de fuego que puede\n&7lanzarse contra los enemigos.
```

### Overriding research names and descriptions

Research category names and node names/descriptions can be overridden with `override.research.categories.<id>.name` and `override.research.nodes.<id>.name` / `.description`:

```properties
override.research.categories.magic.name = &dMagia
override.research.nodes.inferno_mastery.name = &6Maestría del Fuego
override.research.nodes.inferno_mastery.description = &7Domina el arte del fuego.\n&7Daño incrementado con hechizos de fuego.
```

## Formatting Codes

The `&` character is used as the color/formatting code prefix (Bukkit/Adventure compatible):

| Code | Effect |
|------|--------|
| `&0` - `&9`, `&a` - `&f` | Colors |
| `&k` | Obfuscated |
| `&l` | Bold |
| `&o` | Italic |
| `&n` | Underline |
| `&m` | Strikethrough |
| `&r` | Reset |

Hex colors are also supported with `#RRGGBB` (e.g. `#A0522DEarth Spike`).

## Placeholders

Most placeholders use the `%placeholder%` syntax and are replaced at runtime. Some newer spell messages use `{name}` braces instead (e.g. `{caster}`, `{seconds}`); keep the braces when translating:

| Placeholder | Context |
|-------------|---------|
| `%player%` | Player name |
| `%spell%` | Spell display name |
| `%circle%` | Circle level |
| `%element%` | Element name |
| `%value%` | Generic value |
| `%current%` / `%max%` | Current and max values |
| `%target%` | Target player |
| `%duration%` | Effect duration |
| `%slot%` | Equipment slot name |
| `%points%` | Point amount |
| `%amount%` | Amount |
| `%name%` | Generic name |
| `%time%` | Cooldown time |
| `%page%` / `%total%` | Pagination |
| `%mode%` | Cast mode |
| `%count%` | Count |
| `%description%` | Description text |

## Example: French Localization File (partial)

```properties
# ==============================
# Alkatraz — French Language File
# ==============================

# --- Common ---
common.back = &cRetour
common.close = &cFermer
common.confirm = &aConfirmer
common.cancel = &cAnnuler
common.info = &eInfo
common.next_page = &aPage Suivante
common.previous_page = &aPage Précédente
common.page_indicator = &ePage %current% / %total%

# --- Menu Titles ---
menu.spells = &5Sorts
menu.stats = &eStats de %player%
menu.progression = &5Progression
menu.arcane_table = &5Table Arcane
menu.equipment = &8Équipement
menu.grimoire = &6Grimoire
menu.recipe_book = &6Livre de Recettes
menu.research_library = &5Bibliothèque de Recherche

# --- Spell Casting ---
spells.cast.too_low_circle = &cCercle magique trop bas
spells.cast.cannot_cast_now = &cVous ne pouvez pas lancer de sort
spells.cast.not_enough_mana = &cPas assez de mana
spells.cast.please_wait = &cVeuillez patienter %time%s
spells.cast.not_discovered = &cVous n'avez pas découvert ce sort.

# --- Spell Name/Description Example ---
spells.fireball.name = &6Boule de Feu
spells.fireball.description = &7Une petite boule de feu qui peut\n&7être lancée sur les ennemis.
```

## Notes

- **Fallback behavior**: If a key is missing in your lang file, the English value is used. If a placeholder key is not found at all, the raw key string is returned (so missing translations are easy to spot).
- **Newlines in descriptions**: Use `\n` in `.lang` files to insert line breaks. The system splits on `\n` when setting multi-line descriptions (e.g. spell descriptions, research descriptions).
- **Comments**: Lines starting with `#` are ignored. Empty lines are also ignored.
- **UTF-8**: Files are read as UTF-8, so non-ASCII characters (accents, special characters) are fully supported.
- **Reload**: After creating or editing a lang file, run `/alkatraz reload` to apply changes without restarting the server.
- **English always loads first**: The bundled English file is always loaded as the base. Your custom file only needs to contain the keys you want to override — you do not need to copy the entire English file.
