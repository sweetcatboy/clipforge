# Genre blueprints

Starting points for the game brief and the phase plan. Each blueprint has: the **loop** (30 s / 5 min / session),
**phases** (an MVP order where each phase ends playable), **systems** (the architecture the rules file should
fix), **traps** (what AI-written versions of this genre get wrong, so the prompts guard against it) and
**tunables** (the numbers that go in the config file). Adapt them; never copy a specific game.

## Contents

- [Game-feel numbers](#game-feel-numbers)
- Roblox: [Simulator](#simulator) · [Tycoon](#tycoon) · [Obby](#obby) · [Tower defense](#tower-defense) ·
  [Battlegrounds / fighting](#battlegrounds--fighting) · [Horror / co-op escape](#horror--co-op-escape) ·
  [Story mystery / murder mystery](#story-mystery--murder-mystery) · [Journey / how far can you go](#journey--how-far-can-you-go) ·
  [RNG / roll and collect](#rng--roll-and-collect) ·
  [Round-based minigames](#round-based-minigames) · [Farming / growing](#farming--growing) ·
  [Roleplay / hangout](#roleplay--hangout)
- Minecraft plugins: [Arena minigame](#arena-minigame-plugin) · [Economy and shops](#economy-and-shops-plugin) ·
  [Custom items and abilities](#custom-items-and-abilities-plugin) · [RPG skills / classes](#rpg-skills--classes-plugin) ·
  [Bosses](#custom-bosses-plugin) · [Claims / protection](#claims-plugin)
- Minecraft mods: [Content set](#content-set-mod) · [New mob](#new-mob-mod) · [Machine / tech](#machine--tech-mod) ·
  [Client HUD / QoL](#client-hud--qol-mod) · [Magic / spells](#magic--spells-mod) · [Worldgen / dimension](#worldgen--dimension-mod)
- Standalone: [Platformer](#2d-platformer) · [Survivors-like](#survivors-like--top-down-roguelite) ·
  [Puzzle](#puzzle) · [Deckbuilder](#deckbuilder--card-game) · [Idle](#idle--incremental) ·
  [3D action / FPS](#3d-action--fps) · [Multiplayer web](#multiplayer-web--io)

## Game-feel numbers

Good defaults to start from. They go in the config file, and the user tunes them from playtests.

| Feel | Starting values |
|---|---|
| Platformer jump | coyote time 0.1 s; jump buffer 0.1 s; release jump early: velocity x0.5; fall gravity 1.5-2x rise gravity; max fall speed capped |
| Melee combo | 3-4 hits; 0.3-0.45 s between hits; combo resets after 1.0 s idle; finisher knockback; 0.05-0.1 s hit-stop on contact |
| Cooldowns | basic 0.5-1 s; skill 4-12 s; ultimate 30-90 s; always show the cooldown on the UI |
| Damage numbers | time-to-kill an equal enemy 3-8 s in action games; bosses 60-180 s |
| Camera shake | small hit 0.1 s at low strength; big hit 0.25 s; never on every frame of a held attack |
| Economy curve | cost = base x growth^level, growth 1.15 (gentle) to 1.5 (steep); income should buy the next upgrade in 30-90 s early on |
| Rewards | first reward within 10 s; first upgrade within 60 s; first "wow" (new zone, pet, ability) within 5 min |
| Waves | +10-20 % enemy HP per wave; a breather wave every 5; a boss every 10 |
| Mobile | buttons at least 44x44 pt; nothing important in the top corners (Roblox puts menus there) |

## Roblox

### Simulator

- **Loop:** click or swing a tool to collect / sell at a pad and buy an upgrade / rebirth for a permanent multiplier.
- **Phases:** 1) collect, currency, leaderstats, saving · 2) sell area and an upgrade shop driven by config · 3) zones
  behind gates · 4) pets or eggs, or rebirth · 5) monetization (2x pass, boost products), daily reward, codes.
- **Systems:** a server-owned currency service; upgrades, zones and pets as data tables in a config module; the
  client sends only "I clicked" intents, which the server rate-limits.
- **Traps:** currency changed on the client; saving on every change (DataStore limits; ProfileStore autosaves);
  numbers past 2^53 lose precision (show suffixes like 1.2M; store big values in a mantissa/exponent form only when
  needed); eggs bought with Robux are paid random items, so honour `PolicyService` and show the odds.
- **Tunables:** base gain, cost growth, rebirth multiplier, zone thresholds, pet rarity weights.

### Tycoon

- **Loop:** droppers make value / collect it and buy the next button / finish the base, then prestige.
- **Phases:** 1) claim a plot, one dropper, collector, cash · 2) button chain that unlocks items in order (data-driven)
  · 3) saving and rebuilding the base on join · 4) upgrades, multipliers, a second floor · 5) game passes, rebirth.
- **Systems:** a plot service that assigns and cleans plots; buttons as data (id, price, requires, model to clone);
  owned items saved as a list of ids, and the base rebuilt from templates in ServerStorage.
- **Traps:** physical drop parts pile up and lag the server (simulate the drops as values on a timer, or cap the
  parts and use `Debris`); buttons bought twice by double touches (debounce, check on the server); other players'
  buttons usable; the plot not cleared when a player leaves.
- **Tunables:** drop value and interval, button prices, collector multiplier.

### Obby

- **Loop:** clear a jump / reach a checkpoint / finish a stage set or the tower.
- **Phases:** 1) stages and checkpoints, kill parts, respawn at the checkpoint · 2) saved stage, a stage counter UI ·
  3) moving and disappearing platforms with the logic on the server and smooth tweens on the client · 4) skip-stage
  developer product, trails pass · 5) timer and leaderboard.
