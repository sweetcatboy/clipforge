# Roblox (Luau)

What a Roblox vibe pack needs: how the user will work with the AI, the layout, the server-authority model, data,
modern APIs, performance, testing, monetization rules and the library and doc links. Checked December 2026.

## Contents

- [Three ways to vibecode Roblox](#three-ways-to-vibecode-roblox)
- [Project layout](#project-layout)
- [Architecture rules](#architecture-rules)
- [Security: server authority](#security-server-authority)
- [Data and purchases](#data-and-purchases)
- [Modern APIs only](#modern-apis-only)
- [Performance](#performance)
- [Testing](#testing)
- [Monetization and policy](#monetization-and-policy)
- [Using ClipForge assets](#using-clipforge-assets)
- [Checklists for the toolkit prompts](#checklists-for-the-toolkit-prompts)
- [Libraries and tools](#libraries-and-tools)
- [Docs](#docs)

## Three ways to vibecode Roblox

Choose the setup steps for the user's way. When they do not say, recommend **A** to anyone who uses an agentic
tool (Claude Code, Cursor, Codex, Gemini CLI, VS Code) and **C** to someone who only has a chat app or wants to
stay inside Studio.

**A. Roblox's coding harness: Script Sync + Studio MCP + Git.** This is Roblox's own recommended setup (2026).
- **Script Sync** (Studio, fully released June 2026) mirrors Scripts, LocalScripts, ModuleScripts and Folders to
  a folder on disk, both ways. The AI edits `.luau` files, and git can track them. It syncs scripts only: parts,
  attributes, tags and UI stay in the place file.
- **Studio's built-in MCP server.** In Studio: Assistant > ... > Manage MCP Servers > "Enable Studio as MCP
  server". It has quick-connect for Claude Code, Claude Desktop, Cursor, Codex CLI, Gemini CLI and VS Code. Its
  tools let the agent search the explorer tree, read and edit scripts, inspect instances, run Luau in Studio,
  **start and stop play tests, read the console output** and take screenshots. It can also generate meshes and
  materials and insert assets. (The old `studio-rust-mcp-server` on GitHub is no longer developed.)
- Pair them with the luau-lsp editor extension for type checking.
- Exact clicks change between Studio releases. When you can browse, copy the current steps from the coding-harness
  page into the README. When you cannot, link the page and say in one line what each part does.
- What prompts can say: "Edit `src/Server/Services/CurrencyService.luau`, then start a play test, read the console
  output and fix any errors before you finish." For instances that are not scripts: "create a Part named SellPad in
  Workspace with the MCP tools, tagged SellPad."
- Docs: https://create.roblox.com/docs/ai/coding-harness · https://create.roblox.com/docs/scripting/sync ·
  https://create.roblox.com/docs/studio/mcp

**B. Rojo (git is the source of truth for the whole project).** For existing Rojo projects, Wally packages, teams
and CI. The AI edits files; `rojo serve` and the Rojo Studio plugin sync them into Studio.
- Toolchain with Rokit (Aftman is unmaintained): `rokit init`, then `rokit add rojo-rbx/rojo` (7.7.x),
  `rokit add UpliftGames/wally`, `rokit add Kampfkarren/selene`, `rokit add JohnnyMorganz/StyLua`,
  `rokit add JohnnyMorganz/luau-lsp`.
- `rojo init` makes the project. An agentic AI checks its work with `selene src`, `stylua --check src`,
  `luau-lsp analyze src` (with Roblox type definitions) and `rojo build -o build.rbxl`. It can also use the Studio
  MCP server for play tests.
- Assets (maps, models, UI made in Studio) stay in the place file unless the project models them in Rojo.

**C. Studio Assistant or chat copy-paste.** No tools to install.
- **Studio Assistant** (in Studio) has Planning Mode (`/plan`: a Markdown plan you edit before clicking Build),
  Skills (Markdown files with frontmatter; the rules file can become one), bring-your-own-key for Claude, GPT or
  Gemini, and mesh and model generation. Send the kickoff as a `/plan`, then one phase at a time. Keep requests to
  one system each. Docs: https://create.roblox.com/docs/assistant/guide
- **Chat apps:** every script must come with its exact type (Script, LocalScript or ModuleScript), its name and
  its place ("ServerScriptService > Services > CurrencyService (ModuleScript)"). Keep the script count small: one
  Script and one LocalScript that require ModuleScripts.
- With either, the user must publish (File > Publish to Roblox) after each working phase, so version history can
  restore it.

## Project layout

Rojo `default.project.json` maps these folders. In Studio-only setups, use the same tree of instances.

```text
src/
  server/                     -> ServerScriptService.Server
    init.server.luau          # bootstrap: requires each service, calls init() on all, then start() on all
    Services/                 # one ModuleScript per system: DataService, CurrencyService, CombatService...
  client/                     -> StarterPlayer.StarterPlayerScripts.Client
    init.client.luau          # bootstrap for controllers
    Controllers/              # UIController, InputController, EffectsController...
    UI/                       # UI components (React-lua / Fusion / Vide, or builders for Studio-made UI)
  shared/                     -> ReplicatedStorage.Shared
    Config.luau               # every tunable number and content table
    Types.luau                # exported types: PlayerData, ItemDef...
    Net.luau                  # creates or finds every remote in one place (or Zap/Blink generated code)
    Util/
ServerStorage/                # (in Studio) maps, enemy templates, server-only assets
ReplicatedStorage/Assets/     # (in Studio) models, sounds and UI templates clients need
```

## Architecture rules

- **Services and controllers, no framework needed.** Each server system is a ModuleScript with `init()` (set up
  state, no yields) and `start()` (connect events, begin loops). Client controllers mirror that. Knit's author no
  longer recommends it for new projects.
- **Classic authority or Server Authority.** Most games use the classic model below. For competitive physics
  games (fighting, racing, shooters) where movement cheating matters, consider **Server Authority** (released July
  2026, opt-in): `Workspace.AuthorityMode = Server` turns on server-authoritative physics with client prediction.
  It also switches on StreamingEnabled, deferred signals, the Input Action System and fixed simulation. Game logic
  goes in `RunService:BindToSimulation()` in modules that run on both sides, state lives in attributes, and
  inputs come only from InputActions. It is new, so AI models do not know it: when a pack uses it, tell the AI to
  read https://create.roblox.com/docs/projects/server-authority first, and do not use it for a beginner's first
  game.
- **One owner per piece of state:** DataService owns profiles; CurrencyService is the only module that changes
  currency; others call its functions.
- **Remotes in one place** (`Net.luau`, or a Zap/Blink definition file), named for intents: `RequestPurchase`,
  `RequestAttack`, `StateChanged`.
- **Config-driven:** numbers and content (upgrades, enemies, pets, waves) are tables in `Config.luau`.
- **`--!strict`** at the top of every file, with typed function signatures and exported types in `Types.luau`.
  Luau now has `const` bindings, user-defined `type function`s (new type solver only), `@native` and
  `@deprecated` attributes, explicit generics and the `buffer` and `vector` libraries. It has no `class` syntax
  (that is only a proposal), and `@checked` is internal: never write either.
- **No scripts inside parts.** Tag parts with CollectionService (`CollectionService:GetTagged("KillPart")`) and
  handle them from one service, including parts added later (`GetInstanceAddedSignal`).
- **Attributes** for simple replicated state on instances (`SetAttribute("Stage", 3)`) and `AttributeChanged`
  signals instead of polling.
- **Handle players already in the game:** run the join logic for `Players:GetPlayers()` as well as
  `PlayerAdded`, and for the current character as well as `CharacterAdded`.
- **Cleanup:** disconnect connections and destroy objects when a player leaves or a round ends (Trove or Janitor).

## Security: server authority

Put these in every Roblox rules file, with the reason. Exploiters run their own code on their client: they can
fire any remote with any arguments at any rate, read everything in ReplicatedStorage, and move their own
character freely.

- The server owns all game state: currency, inventory, HP, stats, cooldowns, purchases, round state.
- Clients send **intents** ("I want to buy tier 3", "I swung"), never **results** ("set my Cash to 1e9", "I hit
  Bob for 50").
- Every remote handler checks: argument types (`typeof`, or the `t` library), ranges and enum values, ownership
  (the player owns that plot or item), distance (the player is within N studs), cooldowns, and a rate limit per
  player. It rejects quietly or with a reason; it never errors on bad input.
- Never call `RemoteFunction:InvokeClient` (a client can make the server wait forever).
- Server-only code and assets go in ServerScriptService and ServerStorage, never ReplicatedStorage.
- **Hidden information stays on the server:** a mystery's answer, unfound clues, other players' hidden roles or
  cards, loot tables before the roll. Clients can read everything in ReplicatedStorage and Workspace, every
  attribute and every remote message they receive, so send each piece only when that player has earned it.
- Hit detection: the client may show effects at once, but the server makes or validates the hitbox (spatial
  queries, distance, line of sight, cooldown) before it applies damage.
- Filter every piece of user text shown to others (signs, pet names, house names) with
  `TextService:FilterStringAsync`. Player-to-player chat goes through TextChatService only: check
  `TextChatService:CanUserChatAsync` before building chat-like features (chat needs an age check worldwide).
  From May 2027, platform-integrated chat is mandatory: custom chat UIs use `TextChannelWindow`, chat commands
  use `TextChatCommand`, and scripts can no longer read message text.
- API keys only on the server, through Secrets (`HttpService:GetSecret`), never in code.

## Data and purchases

- **Use ProfileStore** (by loleris, the successor to ProfileService) for player data: session locking, autosave,
  saving on leave and shutdown, and reconciling defaults. Hand-rolled DataStore code is the top cause of lost data
  in AI-written games. ProfileStore is for per-player data, not for leaderboards or global state.
- Limits to design around: 4 MB per key; the request budget for the whole experience scales with concurrent users
  (since July 2026 it is shared with Open Cloud); storage is about 500 MB + 1 MB per lifetime user. Store compact
  data, do not compress it yourself, and never save on a timer shorter than ProfileStore's autosave.
- A data template with a version number, and defaults reconciled on load.
- Wrap every DataStore call in `pcall` with retries and backoff. Never save on every change.
- Global leaderboards: OrderedDataStore, refreshed every 60 s or more. Cross-server queues and matchmaking:
  MemoryStoreService.
- **Developer products:** the receipt handler must be idempotent, because the same receipt can be processed on two
  servers at once and may be delivered again. Return "not processed yet" if the profile is not loaded. Check
  whether the `PurchaseId` is already in the profile; if not, grant the item and record the `PurchaseId` in the
  same session-locked profile, and only then return "granted". Use `MarketplaceService.ProcessReceipt`, or the
  newer `MarketplaceService:BindReceiptHandler` (check the current docs for its signature). Roblox now audits
  receipt handling for listed products and hides products whose handling is broken. **Game passes:** `UserOwnsGamePassAsync` on the server (cached per player), plus
  `PromptGamePassPurchaseFinished` for purchases made mid-session.
- Studio testing: turn on "Enable Studio Access to API Services" (Game Settings > Security), and use a separate
  data key or store name for testing.
- Time-based features (offline growth, daily rewards) use server time (`os.time()`, `DateTime.now()`), never the
  client's clock.

## Modern APIs only

Pick the rows that matter for the game; the first six apply to almost every game.

| Do not use | Use instead | Why |
|---|---|---|
| `wait()`, `spawn()`, `delay()` | `task.wait()`, `task.spawn()`, `task.delay()`, `task.defer()` | The old ones are throttled and deprecated |
| `Humanoid:LoadAnimation()` | `humanoid:WaitForChild("Animator"):LoadAnimation()` | Deprecated; replication issues |
| `BodyVelocity`, `BodyPosition`, `BodyGyro`, `BodyForce` | `LinearVelocity`, `AlignPosition`, `AlignOrientation`, `VectorForce` (with Attachments) | Legacy body movers are deprecated |
| `Instance.new("Part", parent)` | Set the properties first, then `part.Parent = parent` last | Parenting first replicates each property change |
| `game.Players`, `game.Workspace` | `game:GetService("Players")`, `workspace` | Consistent and safe |
| Join logic on `PlayerAdded` only | Also run it for `Players:GetPlayers()` | Players who joined before the script ran are missed |
| `Ray.new` + `FindPartOnRay` | `workspace:Raycast(origin, direction, params)` | Deprecated |
| `.Touched` for combat hitboxes | `workspace:GetPartBoundsInBox` / `GetPartsInPart` / `Shapecast` with `OverlapParams` | Touched is unreliable for fast hits |
| `model:SetPrimaryPartCFrame()`, `MoveTo` for teleports | `model:PivotTo(cframe)`, `model:GetPivot()` | Deprecated |
| `RunService.Stepped` | `RunService.PreSimulation` (and `PreRender` for per-frame visuals, `BindToRenderStep` for camera order) | The newer events |
| `TeleportService:Teleport` | `TeleportService:TeleportAsync` with `TeleportOptions`, in a `pcall` | Modern and handles groups |
| Legacy chat (`Chat` service, ChatService modules) | `TextChatService` | Legacy chat is gone |
| `ContextActionService` / `UserInputService` key checks for game actions | The **Input Action System** (released June 2026): `InputContext` > `InputAction` > `InputBinding` instances, with keyboard, gamepad and touch bindings on one action | One action for every device; required for Server Authority. CAS and UIS still work and are not deprecated |
| Editing `Motor6D.C0`/`C1` for procedural aim or tilt | New R15 rigs use `AnimationConstraint` joints: find them with `FindFirstChildWhichIsA("AnimationConstraint")` and set `.Transform` | The avatar joint upgrade is the default for new games |
| Old yielding methods without `Async` (`LoadCharacter`, `ApplyDescription`, `GetProductInfo`, `IsInGroup`, `GetRankInGroup`) | Their `...Async` versions (`LoadCharacterAsync`, `GetProductInfoAsync`, `IsInGroupAsync`; group ranks through `GroupService`), wrapped in `pcall` | The old names are deprecated |
| `GenerationService:GenerateMeshAsync` | `GenerationService:GenerateModelAsync` | Being deprecated |
| Real positions tens of thousands of studs from the origin | A logical distance plus recentring (move the content back, keep terrain fixed) | Physics and rendering jitter far from the origin |
| `while true do task.wait() end` polling | Events: `GetPropertyChangedSignal`, `AttributeChanged`, `Changed`, or one `Heartbeat` loop that serves many objects | Polling wastes CPU |
| `script.Parent.Parent.Parent...` chains | `ReplicatedStorage:WaitForChild("Shared")` and module requires | Breaks when anything moves |
| LocalScripts in Workspace | LocalScripts in StarterPlayerScripts, StarterCharacterScripts, StarterGui or a tool; or a Script with `RunContext = Client` | They do not run in Workspace |
| `MarketplaceService:PromptPurchase` for products | `PromptProductPurchase` (products), `PromptGamePassPurchase` (passes) | Wrong API for products |
| Untyped Luau | `--!strict` with annotations | Catches bugs before play testing |
| Animations uploaded to a personal account in a group game | Upload them to the account or group that owns the experience | Animations from another owner do not play |

## Performance

- **StreamingEnabled** is on in new places: client code must `WaitForChild` or wait for streaming and cope with
  parts that are missing. Use `ModelStreamingMode = Persistent` for models clients always need.
- Effects, tweens, sounds and VFX run on **clients**. The server fires one remote to tell them, and each client
  makes its own copy.
- Remotes: never every frame. Batch and throttle to 10-20 Hz. `UnreliableRemoteEvent` only for frequent cosmetic
  data that can be dropped (payloads over 1000 bytes are dropped); `buffer` for compact data.
- Many moving things (enemies, projectiles, drops): simulate them as data on the server; clients render and
  interpolate them. No Humanoid per enemy for crowds.
- Decoration: anchored, `CanCollide`/`CanQuery`/`CanTouch` off where not needed, `CollisionFidelity = Box` for
  complex meshes.
- Clean up connections; check the client and server memory in the Developer Console (F9).
- Profile with the MicroProfiler (Ctrl+F6) and the Developer Console. Use Parallel Luau (Actors) only for heavy
  computation.

## Testing

- **Play** (F5) for single-player. **Test > Clients and Servers > Start with 2+ players** for anything with
  replication, remotes or other players. Many AI bugs only appear here.
- Read the Output window after every test. Server and client errors both show there, with script and line.
- Device Emulator (Test tab) for phone and tablet layouts and touch controls.
- Data: rejoin tests in Studio (with API access on) and once in a live published server before launch.
- With Studio MCP, the agent can start a play test, read the console and stop it by itself: tell it to after each
  change.
- Unit tests: Jest-Lua (it runs inside Roblox; TestEZ is legacy). Studio Assistant has a built-in unit-test skill.
  For CI: the Open Cloud Luau Execution API runs a test script in a place version and returns the logs (5 tasks
  per minute per key).
- Rojo users: `selene src`, `stylua --check src`, `luau-lsp analyze` before each play test.

## Monetization and policy

- **Game passes** are permanent perks; **developer products** are consumables; **subscriptions** are monthly
  perks. Premium Payouts are automatic.
- **Paid random items** (eggs, crates and spins bought with Robux or with currency bought with Robux):
  check `PolicyService:GetPolicyInfoForPlayerAsync(player).ArePaidRandomItemsRestricted` and show the odds before
  purchase.
- Odds for paid random items must be exact, add up to 100 %, and update live when luck boosts apply. If paid random
  items are restricted for a player, give them a free way to earn the item or hide the purchase.
- Use `PolicyService` for trading (`IsPaidItemTradingAllowed`) and ads (`AreAdsAllowed`) too.
- **Age tiers (2026):** players are grouped as Roblox Kids (5-8), Roblox Select (9-15) and Roblox (16+). To reach
  players under 16, the creator needs an age-checked, ID-verified account with 2-step verification, a completed
  Content Ratings questionnaire, and the experience must pass an evaluation. Horror, violence and romance change
  the rating: answer the questionnaire honestly.
- **AI NPCs:** experiences with long, chatbot-style AI conversations, or AI that remembers players across sessions,
  must be rated Restricted (18+). Say this in the brief when a game idea has AI characters
  (`TextGenerator` is Roblox's built-in LLM API).
- Newer commerce tools (Managed Pricing, regional prices, `OpenShop`, subscriptions) belong in a late phase; check
  the monetization docs first.
- No real-money gambling, no "free Robux" bait, no misleading ads.
- AnalyticsService (`LogOnboardingFunnelStepEvent`, `LogEconomyEvent`, `LogProgressionEvent`, `LogCustomEvent`)
  in a polish phase, so the user can see where players drop off.

## Using ClipForge assets

ClipForge (this plugin) makes animations, VFX, abilities, cutscenes and weapon models in the user's open Studio
place. Plan them in the phases instead of asking the AI to write keyframes or particle setups in code.

**Setup for the README** (Windows only; once):
1. In Claude Code: `/plugin marketplace add sweetcatboy/clipforge`, then `/plugin install clipforge@clipforge`,
   then `/clipforge:setup` (it installs the Python environment, the bot server and the Studio plugin).
2. Restart Studio, open Plugins > ClipForge, allow it to reach 127.0.0.1, and turn on **Bot Link** in its Bots tab.
3. Make an asset: `/clipforge:make dash punch`. It appears in the open place under `ReplicatedStorage.ClipForge`.
4. Before a live game: publish each animation with the plugin's Anim > Publish, and put the id in Config.

**Not on Windows?** Use Studio's own tools instead: the Studio MCP server and Assistant can generate animations
and models, or use the Animation Editor plus the Creator Store. The architecture stays the same: assets are made
outside the code, and their ids and names go in Config.

Put this line in the rules file:

> Animations, combat VFX, cutscenes and weapon models are made with ClipForge (`/clipforge:make ...`). Do not
> hand-write KeyframeSequences or particle effects. Ask me to make the asset, then use ClipForge's runtime modules.

Runtime calls, from a LocalScript:
- Effect: `require(game.ReplicatedStorage.ClipForge.FX).play("<Name>", cframe)`.
- Ability (animation and effects in sync):
  `require(game.ReplicatedStorage.ClipForge.Abilities).play("<Name>Ability", character, { animationId = "rbxassetid://<id>" })`.
  The animation's `Hit` marker (`track:GetMarkerReachedSignal("Hit")`) times the damage request to the server,
  which validates it.
- Cutscene: `require(game.ReplicatedStorage.ClipForge.Cutscene).play("<Name>", { actors = { Target = workspace.Boss } })`.
- Models: `ReplicatedStorage.ClipForge.Models.<Name>`, or a Tool made from the Models tab.
- Animations must be published (the plugin's Anim > Publish) by the experience owner before they play in a live
  game.
- So that everyone sees an effect, the server fires one remote to all clients, and each client calls `FX.play`.

## Checklists for the toolkit prompts

**Security pass:**
- Every remote handler checks types, ranges, ownership, distance, cooldowns, and a rate limit per player.
- No remote sets currency, stats, inventory or HP directly.
- Damage is computed and validated on the server.
- Purchases: ProcessReceipt is idempotent; pass ownership is checked on the server.
- Admin and debug commands check the UserId or group rank on the server.
- No server-only modules or secrets in ReplicatedStorage.
- User text is filtered.
- Data: ProfileStore (or pcall plus session locking), saved on shutdown.

**Release check:**
- No errors in Output during a 4-player local test.
- Data survives a rejoin in a live server.
- Phone layout and touch controls work in the Device Emulator; console (gamepad) input works if it is supported.
- The Maturity & Compliance questionnaire is done; the icon, thumbnails and description are set.
- Pass and product ids are in Config, not scattered in scripts.
- Paid random items check PolicyService and show the odds.
- StreamingEnabled tested at a far spawn.
- Analytics funnel events are in place.

## Libraries and tools

| Name | Use it for |
|---|---|
| Rojo (rojo.space) | Syncing files into Studio |
| Rokit | Installing Rojo, Wally, Selene, StyLua and luau-lsp per project |
| Wally (wally.run) | Package manager |
| Selene, StyLua, luau-lsp | Linting, formatting, type checking |
| ProfileStore | Player data with session locking |
| Zap or Blink | Typed, compact networking generated from a definition file (both active; ByteNet is stale) |
| `t` (osyrisrblx/t) | Runtime type checks for remote arguments |
| Trove (sleitnick RbxUtil) or Janitor | Cleaning up connections and instances |
| Signal (sleitnick RbxUtil, or GoodSignal) | Custom events |
| Promise (evaera) | Async flows with errors handled |
| React-lua (17.x, stable), Vide (0.4, active) or Fusion (0.3) | Declarative UI in code. Studio-made UI driven by a controller is fine for small games |
| jecs | ECS, for games with very many entities |
| Iris | Debug UI in development |
| TopbarPlus | Topbar buttons |
| Cmdr | Admin and debug console commands |

## Docs

- Engine guides and API reference: https://create.roblox.com/docs and https://create.roblox.com/docs/reference/engine
- Luau language: https://luau.org
- DevForum announcements (new and deprecated APIs): https://devforum.roblox.com/c/updates/announcements
- AI coding harness (Script Sync + MCP + Git): https://create.roblox.com/docs/ai/coding-harness
- Rojo: https://rojo.space/docs · Rokit: https://github.com/rojo-rbx/rokit
- ProfileStore: https://github.com/MadStudioRoblox/ProfileStore
- Paid random items: https://create.roblox.com/docs/production/monetization/paid-random-items
- Data store limits: https://create.roblox.com/docs/cloud-services/data-stores/error-codes-and-limits
- Community Standards: https://en.help.roblox.com/hc/en-us/articles/203313410
