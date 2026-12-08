# Minecraft mods (Fabric, NeoForge, Forge), datapacks and Bedrock add-ons

Mods change the game itself, and every player installs them. Datapacks change data with no code. Bedrock add-ons
are for phones, consoles and Windows Bedrock. Checked December 2026. For server-only plugins, see
`minecraft-plugins.md`.

## Contents

- [Choosing a loader](#choosing-a-loader)
- [Versions: the 26.x era](#versions-the-26x-era)
- [Project layout](#project-layout)
- [Architecture rules](#architecture-rules)
- [Modern APIs only](#modern-apis-only)
- [Testing](#testing)
- [Datapacks](#datapacks)
- [Bedrock add-ons](#bedrock-add-ons)
- [Checklists for the toolkit prompts](#checklists-for-the-toolkit-prompts)
- [Docs](#docs)

## Choosing a loader

| Loader | Choose it when |
|---|---|
| **Fabric** (default) | Most mods, especially QoL, client, HUD and small content mods. Updates fast to new versions. Modular Fabric API; changes often go through mixins |
| **NeoForge** | Big content or tech mods and modpacks. Rich events, capabilities and data maps, so fewer mixins are needed |
| **MinecraftForge** | Only when the user's modpack or server requires it. It is still maintained, but its API has diverged from NeoForge. Never mix `net.minecraftforge` and `net.neoforged` code |
| **Multiloader** | Fabric and NeoForge from one codebase: the MultiLoader-Template (common, fabric, neoforge) or Architectury. Stonecutter builds several Minecraft versions. Not for a first mod |

**Ask which Minecraft version they play.** Modpacks often stay on one version for a long time; 1.21.1 is still a
big modpack version. The rules below are for 26.x. For 1.21.x: Java 21, Yarn or Mojang mappings on Fabric,
`ResourceLocation` instead of `Identifier`, and that version's docs.

## Versions: the 26.x era

- **Minecraft Java 26.3** (Sep 2026) is the current stable; 26.4 is due in December 2026. The last 1.x was
  1.21.11.
- **Java 25** for 26.x.
- **Unobfuscated since 26.1:** the game ships with Mojang's real names. No mappings, no intermediary, no remapping.
  **Yarn is discontinued after 1.21.11.** Mojang names also changed: `ResourceLocation` is now
  `net.minecraft.resources.Identifier`.
- **Fabric:** Loom 1.19.x (plugin `net.fabricmc.fabric-loom`, which does not remap), Loader 0.20.x, Fabric API
  0.169.x+26.3. No `mappings` line, and `implementation` instead of `modImplementation`. Generate the project at
  https://fabricmc.net/develop/template: it sets the current versions.
- **NeoForge 26.3.0.x** (Minecraft version plus build number; `-beta` means the API is still changing) with
  ModDevGradle 2.0.x (`net.neoforged.moddev`). Start from the MDK at https://neoforged.net/mod-generator/ or the
  NeoForge MDK repositories.

## Project layout

**Fabric** (the template splits client code into its own source set):

```text
src/main/java/<pkg>/
  <Mod>.java              # ModInitializer: calls each registry class, registers payloads and server handlers
  registry/               # ModItems, ModBlocks, ModEntities, ModDataComponents, ModSounds, ModCreativeTabs
  network/                # payload records (CustomPacketPayload + StreamCodec)
  <feature>/              # logic grouped by feature
src/client/java/<pkg>/
  <Mod>Client.java        # ClientModInitializer: renderers, screens, keybinds, HUD, client payload handlers
  datagen/                # data generators (models, lang, loot, recipes, tags)
src/main/resources/
  fabric.mod.json  <modid>.mixins.json
  assets/<modid>/         # textures, lang, sounds (models and blockstates come from datagen)
  data/<modid>/           # hand-written data only (worldgen JSON); the rest from datagen
src/gametest/             # GameTests
```

**NeoForge:** a `@Mod("<modid>")` class whose constructor takes `(IEventBus modBus, ModContainer container)` and
registers the `DeferredRegister`s on `modBus`; client-only code in a class marked `@Mod(value = "<modid>", dist =
Dist.CLIENT)`; metadata in `META-INF/neoforge.mods.toml` (the MDK keeps it in its templates folder).

## Architecture rules

- **Sides.** The logical server owns all game state. Rendering, screens, keybinds, HUD and sounds-on-screen are
  client only: on Fabric in `src/client`, on NeoForge in `Dist.CLIENT` classes. Client classes referenced from
  common code crash dedicated servers. Test on a dedicated server, not only single-player.
- **Registration through registries:** Fabric `Registry.register(BuiltInRegistries.ITEM, id, item)` in an
  initializer; NeoForge `DeferredRegister.createItems(MODID)`, `createBlocks`, `createDataComponents`, with
  `registerSimpleItem`, `registerSimpleBlock` and `registerSimpleBlockItem`.
- **Items and blocks need their registry id before construction** (since 1.21.2): the properties carry the key
  (`.setId(...)`). NeoForge's `register...` helpers and the Fabric docs' helper method do this; hand-rolled code
  often forgets it and crashes at startup.
- **Datagen, not hand-written JSON,** for models, blockstates, item models, lang, loot tables, recipes, tags and
  advancements. Hand-written JSON drifts from the code. Run the datagen task after each content change.
- **Item data in data components** (`stack.get(DataComponents.X)`, custom `DataComponentType`s with a codec and a
  stream codec). Item NBT tags were removed in 1.20.5.
- **Networking:** payload records implementing `CustomPacketPayload`, with a `StreamCodec`. Fabric:
  `PayloadTypeRegistry` and `ServerPlayNetworking`/`ClientPlayNetworking` receivers. NeoForge:
  `RegisterPayloadHandlersEvent` with `registrar("1").playToServer(...)`/`playToClient(...)`. The server
  validates every value from a client payload: range, cooldown, permission, and distance to any position it names.
- **Mixins last:** use events and the loader API first. When a mixin is needed, use MixinExtras
  (`@WrapOperation`, `@ModifyExpressionValue`, `@WrapWithCondition`) and keep it small. Never `@Overwrite`; avoid
  `@Redirect`. Client mixins go in the client mixin config.
- **Config:** NeoForge `ModConfigSpec` (built in); Fabric: a config library (YACL, owo-config) plus Mod Menu
  integration, or a simple JSON file.
- **Assets:** models and animations from Blockbench; 16x16 textures; sounds through `sounds.json`.
- All tunables (damage, cooldowns, spawn weights, ore counts) are in config or data files, not literals in logic.

## Modern APIs only

| Do not use | Use instead | Why |
|---|---|---|
| Yarn names (`PlayerEntity`, `ServerPlayerEntity`, `World`, `MinecraftClient`, `Text`, `net.minecraft.util.math.BlockPos`) | Mojang names (`Player`, `ServerPlayer`, `Level`, `Minecraft`, `Component`, `net.minecraft.core.BlockPos`) | Yarn is discontinued; 26.x is Mojang-named |
| `mappings(...)`, `modImplementation`, `remapJar`, `intermediary` in 26.x builds | No mappings line; `implementation`; no remap | The game is unobfuscated |
| `ResourceLocation` / `new ResourceLocation(ns, path)` | `Identifier` (Mojang's new name), made with its static factory, not `new` | Renamed in the 26.x names |
| Item NBT (`getTag`, `getOrCreateTag`, `getNbt`) | Data components | NBT on stacks was removed in 1.20.5 |
| `SimpleChannel`, `PacketByteBuf` channel packets | `CustomPacketPayload` + `StreamCodec` | The old networking is gone |
| Forge-era NeoForge code: `FMLJavaModLoadingContext.get()`, `net.minecraftforge.*` imports, `LazyOptional` capabilities | Constructor-injected `IEventBus`, `net.neoforged.*`, NeoForge capabilities (`BlockCapability`, `RegisterCapabilitiesEvent`) | APIs diverged after the 2023 split |
| Worldgen in code (`BiomeLoadingEvent`, features registered in Java) | JSON configured and placed features, plus biome modifiers (NeoForge) or `BiomeModifications` (Fabric) | Data-driven since 1.18-1.19 |
| Hand-written model, loot and recipe JSON | Datagen | Fewer mistakes |
| `@Overwrite` and `@Redirect` mixins | Events or API first; MixinExtras injectors | Compatibility with other mods |
| Rendering code from older tutorials (`MatrixStack`, `DrawableHelper`, immediate `RenderSystem` calls) | The current version's rendering API (`GuiGraphics`, its render pipelines and the HUD callbacks); check the docs for the pinned version | Rendering changed a lot during 1.21.x |
| Java 17 or 21 for 26.x | Java 25 | Required |
| A hard-coded `pack_format` | `min_format` / `max_format` in `pack.mcmeta`, values from the version's changelog | Formats became major.minor in 1.21.9 |

## Testing

- `./gradlew runClient` for play testing; `./gradlew runServer` for a **dedicated server** (catches client code
  on the server side).
- The datagen run (Fabric `runDatagen`; NeoForge's data run in the MDK) after content changes; commit the output.
- GameTests: Fabric puts them in `src/gametest` (`@GameTest` methods; `FabricClientGameTest` for client tests);
  NeoForge has a `gameTestServer` run.
- `./gradlew build` puts the jar in `build/libs/`.
- Logs: `run/logs/latest.log`; crashes: `run/crash-reports/`. Paste the whole crash report into the bug prompt.

## Datapacks

For recipes, loot tables, advancements, predicates, item modifiers, damage types, tags, worldgen, structures and
logic in functions (`.mcfunction`, with macro functions). No Java at all.

- `pack.mcmeta` with `min_format` and `max_format` for the target version (from the changelog; do not guess).
- Tell the AI to produce JSON that matches the misode generators for the exact version
  (https://misode.github.io); the user can paste it there to check.
- The Spyglass VS Code extension validates commands and JSON.
- Test with `/reload` in a world, and `/datapack list` to confirm it is loaded.

## Bedrock add-ons

- A behavior pack (logic, entities, items, blocks, scripts) and a resource pack (models, textures, sounds, UI).
- **Script API:** `@minecraft/server` 2.x (2.11 is the latest stable) and `@minecraft/server-ui` 2.x for forms,
  in TypeScript. Pin the module versions in `manifest.json` to stable versions; beta APIs need the "Beta APIs"
  experiment and break often.
- Events: `world.afterEvents.*` for reactions; `world.beforeEvents.*` can cancel but cannot change the world, so
  defer changes with `system.run(() => ...)`.
- Custom components (blocks and items) are registered in `system.beforeEvents.startup`.
- UI: use server-ui forms. Do not build on JSON UI (Ore UI is replacing it).
- Tools: Mojang's `@minecraft/core-build-tasks` or Regolith for building, bridge. as an editor, Blockbench for
  models.
- Test: turn on the Content Log (Settings > Creator) to see script errors; `/reload` reloads scripts.
- Bedrock versions are numbered 26.0, 26.10 ... 26.70.

## Checklists for the toolkit prompts

**Security pass (mods with networking):**
- Every client-to-server payload is validated on the server: ranges, cooldowns, permissions, distance, item in hand.
- The server never trusts a client's claim about damage, position or inventory.
- No client-only class is referenced from common code.
- Mixins target stable methods and fail safely if another mod changes them.

**Release check:**
- It runs on a dedicated server and in single-player, with no errors in the log.
- The datagen output is committed; no missing textures (no purple-and-black blocks) and no missing lang keys.
- `fabric.mod.json` / `neoforge.mods.toml`: the dependencies and version ranges are right, and `environment` or
  `side` is set correctly (client-only mods do not demand server installs).
- License, icon, description and screenshots for Modrinth or CurseForge; supported versions listed.

## Docs

- Fabric: https://docs.fabricmc.net · template: https://fabricmc.net/develop/template
- NeoForge: https://docs.neoforged.net · MDK generator: https://neoforged.net/mod-generator/
- MixinExtras: https://github.com/LlamaLad7/MixinExtras/wiki
- Minecraft Wiki (data formats, IDs, commands): https://minecraft.wiki
- Datapack generators: https://misode.github.io
- Bedrock: https://learn.microsoft.com/minecraft/creator/ · https://wiki.bedrock.dev
- MultiLoader-Template: https://github.com/jaredlll08/MultiLoader-Template · Architectury: https://docs.architectury.dev
