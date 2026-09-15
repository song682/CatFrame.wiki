CatFrame can ship **built-in resource packs**: packs that live on the classpath under `builtin_packs/<id>/` — inside the mod jar in production, inside the resource output directory during development. They appear in the vanilla **Resource Packs** screen exactly like ordinary file packs (placed side by side in the same list, same enable/disable/reorder interaction), and the selection is persisted to `options.txt`.

> Client-only: the vanilla `ResourcePackRepository` is a client class, and the mixins backing this feature are declared as client mixins — dedicated servers never touch any of it.

## Package map

Package: `decok.dfcdvadstf.catframe.resources.builtin`

| Class | Role |
| --- | --- |
| `BuiltinPackDescriptor` | Immutable pack identity + translation keys. Deliberately free of Minecraft classes. |
| `BuiltinPackRegistry` | Static registry keyed by pack id. Free of Minecraft classes and safe to call from any thread and any load stage. |
| `BuiltinResourcePack` | `IResourcePack` implementation serving `builtin_packs/<id>/` from the classpath. |
| `BuiltinPackInjector` | Bridges the registry into the vanilla repository rebuild cycle. |
| `BuiltinPackBootstrap` | One-shot startup bootstrap: rebuilds the repository and restores the enabled state on the first refresh after preInit. |
| `BuiltinPackEntry` | Duck interface the repository mixins add to `ResourcePackRepository.Entry`. |

Supporting mixins (declared as `Mixins.NormalMixin.BUILTIN_RESOURCE_PACKS`, config `mixins.catframe.json`):

| Mixin | Job |
| --- | --- |
| `MixinBuiltinResourcePackRepository` | HEAD/RETURN hooks on `updateRepositoryEntriesAll` — capture and re-inject built-in entries. |
| `MixinBuiltinResourcePackRepositoryEntry` | Marker, private-field wiring, and `updateResourcePack()` cancellation for built-in entries. |
| `MixinBuiltinResourcePackListEntryFound` | Swaps the GUI title for the localized pack name at render time. |

The bootstrap is driven by `MixinMinecraftRefreshResources` (declared as `Mixins.NormalMixin.BUILTIN_PACK_BOOTSTRAP`, same config): it forwards the head of `Minecraft.refreshResources()` to `BuiltinPackBootstrap`.

## Lifecycle

1. **Registration** — mods seed `BuiltinPackRegistry` with descriptors (data only; no game class involved). CatFrame registers its own `example` pack from `ClientProxy.preInit`, gated by the `enableBuiltinExampleResource` config. The registry is free of Minecraft classes, so registration itself is safe from any load stage and any thread.
2. **Startup** — `Minecraft.startGame()` constructs the `ResourcePackRepository` **first** and only afterwards hands over to FML (`beginMinecraftLoading` → `loadMods`, then `initializeMods` → preInit). The repository constructor runs its first `updateRepositoryEntriesAll()`; the repository mixins inject whatever built-in entries exist by then, and the vanilla name-matching loop restores their enabled state from `GameSettings.resourcePacks` (loaded from `options.txt`) by matching `builtin/<id>` names. Everything in this project registers from preInit onwards, so the first build has no built-in entries — their injection and restore happens at the startup bootstrap below.
3. **Startup refresh after preInit** — FML refreshes the resources a second time right after `initializeMods` returned; that refresh is the bootstrap point. `BuiltinPackBootstrap` rebuilds the repository — injecting packs registered by ordinary mods in the meantime (preInit, postInit) — and re-runs the name-matching restore before the refresh reads the enabled entries, so such a pack is live on that very launch without visiting the screen.
4. **Resource pack screen** — opening the screen triggers another rebuild. Built-in entries are preserved across rebuilds (the same entry objects are reused, so their bound icon textures stay valid), and packs registered at runtime appear here for the first time.
5. **Done / resource reload** — `Minecraft.refreshResources()` pulls `getResourcePack()` from every enabled entry, so a `BuiltinResourcePack` re-serves its classpath content: edited pack files take effect without a restart.

## Shipping a pack

