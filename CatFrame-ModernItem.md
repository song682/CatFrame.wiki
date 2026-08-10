
`ModernItem` is an enhanced subclass of `net.minecraft.item.Item` that provides two core capabilities: **unlimited texture layers** and **dual model rendering (2D inventory + 3D in-hand) with json rendering**.

**Package**: `decok.dfcdvadstf.catframe.ModernItem`

---

## Table of Contents

- [ModernItem](#modernitem)
  - [Table of Contents](#table-of-contents)
  - [1. Multi-Layer Texture Rendering](#1-multi-layer-texture-rendering)
    - [Basic Usage](#basic-usage)
    - [Dynamic Layer Count](#dynamic-layer-count)
    - [Per-Layer Coloring](#per-layer-coloring)
    - [Render Pipeline](#render-pipeline)
  - [2. Dual Model Rendering (2D + 3D)](#2-dual-model-rendering-2d--3d)
    - [Usage](#usage)
    - [Registration](#registration)
    - [DualRenderItemModel Internals](#dualrenderitemmodel-internals)
  - [3. IItemJsonModel Auto-Discovery](#3-iitemjsonmodel-auto-discovery)
    - [Three-Layer Discovery Priority](#three-layer-discovery-priority)
    - [Render Takeover Control](#render-takeover-control)
  - [4. Inconsistent Rendering — ItemModel.handles()](#4-inconsistent-rendering--itemmodelhandles)
    - [Mixin Call Chain](#mixin-call-chain)
  - [5. API Reference](#5-api-reference)
    - [Constructors](#constructors)
    - [Layer Configuration](#layer-configuration)
    - [Dual Model API](#dual-model-api)
    - [Vanilla Overrides](#vanilla-overrides)
    - [Fields](#fields)
  - [6. Complete Example](#6-complete-example)

---

## 1. Multi-Layer Texture Rendering

Vanilla `Item` supports at most 1-2 render passes. `ModernItem` unlocks N layers (≥1), each rendering an independent full-bright flat quad.

### Basic Usage

```java
public class ItemLayeredSword extends ModernItem {
    public ItemLayeredSword() {
        super();                                 // Default 1 layer
        setLayerTextureNames(
            "mymod:items/sword_blade",           // Layer 0 — blade
            "mymod:items/sword_guard",           // Layer 1 — guard
            "mymod:items/sword_handle",          // Layer 2 — handle
            "mymod:items/sword_gem"              // Layer 3 — gem
        );
        setUnlocalizedName("layeredSword");
        setCreativeTab(CreativeTabs.tabCombat);
    }
}
```

### Dynamic Layer Count

Set via `setLayerCount(int)` in the constructor:

```java
public class ItemDynamic extends ModernItem {
    public ItemDynamic(int extraLayers) {
        super(1 + extraLayers);                  // Specify layer count in constructor
        // Then set layerIconNames[i] individually
    }
}
```

### Per-Layer Coloring

Override `getColorFromItemStack(ItemStack, int pass)` for independent per-layer colors:

```java
@Override
@SideOnly(Side.CLIENT)
public int getColorFromItemStack(ItemStack stack, int pass) {
    switch (pass) {
        case 0: return 0xFF4444;  // Red
        case 1: return 0x44FF44;  // Green
        case 2: return 0x4444FF;  // Blue
        default: return 0xFFFFFF;
    }
}
```

### Render Pipeline

```
RenderItem.renderItemIntoGUI()
  → requiresMultipleRenderPasses() = true
  → for pass in 0..layerCount-1:
      icon = item.getIcon(stack, pass)
      color = item.getColorFromItemStack(stack, pass)
      drawFlatQuad(icon, color)
```

---

## 2. Dual Model Rendering (2D + 3D)

Call `setModels(inventoryModel, handModel)` to specify separate 2D (inventory) and 3D (in-hand) model paths. The built-in `DualRenderItemModel` automatically dispatches:

| Render Context | Behavior |
|-----------|------|
| GUI / Dropped | 2D inventory model (builtin/generated, with side thickness) |
| First-person / Third-person in-hand | 3D handheld model |

### Usage

```java
public class BlueyPlushyItem extends ModernItem {
    public BlueyPlushyItem() {
        super();
        setModels(
            "item/bluey_inventory",  // 2D model path (GUI / dropped)
            "item/bluey"             // 3D model path (in-hand)
        );
        setUnlocalizedName("bluey_plushy");
    }
}
```

### Registration

During `preInit`, after registering the item, `VanillaModelManager.DataLoading.init()` automatically:
1. Collects texture paths for both models
2. Bakes the models
3. Registers the Forge IItemRenderer

```java
// preInit
BlueyPlushyItem bluey = new BlueyPlushyItem();
GameRegistry.registerItem(bluey, "bluey_plushy");
```

### DualRenderItemModel Internals

`setModels()` creates a `ModernItem.DualRenderItemModel` that implements the `ItemModel` interface:

```java
// handles() returns true — take over all render phases
public boolean handles(RenderPhase phase) { return true; }

// render() dispatches based on phase
public void render(ItemStack stack, RenderPhase phase) {
    if (phase == ITEM_HAND_FIRST_PERSON || phase == ITEM_HAND_THIRD_PERSON) {
        render3D(stack, phase);   // Uses handModelPath
    } else if (phase == ITEM_GUI || phase == DROPPED_ITEM_GROUND) {
        render2D(stack, phase);   // Uses inventoryModelPath
    }
}
```

---

## 3. IItemJsonModel Auto-Discovery

`ModernItem` implements the `IItemJsonModel` interface. During `DataLoading.init()`, CatFrame automatically handles texture collection and model registration — no need to manually edit `model_mappings.json`.

### Three-Layer Discovery Priority

1. `model_mappings.json` explicit entries (highest priority)
2. Item implements `IItemJsonModel` (`getModelPath()` returns the path)
3. Convention path `assets/{namespace}/models/item/{name}.json` lazy discovery

### Render Takeover Control

| Method | Purpose |
|------|------|
| `shouldHandle()` | Global switch — when `false`, CatFrame won't register this item at all |
| `handles(RenderPhase)` | Per-phase fine control — when `false`, falls back to vanilla rendering |

Default behavior: takes over all phases except `ITEM_HAND_FIRST_PERSON` (to avoid breaking bow, spawn egg, etc. vanilla first-person rendering).

---

## 4. Inconsistent Rendering — ItemModel.handles()

If you need finer control (e.g., GUI uses vanilla 2D, in-hand uses custom 3D), implement the `ItemModel` interface directly:

```java
public class MyItemModel implements ItemModel {
    @Override
    public boolean handles(RenderPhase phase) {
        // GUI: don't take over → vanilla 2D icon
        // In-hand: take over → custom 3D model
        return phase != RenderPhase.ITEM_GUI;
    }

    @Override
    public void render(ItemStack stack, RenderPhase phase) {
        UniformRenderPipeline.renderItemQuads(part, stack, phase, display);
    }
}
```
> [!NOTE] 
> This was deprecated hence the item model introduced. For more info [see here](https://github.com/song682/CatFrame/wiki/CatFrame-JSON-Model-System#3-iitemstateprovider--registering-json-model-items)

### Mixin Call Chain

```
RenderJsonItemModel (IItemRenderer)
  ├─ GUI: RenderItem.renderItemIntoGUI()
  │   └─ ItemModel.handles(ITEM_GUI)?
  │       ├─ false → vanilla 2D icon
  │       └─ true  → ItemModel.render()
  │
  └─ In-hand: ItemRenderer.renderItem()
      └─ ItemModel.handles(ITEM_HAND_FIRST/THIRD_PERSON)?
          ├─ false → vanilla in-hand rendering
          └─ true  → ItemModel.render()
```

---

## 5. API Reference

### Constructors

| Method | Description |
|------|------|
| `ModernItem()` | Default 1 layer |
| `ModernItem(int layers)` | Specify layer count (≥1, auto-clamped) |

### Layer Configuration

| Method | Returns | Description |
|------|--------|------|
| `getLayerCount()` | `int` | Current layer count |
| `setLayerCount(int)` | `void` | Dynamically set layer count (must be called before `registerIcons`) |
| `setLayerTextureNames(String...)` | `ModernItem` | Set texture names per layer; first name also calls `setTextureName()` |
| `getLayerIcon(int)` | `IIcon` | Get icon for a specific layer (client-only) |

### Dual Model API

| Method | Returns | Description |
|------|--------|------|
| `setModels(String inventory, String hand)` | `ModernItem` | Set 2D/3D model paths |
| `hasDualModels()` | `boolean` | Whether dual models are configured |
| `getModelPath()` | `String` | IItemJsonModel: returns inventory model path |
| `getHandModelPath()` | `String` | Returns hand model path |
| `createItemModel()` | `ItemModel` | Creates DualRenderItemModel (when dual models) |

### Vanilla Overrides

| Method | Description |
|------|------|
| `requiresMultipleRenderPasses()` | Returns true when layerCount > 1 |
| `getRenderPasses(int)` | Returns layerCount |
| `getIcon(ItemStack, int)` | Returns layerIcons[pass] |
| `getIconFromDamageForRenderPass(int, int)` | Returns layerIcons[pass] |
| `getColorFromItemStack(ItemStack, int)` | Per-layer color (default 0xFFFFFF) |
| `registerIcons(IIconRegister)` | Register all layer textures |
| `getSubItems(Item, CreativeTabs, List)` | Default adds damage=0 |

### Fields

| Field | Type | Description |
|------|------|------|
| `layerIcons` | `IIcon[]` | Registered icon array |
| `layerIconNames` | `String[]` | Texture name array |
| `layerCount` | `int` | Number of render passes |
| `inventoryModelPath` | `String` | 2D inventory model path |
| `handModelPath` | `String` | 3D handheld model path |

---

## 6. Complete Example

```java
package com.example.mymod.item;

import cpw.mods.fml.relauncher.Side;
import cpw.mods.fml.relauncher.SideOnly;
import decok.dfcdvadstf.catframe.ModernItem;
import net.minecraft.creativetab.CreativeTabs;
import net.minecraft.item.Item;
import net.minecraft.item.ItemStack;

import java.util.List;

public class ItemExampleSword extends ModernItem {

    public ItemExampleSword() {
        super(4);  // 4 texture layers
        setLayerTextureNames(
            "mymod:items/blade",    // Layer 0
            "mymod:items/guard",    // Layer 1
            "mymod:items/handle",   // Layer 2
            "mymod:items/gem"       // Layer 3 (colorable)
        );
        setUnlocalizedName("exampleSword");
        setCreativeTab(CreativeTabs.tabCombat);
        setMaxStackSize(1);
        setMaxDamage(250);

        // For dual models:
        // setModels("item/example_sword_2d", "item/example_sword_3d");
    }

    @Override
    @SideOnly(Side.CLIENT)
    public int getColorFromItemStack(ItemStack stack, int pass) {
        if (pass == 3) return 0xFFD700;  // Gem layer: gold
        return 0xFFFFFF;
    }

    @Override
    @SideOnly(Side.CLIENT)
    public void getSubItems(Item item, CreativeTabs tab, List list) {
        list.add(new ItemStack(item, 1, 0));
        list.add(new ItemStack(item, 1, 250));
    }
}
```