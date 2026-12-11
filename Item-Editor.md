# Item Editor

The Item Editor is an admin-only GUI for creating and modifying magic item definitions directly in-game.

---

## Access

```
/alkatraz editor
```

**Permission:** `alkatraz.command.editor`. The detail menu can also be opened from the Recipe Manager's "edit item" action, which uses `alkatraz.recipes.edit` (or the per-category `alkatraz.recipes.edit.<category>` nodes) instead.

---

## Overview

The Item Editor allows server administrators to:

- Browse all registered magic items (engravings are listed but view-only; edit them in YAML or with the Recipe Manager)
- Edit item properties (name, lore, material, etc.)
- Manage components, attributes, and vanilla attributes
- Edit crafting recipes (shaped recipes only; items without a recipe cannot be given one here)
- Configure requirements
- Save changes directly to YAML files
- Reload item and recipe definitions after saving

---

## Editor Interface

### Main Menu (ItemEditorMenu)

A paginated list of all registered `ItemDefinition`s and `EngravingDefinition`s. Toggle between Item Editor and Rune Editor mode. Rune mode is view-only: clicking a rune reports that editing runes here is not supported.

Click an item to open the **Detail Menu**.

### Detail Menu (ItemDetailMenu)

Shows a preview of the item with all editable fields:

| Field | Description |
|-------|-------------|
| **Display Name** | The item's display name |
| **Lore** | Item description lines |
| **Material** | Bukkit material type |
| **Dye Color** | Custom dye color |
| **Custom Model Data** | Custom model data value |
| **Unbreakable** | Toggle unbreakable flag |
| **Hide Attributes** | Toggle attribute visibility |
| **Components** | Item component handlers |
| **Attributes** | Custom magic attributes |
| **Vanilla Attributes** | Standard Minecraft attributes |
| **Max Engravings** | Maximum engravings this item can hold |
| **Spell ID** | Associated spell ID (for scrolls; shown for every item) |
| **Recipe Shape** | 3x3 recipe layout |
| **Recipe Ingredients** | Character-to-material mapping |
| **Recipe Requirements** | Requirements list stored in the item file (currently unused by the crafting system; recipe requirements live in `magic/recipes/*.yml` and are edited with the Recipe Manager) |
| **Triggers** | Trigger keys this item supports (not yet editable in GUI) |

### Action Buttons

| Button | Action |
|--------|--------|
| **Save** | Writes changes to the YAML file and reloads item/recipe definitions (does not run a full `/alkatraz reload`) |
| **Reload** | Discards changes and reloads from disk |
| **Back** | Returns to the main item list |
| **Get Item** | Gives you a copy of the item in your inventory |

### Sub-Menus

| Sub-Menu | Purpose |
|----------|---------|
| **RecipeSubMenu** | 3x3 grid editor for shaped recipes with ingredient mapping (shaped recipes only; items with no recipe file cannot save one from here) |
| **ComponentsSubMenu** | Edit item component handlers (wand, scroll, grimoire) |
| **AttributesSubMenu** | Edit custom magic attributes and vanilla attributes |
| **LoreSubMenu** | Edit lore lines |
| **RequirementsSubMenu** | Edit the item file's `requirements` list. Note: this field is currently not read by the crafting system -- recipe requirements are defined in `magic/recipes/*.yml` |

---

## Chat Input

When a field requires text input (e.g., display name, lore lines), the GUI closes and you type in chat. The input is captured and the editor reopens automatically.

---

## File Storage

Item definitions are stored as YAML files under `magic/items/<itemKey>.yml`. Changes made in the editor are written directly to these files.

Engravings are stored under `magic/engravings/<engravingKey>.yml`.