### 1. Register a descriptor

```java
import decok.dfcdvadstf.catframe.resources.builtin.BuiltinPackDescriptor;
import decok.dfcdvadstf.catframe.resources.builtin.BuiltinPackRegistry;

BuiltinPackRegistry.register(new BuiltinPackDescriptor(
        "example",                                             // id
        "resourcePack.catframe.builtin.example.name",          // display-name key
        "resourcePack.catframe.builtin.example.description")); // description key
```

| Argument | Rule |
| --- | --- |
| `id` | `[a-z0-9_]+` only; it names the classpath folder `builtin_packs/<id>` |
| `nameKey` | translation key of the name shown in the GUI |
| `descriptionKey` | translation key used when the pack ships no readable `pack.mcmeta` |

**The repository name is `builtin/<id>`.** That exact string is what gets written to `options.txt` and what participates in repository entry equality, so it must never be localized — only the GUI title is swapped for the localized name at render time. Keep `id` stable across versions: renaming it silently discards the player's enabled state.

Registering the same `id` twice replaces the previous descriptor and logs a warning.

**When to register:**

| Registration stage | Behaviour |
| --- | --- |
| Earliest load stages (before the repository is constructed) | Included in the very first repository build, so a previously enabled state is restored on that same launch. |
| preInit / postInit (before the startup refresh that follows preInit) | Injected and restored by the startup bootstrap, so a previously enabled state is live on that same launch — no screen visit needed. |
| Runtime registration (after the startup bootstrap) | Appears the next time the repository rebuilds (opening the Resource Packs screen). The enabled state **cannot be restored automatically** — such a registration only ever runs after the bootstrap — so such packs start disabled on every launch and must be re-enabled by the player. |

### 2. Add the assets

```
src/main/resources/builtin_packs/<id>/
├── pack.mcmeta              # optional
├── pack.png                 # optional icon
└── assets/<domain>/...      # required: at least one all-lowercase domain
```

`pack.mcmeta` — a translatable description is enough (same shape as the shipped example):

```json
{
  "pack": {
    "pack_format": 1,
    "description": { "translate": "resourcePack.catframe.builtin.example.description" }
  }
}
```

Fallback chains:

- **Description** — the `pack.mcmeta` description when readable; otherwise synthesized from `descriptionKey`, so the GUI never shows "Invalid pack.mcmeta (or missing 'pack' section)".
- **Icon** — the pack's own `pack.png` → the vanilla default pack icon → a transparent 16×16 placeholder.

Domains are discovered from the classpath at reload time: dev resource output and production jars are both supported, including jars whose directory entries were stripped (a real file anchor is used instead).

### 3. Add the translation keys

The name and description are resolved through vanilla `I18n` / `StatCollector` at display time. CatFrame injects the JSON lang files from `assets/<modid>/lang/*.json` into Forge's `LanguageRegistry`, so keys placed there are visible to both vanilla lookup and CatFrame's own text pipeline:

```json
{
  "resourcePack.catframe.builtin.example.name": "Example Built-in Pack",
  "resourcePack.catframe.builtin.example.description": "Demonstration assets shipped by CatFrame"
}
```

Classic `.lang` files loaded through any enabled resource pack work as usual. Because the keys are looked up independently of the pack itself, they resolve whether or not the pack is currently enabled.

## For players

1. Open **Options → Resource Packs**.
2. Built-in packs are listed at the top of the available column, in registration order.
3. Enable and reorder them exactly like file packs; **Done** saves the selection to `options.txt` (as `resourcePacks:["builtin/example", ...]`) and reloads the resources.

## Guarantees and behaviour notes

- Built-in entries are inserted at the **head** of the repository entry list, in registration order.
- No filesystem access: the entry's backing `File` is a fake path that is never opened, `updateResourcePack()` is cancelled for built-in entries, and the pack is deliberately not `Closeable` (a classpath pack holds no file handle).
- Entry objects survive rebuilds, so dynamic icon textures are not leaked.
- The pack only contributes domains that are all-lowercase; a pack without any `assets/<domain>/` folder contributes no resources.