- **Systems:** checkpoints tagged with CollectionService and a `Stage` attribute; one script handles all kill parts
  by tag (not a script inside each part).
- **Traps:** a script copied into every part; `Touched` firing many times (debounce for each player); checkpoints
  that send players backwards (only move forward); hard jumps for mobile players.
- **Tunables:** stage difficulty curve, platform speeds, skip price.

### Tower defense

- **Loop:** place a tower / survive a wave and earn cash / upgrade and beat the map or the boss wave.
- **Phases:** 1) one path, one enemy type, one tower, waves, base HP · 2) placement with a grid and validation, a
  cash economy · 3) upgrades, targeting modes (first, strongest, closest) · 4) more enemies and towers, a boss · 5)
  lobby with matchmaking (TeleportService), a loadout and unlocks.
- **Systems:** the server simulates enemies as data (distance along the path, HP) and sends compact updates; clients
  render and interpolate models. Towers and enemies are defined in config tables.
- **Traps:** a Humanoid with physics for every enemy (it does not scale: use path data plus CFrame movement on the
  client); trusting the client's tower placement (check the position, the cost and the overlap on the server); remote
  spam every frame (batch updates).
- **Tunables:** enemy HP and speed per wave, tower range, rate and damage, upgrade costs, wave rewards.

### Battlegrounds / fighting

- **Loop:** land a combo / win the exchange, use a skill / climb kills and unlock characters or movesets.
- **Phases:** 1) M1 combo with hitboxes, damage, stun · 2) dash and block · 3) one moveset with 4 skills with
  cooldowns, VFX and animations · 4) knockback, ragdoll, a kill feed · 5) more movesets, a selection UI, ultimates.
- **Systems:** a combat service on the server owns HP, stun and cooldowns. The client plays the animation and the
  VFX at once for feel and sends an intent; the server checks the cooldown and range, then makes the hitbox with
  spatial queries (`GetPartBoundsInBox`, `Shapecast`). Movesets are modules with data plus functions.
- **Traps:** hit detection on the client that the server trusts; `.Touched` hitboxes (unreliable); animation ids
  hard-coded across scripts; effects created on the server (lag: replicate an event, make effects on clients).
