# Minecraft plugins (Paper, Folia, Velocity)

Server-side plugins: players join with the normal game, and the plugin adds commands, game modes, GUIs, items
(vanilla items with custom data and an optional resource pack), mobs and rules. Checked December 2026.

## Contents

- [Plugin, mod, datapack or Bedrock?](#plugin-mod-datapack-or-bedrock)
- [Versions](#versions)
- [Build setup](#build-setup)
- [Project layout](#project-layout)
- [Architecture rules](#architecture-rules)
- [Threading](#threading-the-top-cause-of-crashes)
- [Modern APIs only](#modern-apis-only)
- [Security and stability](#security-and-stability)
- [Testing](#testing)
- [Integrations](#integrations)
- [Velocity proxy plugins](#velocity-proxy-plugins)
- [Checklists for the toolkit prompts](#checklists-for-the-toolkit-prompts)
- [Docs](#docs)

## Plugin, mod, datapack or Bedrock?

| The idea needs | Build |
|---|---|
| Commands, minigames, economy, ranks, GUIs, custom rules, bosses made from vanilla mobs, custom items as vanilla items with custom data | **Paper plugin** (this file) |
| Custom item and block looks without client mods | Plugin + a server resource pack (`item_model` components, custom models). Blocks are limited: display entities or note-block tricks |
| Truly new blocks, mobs, dimensions, rendering, HUD, keybinds | **Mod** (`minecraft-mods.md`): every player installs it |
| Recipes, loot, advancements, worldgen tweaks, simple game logic with functions | **Datapack** (`minecraft-mods.md`): no Java at all |
| Phones, consoles, Windows Bedrock | **Bedrock add-on** (`minecraft-mods.md`) |
| One server network across several servers (lobby, games) | Paper plugins + a **Velocity** proxy plugin |

## Versions

- **Minecraft Java** now uses year.drop numbers: 26.1, 26.2, 26.3 (Sep 2026) is the current stable; 26.4 is due
  in December 2026. The last 1.x version was **1.21.11**, and there will be no 1.22.
- **Java 25** is required for 26.x. Java 21 for 1.21.x.
- **Unobfuscated:** since 26.1 the game ships with Mojang's real names. There is no remapping and no Spigot
  mappings.
- **Paper 26.3** (stable). Dependency: `io.papermc.paper:paper-api:26.3.build.+`. The old `-R0.1-SNAPSHOT`
  format applies only to 1.21.x and older (`1.21.11-R0.1-SNAPSHOT`).
- **Folia 26.3** (stable). **Velocity 4.3.x**. **Adventure 5.x** is bundled with Paper, so do not shade it.
- **Ask which version their server runs.** Many servers stay on 1.21.x for months. Pin the server's version, not
  the newest one, and use the matching Java and dependency format.

## Build setup

Gradle with the Kotlin DSL. A template from the Paper docs or the Minecraft Development plugin for IntelliJ is the
easiest start. The core of `build.gradle.kts`:

```kotlin
plugins {
    java
    id("xyz.jpenilla.run-paper") version "3.1.0"   // ./gradlew runServer starts a test server
}
repositories {
    mavenCentral()
    maven("https://repo.papermc.io/repository/maven-public/")
}
dependencies {
    compileOnly("io.papermc.paper:paper-api:26.3.build.+")
}
java { toolchain.languageVersion = JavaLanguageVersion.of(25) }
tasks.runServer { minecraftVersion("26.3") }
```

- Libraries from Maven Central: list them under `libraries:` in `plugin.yml`, and the server downloads them at
  startup. Shade (with `com.gradleup.shadow`, relocating packages) only when that cannot work.
- **Internals (NMS):** avoid them. If they are truly needed: paperweight-userdev 2.x with
  `paperweight.paperDevBundle("26.3.build.+")`, using Mojang names and no `reobfJar`.
- `plugin.yml` is the default. Use `paper-plugin.yml` only when a bootstrapper is needed (registry changes,
  datapack discovery); that API is still experimental.

## Project layout

```text
src/main/java/<group>/<plugin>/
  <Name>Plugin.java     # onEnable/onDisable only: build the services, register listeners and commands
  command/              # Brigadier command trees
  listener/             # thin event listeners that call services
  service/              # game logic: ArenaService, EconomyService, CooldownService
  data/                 # storage: repositories (SQLite/MySQL via HikariCP), records for models
  config/               # typed config objects loaded from config.yml
  gui/                  # inventory menus
  util/
src/main/resources/
  plugin.yml            # name, version, main, api-version, permissions, libraries, folia-supported
  config.yml            # every tunable
  messages.yml          # every player-facing text, as MiniMessage
src/test/java/...       # MockBukkit tests
```

## Architecture rules

- The main class is thin. Services are created in `onEnable` and passed in through constructors; no static
  state or singletons beyond what Bukkit forces.
- Listeners and commands are thin: they check permissions and arguments, then call a service.
- Players are keyed by **UUID**, never by name. Maps keyed by UUID are cleaned on quit.
- Every tunable is in `config.yml`, loaded into a typed object; `/<plugin> reload` rebuilds it.
- Every message is a MiniMessage string in `messages.yml` with named placeholders (`<player>`, `<amount>`).
- Custom items carry an id in the `PersistentDataContainer` (a `NamespacedKey`; `PersistentDataKey<T>` in 26.3+).
  Never recognise items by name or lore.
- Player data: load it off the main thread (for example in `AsyncPlayerPreLoginEvent`), cache it, save it async on
  quit and every few minutes, and save it synchronously in `onDisable`.
- Commands declare their permissions in `plugin.yml` with defaults (`default: op` for admin).

## Threading (the top cause of crashes)

- **Paper:** the Bukkit API (worlds, blocks, entities, players, inventories) may only be used on the main thread.
  Database, file and HTTP work goes async. Come back to the main thread to touch the world:
  `Bukkit.getScheduler().runTask(plugin, () -> ...)`.
- Never call `.join()` or `.get()` on a future on the main thread, and never sleep on it.
- **Folia:** there is no single main thread. Use `entity.getScheduler()`, `Bukkit.getRegionScheduler()` (for a
  location), `Bukkit.getGlobalRegionScheduler()` and `Bukkit.getAsyncScheduler()`, and set
  `folia-supported: true`. `BukkitScheduler` throws on Folia.
- These Folia schedulers also exist on Paper. If the plugin might ever run on Folia, use them from the start.

## Modern APIs only

| Do not use | Use instead | Why |
|---|---|---|
| `ChatColor`, `§` and `&` codes, `translateAlternateColorCodes` | Adventure `Component`s with MiniMessage: `MiniMessage.miniMessage().deserialize("<green>Paid <amount>", Placeholder.unparsed("amount", s))` | Paper's text is Components; the legacy codes are deprecated |
| String methods: `sendTitle(String...)`, `setDisplayName`, `getDisplayName`, `ItemMeta#setDisplayName`/`setLore` | `showTitle(Title.title(...))`, `displayName(Component)`, `ItemMeta#displayName`/`lore(List<Component>)`, or data components | Deprecated |
| `AsyncPlayerChatEvent` | `AsyncChatEvent` (Paper) | Deprecated |
| `commands:` in plugin.yml + `CommandExecutor`/`TabCompleter` | Brigadier: `getLifecycleManager().registerEventHandler(LifecycleEvents.COMMANDS, e -> e.registrar().register(Commands.literal("arena")...build()))`, or `BasicCommand` for simple ones | Typed arguments, suggestions and validation on the client |
| `spigot-api` or `bukkit` dependencies; `1.21.x-R0.1-SNAPSHOT` for 26.x | `io.papermc.paper:paper-api:26.3.build.+` | Paper is a hard fork; new version format |
| Java 17 or 21 for 26.x | Java 25 | Required |
| NMS through Spigot mappings, `reobfJar`, versioned `org.bukkit.craftbukkit.v1_20_R3` packages | The Paper API; if unavoidable, paperweight-userdev 2.x with Mojang names | The game is unobfuscated; Paper dropped its remapper |
| `ItemMeta` and NBT libraries for vanilla item properties | The Data Component API: `stack.setData(DataComponentTypes.MAX_STACK_SIZE, 1)`, `getData`, `unsetData` | Native and typed |
| `Sound.valueOf(...)`, `Enchantment.getByName(...)`, treating registry types as enums | The constants (`Sound.ENTITY_PLAYER_LEVELUP`) or registry lookups by key (`RegistryAccess.registryAccess().getRegistry(RegistryKey.ENCHANTMENT)`) | They are registries now, not enums |
| `Attribute.GENERIC_MAX_HEALTH` | `Attribute.MAX_HEALTH` (renamed in 1.21.2) | Renamed |
| `PotionBrewer` | Data-driven `BrewingRecipe` | Deprecated in 26.3 |
| `Bukkit.getOfflinePlayer(String name)` | Look players up by UUID, or `getOfflinePlayerIfCached(name)` | The name lookup can block on a web request |
| Holograms and NPC plugins for simple floating text | `TextDisplay`, `ItemDisplay` and `BlockDisplay` entities | Built in, no dependency |
| `new BukkitRunnable(){...}.runTaskTimer` everywhere | `Bukkit.getScheduler().runTaskTimer(plugin, task -> ..., delay, period)`, or Folia schedulers | Simpler; works with lambdas |
| `Dialog`-like chat menus made of clickable text | The Dialog API (`io.papermc.paper.dialog`) for forms and confirmations | Native UI |

## Security and stability

- A permission check on every command, subcommand and admin GUI action.
- **GUIs:** identify your menus by a custom `InventoryHolder`, not by title. Cancel `InventoryClickEvent` *and*
  `InventoryDragEvent`. Handle shift-click, number keys, double-click collect and the offhand-swap key (all are
  dupe routes).
- Money is `long` cents or `BigDecimal`, never `double`. Change balances in one place, atomically.
- SQL only through prepared statements: player names and chat text reach queries.
- Abilities check cooldowns and range on the server. Do not trust what the client claims, such as reach or speed.
- Close plugin inventories and save data in `onDisable`, so a reload or restart does not dupe items.
- Watch MSPT and TPS with spark (`/spark profiler`); nothing heavy per tick per player.
- **Minecraft Usage Guidelines (EULA):** servers may sell cosmetics, not gameplay advantages. Keep
  monetization ideas cosmetic.

## Testing

- `./gradlew runServer` starts a Paper test server with the plugin; join `localhost` with the game. Multiplayer
  tests need a second account or a friend.
- `./gradlew build` puts the jar in `build/libs/`.
- Unit tests: MockBukkit (`org.mockbukkit.mockbukkit:mockbukkit-v26.3`, JUnit 5) for services and commands.
- Logs: the server console and `logs/latest.log`. Paste the whole stack trace into the bug prompt.
- Lag: `/spark profiler start`, play, then `/spark profiler stop` and share the link.

## Integrations

Add only what the brief needs, as `softdepend` when it is optional.

| Plugin or library | Use it for |
|---|---|
| Vault API (or a maintained fork) | The shared economy interface other plugins expect |
| LuckPerms API | Groups, ranks, meta |
| PlaceholderAPI | `%yourplugin_level%` placeholders for scoreboards and chat |
| WorldGuard / WorldEdit | Regions, schematics, arena pasting |
| PacketEvents | Packet-level features (fake entities, client-side changes) |
| Citizens or FancyNpcs | NPCs |
| InvUI or Triumph GUI | Inventory menus with paging |
| HikariCP + SQLite / MySQL / MariaDB | Storage with a connection pool |
| Configurate | Typed configs, when YAML through Bukkit's config is not enough |
| bStats | Anonymous usage metrics |

## Velocity proxy plugins

- `com.velocitypowered:velocity-api` (4.3.x), a main class with `@Plugin`, `@Subscribe` event methods, and
  Adventure for text.
- Proxy plugins cannot touch worlds. Send data to backend servers with plugin messages, or Redis for bigger
  networks.
- Modern forwarding: the backends run in Velocity mode with the shared secret, never in offline mode open to the
  internet.

## Checklists for the toolkit prompts

**Security pass:**
- Every command and GUI action checks permissions.
- GUIs cancel clicks and drags, and handle shift-click, number keys, double-click and offhand swap.
- No world access from async threads; no blocking calls on the main thread.
- SQL uses prepared statements.
- Money is not stored as double; balance changes are atomic.
- Data is saved on quit and on disable.
- Player input (names, chat, sign text) is never put into commands or MiniMessage tags unescaped (use
  `Placeholder.unparsed`).

**Release check:**
- `plugin.yml` has the right `api-version`, permissions and `softdepend`/`depend`, and `folia-supported` only if
  it is true.
- The plugin starts on a clean server with no errors; `/reload confirm` is not relied on.
- Config and messages files have comments; a missing key falls back to its default.
- Tested with 2+ players; spark shows no tick spikes.
- A README with commands, permissions and placeholders, plus a changelog.
- The listing (Modrinth, Hangar, SpigotMC) names the supported versions.

## Docs

- Paper dev docs: https://docs.papermc.io/paper/dev · Javadocs: https://jd.papermc.io/paper/
- Adventure and MiniMessage: https://docs.papermc.io/adventure/ · MiniMessage viewer: https://webui.advntr.dev
- Folia: https://docs.papermc.io/folia · Velocity: https://docs.papermc.io/velocity
- run-paper: https://github.com/jpenilla/run-task · MockBukkit: https://github.com/MockBukkit/MockBukkit
- Minecraft Wiki (game mechanics, IDs): https://minecraft.wiki
- Minecraft Usage Guidelines: https://www.minecraft.net/en-us/usage-guidelines
