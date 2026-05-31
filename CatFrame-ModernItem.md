# ModernItem

`ModernItem` is a drop-in upgrade to `net.minecraft.item.Item` that gives you two things vanilla items don't: unlimited texture layers and separate 2D/3D rendering control.

---

## Table of Contents

- [1. Multi-layer Texture Rendering](#1-multi-layer-texture-rendering)
  - [1.1 Basic Usage](#11-basic-usage)
  - [1.2 Dynamic Layer Count](#12-dynamic-layer-count)
  - [1.3 Per-layer Tinting](#13-per-layer-tinting)
  - [1.4 Render Pipeline](#14-render-pipeline)
- [2. Asymmetric Rendering (2D GUI / 3D Hand)](#2-asymmetric-rendering-2d-gui--3d-hand)
  - [2.1 How It Works](#21-how-it-works)
  - [2.2 Controlling It](#22-controlling-it)
- [3. Model System Compatibility](#3-model-system-compatibility)
  - [3.1 Workflow](#31-workflow)
  - [3.2 JSON Model Registration](#32-json-model-registration)
- [4. API Reference](#4-api-reference)
- [5. Complete Example](#5-complete-example)

---

## 1. Multi-layer Texture Rendering

Vanilla `Item` is limited to 1-2 render passes (`requiresMultipleRenderPasses()` / `getRenderPasses()`). `ItemModern` unlocks unlimited layers (≥1), rendering an independent full-bright flat quad per layer.

### 1.1 Basic Usage

```java
public class ItemLayeredSword extends ModernItem {
    public ItemLayeredSword() {
        super();                                 // default 1 layer
        setLayerTextureNames(
            "mymod:items/sword_blade",           // layer 0 — blade
            "mymod:items/sword_guard",           // layer 1 — guard
            "mymod:items/sword_handle",          // layer 2 — handle
            "mymod:items/sword_gem"              // layer 3 — gem
        );
        setUnlocalizedName("layeredSword");
        setCreativeTab(CreativeTabs.tabCombat);
    }
}
```

### 1.2 Dynamic Layer Count

Need a variable layer count? Set it in the constructor via `setLayerCount(int)`:

```java
public class ItemDynamic extends ItemModern {
    public ItemDynamic(int extraLayers) {
        super(1 + extraLayers);                  // specify layers in constructor
        // set layerIconNames[i] = "..." individually later
    }
}
```

### 1.3 Per-layer Tinting

Override `getColorFromItemStack(ItemStack, int pass)` to tint each layer independently — great for dyeable items:

```java
@Override
@SideOnly(Side.CLIENT)
public int getColorFromItemStack(ItemStack stack, int pass) {
    switch (pass) {
        case 0: return 0xFF4444;  // red — first layer
        case 1: return 0x44FF44;  // green — second layer
        case 2: return 0x4444FF;  // blue — third layer
        default: return 0xFFFFFF; // white
    }
}
```

### 1.4 Render Pipeline

Here's how vanilla's `RenderItem.renderItemIntoGUI()` works when `ModernItem` is involved:

1. Checks `requiresMultipleRenderPasses()` → `true`
2. Loops `0 .. getRenderPasses(meta) - 1`
3. Each iteration grabs the layer's `IIcon` via `getIcon(stack, pass)`
4. Gets the colour via `getColorFromItemStack(stack, pass)`
5. Draws a full-bright flat quad

```
 ┌──────────────────────────────────────────────┐
 │  RenderItem.renderItemIntoGUI()              │
 │                                              │
 │  for pass in 0..layerCount-1:                │
 │    icon = item.getIcon(stack, pass)          │
 │    color = item.getColorFromItemStack(...)   │
 │    drawFlatQuad(icon, color)                 │
 └──────────────────────────────────────────────┘
```

---

## 2. Asymmetric Rendering (2D GUI / 3D Hand)

### 2.1 How It Works

This behaviour is **already baked into Vanilla Minecraft 1.7.10** — `ModernItem` just exposes it cleanly:

| Rendering Context | Behaviour | Control |
|------------------|-----------|---------|
| Inventory / GUI | **Always 2D flat** | Unaffected by `isFull3D()` |
| Held (first/third person) | `isFull3D() == true` → 3D render | `setFull3D()` / `setRender3DInHand()` |

`ModernItem` calls `setFull3D()` by default, so handheld 3D is enabled out of the box.

### 2.2 Controlling It

```java
// Enable handheld 3D (default)
item.setRender3DInHand(true);

// Disable handheld 3D → held item stays 2D flat (like paper, map, etc.)
item.setRender3DInHand(false);

// Query current state
boolean is3D = item.shouldRender3DInHand();
```

> **Note**: Vanilla has no "unset `setFull3D`" API. `setRender3DInHand(false)` only sets an internal flag. Check `shouldRender3DInHand()` in your Mixin if you want full control via this flag.

---

## 3. Model System Compatibility

`ModernItem` is a plain subclass of `Item`, so it works with CatFrame's JSON Model system (`VanillaModelManager` + Mixin) — no special wiring needed.

### 3.1 Workflow

```mermaid
graph TB
    IM["ModernItem<br/>(extends Item)"]
    IM --> P1["Icon Path<br/>(vanilla)"]
    IM --> P2["JSON Model<br/>(model system)"]
    IM --> P3["Both"]

    P1 --> R1["Vanilla<br/>multi-pass<br/>rendering"]
    P2 --> R2["MixinRenderItem<br/>+ MixinItemRenderer<br/>+ VanillaModelManager"]
    P3 --> R3["Icon used as fallback<br/>Model has priority"]
```

- **GUI rendering**: `MixinRenderItem` intercepts `RenderItem.renderItemIntoGUI()`, calls `VanillaModelManager.renderItem()`
- **Handheld 3D rendering**: `MixinItemRenderer` intercepts `ItemRenderer.renderItem()`, calls `VanillaModelManager.renderItemInHand()`
- Both check `VanillaModelManager.hasItemModel(Item)` to decide JSON model or vanilla path

### 3.2 JSON Model Registration

Register in `assets/<namespace>/model_mappings.json`:

```json
{
  "items": {
    "layeredSword": "mymod:item/layered_sword"
  }
}
```

Corresponding model file `assets/mymod/models/item/layered_sword.json`:

```json
{
  "parent": "item/generated",
  "textures": {
    "layer0": "mymod:items/sword_blade",
    "layer1": "mymod:items/sword_guard",
    "layer2": "mymod:items/sword_handle",
    "layer3": "mymod:items/sword_gem"
  }
}
```

---

## 4. API Reference

### Constructors

| Method | Description |
|--------|-------------|
| `ItemModern()` | Default 1 layer |
| `ItemModern(int layers)` | Specify layer count (clamped to ≥1) |

### Layer Configuration

| Method | Returns | Description |
|--------|---------|-------------|
| `getLayerCount()` | `int` | Current layer count |
| `setLayerCount(int layers)` | `void` | Dynamically set layer count (call before `registerIcons`) |
| `setLayerTextureNames(String...)` | `ItemModern` | Set texture names per layer, updates layer count. First name also calls `setTextureName()` |
| `getLayerIcon(int layer)` | `IIcon` | Get the icon for a specific layer (client-side only) |

### 3D Handheld

| Method | Returns | Description |
|--------|---------|-------------|
| `setRender3DInHand(boolean)` | `ItemModern` | Enable/disable handheld 3D (default `true`) |
| `shouldRender3DInHand()` | `boolean` | Query handheld 3D state |

### Vanilla Overrides

| Method | Description |
|--------|-------------|
| `requiresMultipleRenderPasses()` | Returns `true` when `layerCount > 1` |
| `getRenderPasses(int)` | Returns `layerCount` |
| `getIcon(ItemStack, int)` | Returns `layerIcons[pass]` |
| `getIconFromDamageForRenderPass(int, int)` | Returns `layerIcons[pass]` |
| `getColorFromItemStack(ItemStack, int)` | Per-layer colour (default `0xFFFFFF`) |
| `registerIcons(IIconRegister)` | Register all layer textures |
| `getSubItems(Item, CreativeTabs, List)` | Adds `damage=0` `ItemStack` by default |

### Fields

| Field | Type | Description |
|-------|------|-------------|
| `layerIcons` | `IIcon[]` | Registered icon array (client-side only) |
| `layerIconNames` | `String[]` | Texture name array |
| `layerCount` | `int` | Number of render passes |
| `render3DInHand` | `boolean` | Handheld 3D flag |

---

## 5. Complete Example

```java
package com.example.mymod.item;

import cpw.mods.fml.relauncher.Side;
import cpw.mods.fml.relauncher.SideOnly;
import decok.dfcdvadstf.catframe.model.ItemModern;
import net.minecraft.creativetab.CreativeTabs;
import net.minecraft.item.Item;
import net.minecraft.item.ItemStack;

import java.util.List;

/**
 * Example: a 4-layer textured sword — 2D layered rendering in GUI,
 * 3D rendering when held in hand.
 */
public class ItemExampleSword extends ItemModern {

    public ItemExampleSword() {
        super(4);  // 4 texture layers
        setLayerTextureNames(
            "mymod:items/blade",    // layer 0 — blade
            "mymod:items/guard",    // layer 1 — guard
            "mymod:items/handle",   // layer 2 — handle
            "mymod:items/gem"       // layer 3 — gem (dyeable)
        );
        setUnlocalizedName("exampleSword");
        setCreativeTab(CreativeTabs.tabCombat);
        setMaxStackSize(1);
        setMaxDamage(250);                    // durability
    }

    // --- Optional: tint the gem layer ---

    @Override
    @SideOnly(Side.CLIENT)
    public int getColorFromItemStack(ItemStack stack, int pass) {
        if (pass == 3) {
            return 0xFFD700;  // gold gem
        }
        return 0xFFFFFF;      // other layers: white (original tint)
    }

    // --- Optional: sub-item support ---

    @Override
    @SideOnly(Side.CLIENT)
    public void getSubItems(Item item, CreativeTabs tab, List list) {
        list.add(new ItemStack(item, 1, 0));   // brand new
        list.add(new ItemStack(item, 1, 250)); // damaged
    }
}
```

---

That's it — `ModernItem` layers up your item rendering while keeping the JSON model system accessible. Whether you want a multi-textured 2D icon or a full 3D handheld model, you're covered.