- **Assets:** make the animations, VFX and abilities with ClipForge (`/clipforge:make dash punch`) and play them with
  `Abilities.play`; the `Hit` marker times the damage. See `roblox.md`.
- **Tunables:** combo timing, hitbox sizes, stun durations, knockback, cooldowns.

### Horror / co-op escape

- **Loop:** explore and find items / solve a puzzle while a monster hunts / escape or survive the night.
- **Phases:** 1) a dark map, flashlight, a stamina sprint · 2) a monster with PathfindingService that patrols, chases
  on sight and loses track · 3) keys, doors and puzzles with objectives · 4) lobby, party, round flow, revives · 5)
  jumpscares, sound design, cutscenes.
- **Systems:** monster AI as a state machine on the server (patrol, investigate, chase, search); line-of-sight
  raycasts throttled to 5-10 Hz; the objectives in a round service.
- **Traps:** pathfinding every frame (recompute every 0.25-0.5 s or when the target moves far); the monster stuck on
  doors (set agent parameters, path modifiers); horror content that breaks the maturity rating (set the experience's
  content maturity label honestly).
- **Tunables:** monster speed, sight range, hearing radius, stamina drain and regen.

### Story mystery / murder mystery

For narrative mysteries and visual-novel style games (cute-to-creepy, detective, "who did it" among NPCs). For
social-deduction games where a player is the murderer, use round-based minigames plus hidden roles instead.
- **Loop:** talk to characters and make choices / search for clues, survive a threat phase / accuse and see an
  ending; replay for a different culprit and other endings.
- **Phases:** 1) a dialogue system (server-driven nodes, typewriter, portraits) with relationship points for 2
  characters · 2) the whole cast, the map, search spots and a shared clue board · 3) a random culprit per run with a
  matching clue set, secrets unlocked by relationship, presenting evidence, the vote and endings · 4) the threat
  phase (a stalker AI, hiding) if it is horror · 5) the full run with timed phases · 6) mood escalation (a dread
  value) · 7) saved endings and replay rewards · 8) security and launch.
- **Systems:** the solution, unfound clues, locked dialogue and the ending live only on the server and reach a
  client when that player earns them; story text is data (dialogue modules), never code; dialogue tokens so a
  client can only answer the node it was sent; relationship points given once per choice per run.
- **Traps:** the culprit or clue text in ReplicatedStorage, attributes or part names (exploiters read them and the
  mystery is dead); the whole dialogue tree sent to the client; a fixed culprit, so the game is solved once and
  shared online; red herrings that nothing explains; relationship farming by repeating a conversation; romance
  lines in a game for young players (it raises the rating); AI chatbot NPCs (they force an 18+ rating).
- **Tunables:** phase lengths, points per choice, the secret threshold, clues per run, text speed, dread gains.

### Journey / how far can you go

For distance games: travel as far as possible across an ocean, desert or road, with stops, a vehicle to upgrade and
stranger things farther out.
- **Loop:** move out, rest and gather / upgrade the vehicle at stops / survive hazards and beat your best
  distance; permanent upgrades between runs; a legendary goal at a huge distance.
- **Phases:** 1) the core movement with stamina or fuel and a distance counter · 2) gathering and the first vehicle ·
  3) the endless world: chunks, zones, recentring · 4) co-op on the vehicle and the first threat · 5) hazards and
  more vehicles · 6) runs, rewards, saved upgrades, leaderboards · 7) far zones and the goal · 8) hub, daily
  rewards, invites, fair purchases · 9) security, phone performance, the first minute, analytics.
- **Systems:** distance is logical (`offset + position`) and the world recentres around the crew, because physics
  jitters far from the origin; chunks made from a per-run seed; one server is one crew, so recentring is shared;
  zones as data (spawn tables, lighting, time of day by distance); the vehicle is server-owned.
- **Traps:** real positions 100,000 studs out; moving or refilling terrain as the crew travels; seated players moved
  twice on recentring; speed or teleport exploits faking distance on the leaderboard; joiners mid-run credited with
  distance they did not travel; a troll turning the vehicle around; a long empty stretch before the first reward.
