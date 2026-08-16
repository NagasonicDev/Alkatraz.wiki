# Item Editor

The Item Editor is an admin-only GUI for creating and modifying magic item definitions directly in-game.

---

## Access

```
/alkatraz editor
```

**Permission:** `alkatraz.command.editor`

---

## Overview

The Item Editor allows server administrators to:

- Browse all registered magic items and engravings
- Edit item properties (name, lore, material, etc.)
- Manage components, attributes, and vanilla attributes
- Edit crafting recipes
- Configure requirements
- Save changes directly to YAML files
- Auto-reload the plugin after saving

---

## Editor Interface

### Main Menu (ItemEditorMenu)

A paginated list of all registered `ItemDefinition`s and `EngravingDefinition`s. Toggle between Item Editor and Rune Editor mode.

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
| **Spell ID** | Associated spell (for grimoires) |
| **Recipe Shape** | 3x3 recipe layout |
| **Recipe Ingredients** | Character-to-material mapping |
| **Recipe Requirements** | Requirements to craft the item |

### Action Buttons

| Button | Action |
|--------|--------|
| **Save** | Writes changes to YAML file and triggers `alkatraz reload` |
| **Reload** | Discards changes and reloads from disk |
| **Back** | Returns to the main item list |
| **Get Item** | Gives you a copy of the item in your inventory |

### Sub-Menus

| Sub-Menu | Purpose |
|----------|---------|
| **RecipeSubMenu** | 3x3 grid editor for shaped recipes with ingredient mapping |
| **ComponentsSubMenu** | Edit item component handlers (wand, scroll, grimoire) |
| **AttributesSubMenu** | Edit custom magic attributes and vanilla attributes |
| **LoreSubMenu** | Edit lore lines |
| **RequirementsSubMenu** | Edit recipe crafting requirements |

---

## Chat Input

When a field requires text input (e.g., display name, lore lines), the GUI closes and you type in chat. The input is captured and the editor reopens automatically.

---

## File Storage

Item definitions are stored as YAML files under `magic/items/<itemKey>.yml`. Changes made in the editor are written directly to these files.

Engravings are stored under `magic/engravings/<engravingKey>.yml`.
