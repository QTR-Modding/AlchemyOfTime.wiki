# Alchemy of Time - Easy Guide

## What is Alchemy of Time?

**Alchemy of Time** is a tool that lets items in your game change over time or interact with other items nearby. For example, food can spoil, items can turn into something else, and time can speed up or slow down for specific items. You can change how this works using simple files.

To set it up, you'll use **INI**, **YAML**, and **TXT** files, which are easy to edit.

If you want to see which items are supported, look at `moduleskeyvals` in the [Settings.h file](https://github.com/QY-MODS/AlchemyOfTime/blob/main/include/Settings.h).

---

## Getting Started

### Turning It On

First, open the **INI file** and turn on the item type you want. Add this:

```ini
[MODULES]
<ITEMTYPE>=true
```

Replace `item_type` with the type of items you want to use (like FOOD). To see the full list of item types, check the `moduleskeyvals` section in the [Settings.h file](https://github.com/QY-MODS/AlchemyOfTime/blob/main/include/Settings.h).

---

## Stages and Default Settings

### What are Stages?

Items go through different **stages** as time passes. For example, food might go from **Fresh** to **Stale** to **Spoiled**. Each stage changes what the item does or looks like.

### Default Settings

- **Default settings** affect all items of a specific type.
- These are stored in files named `AoT_default<ITEMTYPE>.yml`. For example, food uses `AoT_defaultFOOD.yml`.
- Default settings apply to every item of that type unless you make a **custom setting** for specific items.

#### Example Default File

Here’s an example for food stages:

```yaml
stages:
  - name: Fresh
    FormEditorID:
    duration: 1   # Stays fresh for 1 in-game hour
    no: 0

  - name: Stale
    FormEditorID:
    duration: 1
    no: 1
    crafting_allowed: true # will behave as Stage 0 item in crafting menus
    value: 1
    mgeffect:
      - FormEditorID: 0003EB42
        magnitude: 100
        duration: 10

  - name: Spoiled
    FormEditorID:
    duration: 2
    no: 2
    value: 0
    weight: 0
    mgeffect:
      - FormEditorID: 0003EB42
        magnitude: 1
        duration: 5

  - name: Rotten
    FormEditorID:
    duration: 2
    no: 3
    value: 0

finalFormEditorID: ccBGS_RootRotScaleIngredient

# Time Modulators
# Items near the food will affect how quickly stages progress.
timeModulators:
  - FormEditorID: IceWraithTeeth
    magnitude: 0.5  # Time progresses 50% slower
    color: 61b6f3a3
```

---

## Custom Settings

### What are Custom Settings?

Custom settings let you change the rules for **specific items**. You can:

- Use **Form IDs** or **Editor IDs** for items.
- Use simple names (like "Book") to target items by words they contain.

Custom settings go into files in this folder:

```
SKSE\Plugins\AlchemyOfTime\<ITEMTYPE>\custom\
```

You can add as many files as you want. Each file is treated as a custom setting.

### Example Custom File

```yaml
ownerLists:
  - owners: [Soup, Stew]  # Items with these names
    stages:
      - name: Fresh
        FormEditorID:
        duration: 2
        no: 0
        crafting_allowed: true

      - name: Stale
        FormEditorID:
        duration: 2
        no: 1
        crafting_allowed: false
        mgeffect:
          - FormEditorID: 0003EB42
            magnitude: 100
            duration: 10

    finalFormEditorID: ccBGS_RootRotScaleIngredient
    timeModulators:
      - FormEditorID: IceWraithTeeth
        magnitude: 0.7
```

---

## Addon

### What is an Addon?

Addons let you add **extra behaviors** to items, like slowing time or turning items into something new. They are made up of two key parts:

1. **Time Modulators**
2. **Transformers**

### Example Addon File

Here’s an example addon file combining both time modulators and transformers:

```yaml
formsLists:
  - forms: 03003540  # Target form (item)
    transformers:
      - FormEditorID: 000d61b6
        finalFormEditorID: 0300353F  # New item (cooked version)
        duration: 0.05
        color: f30a86a3
        sound: 0x1~quantAoTBBQ.esp
        art_object: _quantSmokeExhaleFX
```

---

## Exclude Lists

### What are Exclude Lists?

Exclude lists let you choose items that should **not** change at all. You can exclude items using:

- Names (like "Wine").
- Form IDs or Editor IDs.

Exclude lists go into `TXT` files in this folder:

```
SKSE\Plugins\AlchemyOfTime\<ITEMTYPE>\exclude\
```

### Example Exclude File

Here’s an example of an exclude list:

```
Book
Scroll
Wine
```

This will stop all items with "Book," "Scroll," or "Wine" in their name from being changed.

---

## Tips

### 1. Addon Features in Presets

All addon features, like time modulators and transformers, can also be included in **default** and **custom** settings.

#### Example:

```yaml
stages:
  - name: Fresh
    duration: 1
    timeModulators:
      - FormEditorID: IceWraithTeeth
        magnitude: 0.5
```

### 2. Modular Design

Custom, addon, and exclude settings are **modular**. You can keep things tidy by creating multiple files for different ideas or item types.

#### Example:

- `magic_items.yml`: Custom rules for magic items.
- `food_spoil.yml`: Rules for food spoilage.

### 3. Multiple Owners

In **custom** and **addon** settings, you can add multiple `owners` nodes to affect many items within the same file.

#### Example:

```yaml
ownerLists:
  - owners: [Book, MagicScroll]
    (populate)
  - owners: [Potion, Scroll]
    (populate)        
```

### 4. Indentation Matters

YAML files rely on correct **indentation** to work properly. Always match the spacing in your examples. For instance:

#### Good Example:

```yaml
ownerLists:
  - owners: [Soup, Stew]
    stages:
      - name: Fresh
        FormEditorID:
        duration: 2
        no: 0
        crafting_allowed: true
```

#### Bad Example:

```yaml
ownerLists:
- owners: [Soup, Stew]
stages:
  - name: Fresh
    FormEditorID:
    duration: 2
    no: 0
    crafting_allowed: true
```

### 5. Use Local IDs if EditorIDs or FormIDs do not work: https://thiago099.github.io/spid-helper/ 
#### Example: `0x1~quantAoTBBQ.esp`

---

## Where to Put Files

- **Default Settings**: `SKSE\Plugins\AlchemyOfTime\<ITEMTYPE>\AoT_default<ITEMTYPE>.yml`
- **Custom Settings**: `SKSE\Plugins\AlchemyOfTime\<ITEMTYPE>\custom\`
- **Addon**: `SKSE\Plugins\AlchemyOfTime\<ITEMTYPE>\addon\`
- **Exclude Lists**: `SKSE\Plugins\AlchemyOfTime\<ITEMTYPE>\exclude\`

You can replace `<ITEMTYPE>` with the type of items you want to change (like FOOD, BOOK, etc.). Check `moduleskeyvals` in the [Settings.h file](https://github.com/QY-MODS/AlchemyOfTime/blob/main/include/Settings.h) for the full list.

---

## Final Thoughts

The **Alchemy of Time** mod gives you full control over how items behave in your game. You can:
- Set up global rules using **default settings**.
- Customize specific items with **custom settings**.
- Add extra effects using **addons** with **time modulators** and **transformers**.
- Exclude items you don’t want to change.

Make sure to double-check your **indentations** so your files work correctly!