- **Tunables:** movement and vehicle speeds, stamina or fuel, stop spacing, zone distances and spawn rates, hazard
  numbers, reward rates, upgrade prices.

### RNG / roll and collect

For games built around rolling for rarities ("1 in 1,000,000") and showing them off, on their own or paired with
another loop (survive what you rolled, fight with it, grow it).
- **Loop:** roll every few seconds / watch the reveal, collect, equip the rarest as an aura or title / use the
  rolls in the second loop (a story, a fight) / chase higher luck and the next rarity.
- **Phases:** 1) the roll (server-side), the reel and a collection book · 2-3) the second loop with the first
  content · 4) parties if it is co-op · 5) saving, currency, auras and a shop · 6-7) more content · 8) server and
  global announcements, leaderboards, quests, events, fair purchases · 9) security, performance, analytics, launch.
- **Systems:** the server rolls with its own `Random` on its own cooldown (auto-roll too); rarest first with chance
  `luck / N`, then a weighted common, so "1 in N" is honest and the book can show exact percentages; secret entries
  kept server-side until rolled; the client only animates the result it was sent.
- **Traps:** client-side rolls; a cooldown only on the client; odds that don't match what is shown; paid rolls or
  paid luck without the paid-random-items rules (exact odds, `PolicyService`, a free way to earn them); a second
  loop so long that rare rolls are never seen (keep rolls fast and separate from the long loop); announcing every
  roll across servers (MessagingService limits).
- **Tunables:** roll cooldown, rarity chances, luck sources and caps, auto-roll unlock, duplicate values, event
  multipliers.

### Round-based minigames

- **Loop:** intermission and vote / play the round / results, rewards, back to the lobby.
- **Phases:** 1) a round state machine (Intermission, Starting, InRound, Ended) with one minigame · 2) map loading
  from ServerStorage and cleanup · 3) more minigames as modules with one interface · 4) map voting, spectating,
  rewards · 5) a shop, cosmetics, daily quests.
- **Systems:** one round service; each minigame module has `setup(players, map)`, `start()`, `cleanup()` and returns
  results; the state goes to clients by attributes or one remote.
- **Traps:** state spread across scripts; players who leave mid-round crash the logic; maps never cleaned up.

### Farming / growing

- **Loop:** plant / water and harvest as things grow, even while offline / sell, buy rarer seeds, expand the plot.
- **Phases:** 1) a personal plot, plant and harvest one crop, currency · 2) growth timers that persist offline
  (store `os.time()` at planting; compute growth on load) · 3) seed shop with rarities, mutations or weather events ·
  4) trading between players (server escrow) · 5) passes, limited events.
- **Traps:** growth on client clocks; trading without escrow (dupes and scams); hundreds of plant models per plot
  (use one model per stage and cap the plot size).

### Roleplay / hangout

- **Loop:** pick a role or house / do a job, customise / social time with friends.
- **Phases:** 1) a spawn town, roles or teams, jobs that pay · 2) houses claimed and furnished (a placement system with
  saving) · 3) vehicles · 4) avatar and outfit editing, emotes · 5) passes (bigger house, vehicles).
- **Traps:** furniture placement trusted from the client; chat bypasses (use TextChatService and filter all user
  text, including house names, signs and pet names, with `TextService:FilterStringAsync`).

## Minecraft plugins

### Arena minigame plugin

- **Loop:** queue / play a short match / rewards and stats, queue again.
- **Phases:** 1) one arena from config, the states (Waiting, Starting, InGame, Ending), join and leave commands ·
  2) win conditions, a scoreboard and a boss bar · 3) arena reset (copy a template world, or Slime/Anvil-format
  worlds) · 4) several arenas, a queue, signs or an NPC · 5) stats in a database, kits, cosmetics.
- **Traps:** state in static fields; players who quit mid-game keep the arena busy; resetting worlds on the main
  thread with big copies (do the file work async, the world load on the main thread); inventories not restored.

### Economy and shops plugin

- **Phases:** 1) balances with a Vault provider, `/balance` and `/pay` · 2) a GUI shop from config · 3) SQL storage
  (HikariCP, async) with a cache · 4) sell wands, signs, an auction house with expiry · 5) PlaceholderAPI expansion.
- **Traps:** database calls on the main thread (lag); doubles for money (use `BigDecimal` or long cents); GUI items
  taken out of the menu (cancel clicks and drags, check the holder); dupes from closing an inventory mid-transaction.

### Custom items and abilities plugin

- **Phases:** 1) one item made in code with an id in the PersistentDataContainer, a give command · 2) right-click
  ability with a cooldown · 3) items defined in config · 4) a resource pack for custom models (`item_model`
  component) · 5) crafting recipes, a recipe book GUI.
- **Traps:** recognising items by display name or lore (use a PDC key); cooldowns in a `HashMap` that leaks on quit;
  particles every tick for every player.

### RPG skills / classes plugin

- **Phases:** 1) a profile per player (class, level, XP) loaded async on join and saved on quit · 2) XP from actions,
  levels with a curve · 3) stats as attribute modifiers · 4) skills on a hotbar or with key combos · 5) parties,
  quests, PlaceholderAPI.
- **Traps:** loading data on the main thread at join; stats stacking forever because modifiers are never removed
  (use keyed attribute modifiers).

### Custom bosses plugin

- **Phases:** 1) spawn a boss (entity, name, HP, equipment) by command · 2) a boss bar and phases at HP thresholds ·
  3) abilities on a timer with telegraphs · 4) loot tables and damage ranking · 5) arenas and schedules.
- **Traps:** a task per boss that never stops (cancel it on death and unload); tasks that touch entities in unloaded
  chunks; on Folia, use the entity's own scheduler.

### Claims plugin

- **Phases:** 1) claim the chunk you stand in, protected from block and container events by outsiders · 2) trust
  lists · 3) flags (PvP, mobs) · 4) a claim GUI, a map view · 5) a WorldGuard or other region-plugin hook.
- **Traps:** missing events (pistons, fire spread, explosions, hoppers, buckets, entity damage); lookups slow on
  every block event (index claims by chunk key).

## Minecraft mods

### Content set mod

- **What:** a new material: ore, ingot, block, tools, armour, recipes, worldgen.
- **Phases:** 1) the item and block registered with textures, lang and models through datagen · 2) the ore
  generating in the world (configured and placed features, biome modifiers) · 3) tools and armour from a material
  definition · 4) recipes, loot tables, tags (mineable, needs-tool) · 5) a creative tab, advancements.
- **Traps:** hand-written JSON when datagen exists (it drifts); missing tags, so the block drops nothing; old 1.19-era
  tool material code.

### New mob mod

- **Phases:** 1) the entity type, attributes and a spawn egg with a placeholder model · 2) model and texture from
  Blockbench, renderer, animations · 3) AI goals · 4) natural spawning, loot table, sounds · 5) variants, taming or
  riding.
- **Traps:** renderer code on the common side (crashes servers); attributes not registered; mixing loaders' entity APIs.

### Machine / tech mod

- **Phases:** 1) a block with a block entity that ticks · 2) an inventory with a menu and screen, synced · 3) an
  energy or fluid handler through the loader's transfer API · 4) recipes as a data-driven recipe type · 5) pipes or
  cables, automation.
- **Traps:** ticking logic on the client; screen state that is not synced; capabilities or transfer APIs from the
  wrong version.

### Client HUD / QoL mod

- **Phases:** 1) a client-only mod with a keybind that toggles a HUD element · 2) a config screen (and Mod Menu on
  Fabric) · 3) more widgets, positions and scaling · 4) per-server settings.
- **Traps:** marking the mod required on servers; rendering through old APIs (HUD rendering changed in 1.21.x; check
  the version's docs); features that give an unfair advantage on multiplayer servers. Many servers ban them, so
  keep QoL fair.

### Magic / spells mod

- **Phases:** 1) a wand item that casts one spell (raycast, particle trail, damage) · 2) mana stored on the player
  as a data attachment and synced · 3) spells as data plus a registry · 4) a spell selection UI with a network
  payload to the server · 5) progression (books, a crafting ritual).
- **Traps:** casting logic on the client; trusting payloads (the server checks mana, cooldown and range).

### Worldgen / dimension mod

- **Phases:** 1) a biome through datapack JSON plus a biome modifier · 2) structures (jigsaw templates) · 3) a
  dimension with its type and generator settings, a portal · 4) custom features.
- **Traps:** writing code when JSON worldgen would do; old `WorldGenerator`-era code. Many worldgen ideas are a
  datapack inside a mod.

## Standalone games

### 2D platformer

- **Phases:** 1) movement feel (run, jump, coyote time, jump buffer, variable height) on a test level · 2) a tilemap
  level, hazards, a checkpoint, death and respawn · 3) collectibles, a goal, level select · 4) enemies, one new
  mechanic per world · 5) menus, settings, save, juice (particles, squash and stretch, screenshake).
- **Traps:** physics bodies for the player (use a kinematic or character controller); movement tied to frame rate
  (use delta time); hand-placed levels with no editor (use Tiled or LDtk, or the engine's tilemap).

### Survivors-like / top-down roguelite

- **Phases:** 1) movement, auto-attack, one enemy that chases, HP · 2) waves and spawning off-screen, XP gems,
  level-up choice of 3 upgrades · 3) 6-10 weapons and passives as data · 4) a boss, a run timer, a meta currency · 5)
  characters, unlocks, juice.
- **Traps:** creating and destroying hundreds of objects a second (pool them); checking every enemy against every
  bullet (spatial hash or the engine's broadphase); upgrades hard-coded in if-chains (use data plus modifiers).

### Puzzle

- **Phases:** 1) the core rule on one hand-made level · 2) levels in a data format, a loader, win detection · 3) undo
  and restart (a command stack) · 4) 20-40 levels in a curve, level select, saved progress · 5) a level editor.
- **Traps:** game state mixed with visuals (keep a pure grid model; render from it), so undo breaks.

### Deckbuilder / card game

- **Phases:** 1) a turn loop with draw, play and discard, one enemy · 2) cards as data with an effect system
  (effects are small composable actions) · 3) a run map, rewards, card choices · 4) relics or passives, status
  effects · 5) more enemies, bosses, a seeded run.
- **Traps:** card effects as one big switch; animations mixed into the rules (queue the actions, then animate);
  unseeded RNG (makes bugs impossible to replay).

### Idle / incremental

- **Phases:** 1) one resource and a generator, the purchase curve · 2) more generators, multipliers, a big-number
  format · 3) save, load and offline progress · 4) prestige · 5) achievements, balancing.
- **Traps:** numbers past about 1e308 (use a big-number library such as break_eternity.js); saves with no version
  field (migrations break); offline time computed from the client clock with no cap.

### 3D action / FPS

- **Phases:** 1) a character controller and camera that feel right · 2) one weapon (hitscan or projectile), a target
  dummy, damage · 3) enemy AI state machine (idle, chase, attack) with navmesh · 4) a level with an objective, HP and
  ammo pickups, death and restart · 5) more weapons and enemies, a menu, settings.
- **Traps:** starting with multiplayer; animation and physics fighting each other; no settings for sensitivity.

### Multiplayer web / .io

- **Phases:** 1) a single-player prototype of the core interaction · 2) an authoritative server (Colyseus or a plain
  WebSocket server) syncing positions · 3) client prediction and interpolation · 4) rooms, matchmaking · 5)
  deployment, anti-cheat basics (the server checks speed and actions).
- **Traps:** trusting client positions; sending full state every tick (send deltas at 10-20 Hz); no plan for hosting.
  For a first game, suggest single-player first.
