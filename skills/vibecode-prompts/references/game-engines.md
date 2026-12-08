# Game engines and frameworks

For games outside Roblox and Minecraft. Versions were checked in December 2026. If you can browse, check them
again before pinning. Every engine below changes APIs between versions, and AI models mix up old and new APIs.
A pinned version plus a table of banned APIs and their replacements is the single biggest improvement a prompt
can make.

## Contents

- [Choosing an engine for vibecoding](#choosing-an-engine-for-vibecoding)
- [Godot](#godot) · [Unity](#unity) · [Unreal Engine](#unreal-engine)
- [Web: Phaser, Three.js, PixiJS, Babylon.js, KAPLAY, Excalibur](#web-games)
- [Bevy](#bevy) · [LÖVE](#löve) · [pygame-ce](#pygame-ce) · [Defold, MonoGame](#defold-and-monogame)
- [Universal rules for any engine](#universal-rules-for-any-engine)

## Choosing an engine for vibecoding

How well AI can work in an engine depends on how much of the project is plain text it can read and edit, and on
whether it can run a check by itself.

| The user wants | Recommend | Why it suits AI coding |
|---|---|---|
| A browser game to share by link, 2D | **Phaser 4 + TypeScript + Vite** | All text; AI knows the web stack well; runs in a browser tab; `npm run build` catches errors |
| A browser game, 3D | **Three.js + TypeScript + Vite** (or Babylon.js for more batteries) | Same as above |
| A desktop indie game, 2D or 3D, free engine | **Godot 4.7** (GDScript) | Scenes (`.tscn`) and scripts are text; small engine; runs headless for checks |
| Mobile or console, an asset store, a job-relevant skill | **Unity 6.3 LTS** (C#) | Strong C#; but scenes and prefabs are hard to edit as text, so the AI writes scripts and the user wires the scenes, or the AI uses the Unity MCP server |
| High-end 3D | **Unreal Engine 5.8** | The hardest for vibecoders: C++ compile times, and Blueprints are binary. Suggest it only to users who already know it |
| Learning to code in Python | **pygame-ce** | Tiny API; everything is code |
| Minimal Lua 2D | **LÖVE 11.5** | Tiny API; everything is code |
| Rust | **Bevy 0.20** | Everything is code, but the API changes every release, so pin it hard |

For a first game, push for single-player, 2D and a small scope. Multiplayer at least triples the work.

## Godot

**Pin:** Godot **4.7** stable (4.8 is in release candidates as of Dec 2026). GDScript with static types.
C# needs the .NET build of Godot (4.8 needs .NET 10).

**Layout:**
```text
project.godot
scenes/        # .tscn: one scene per entity or screen (player.tscn, enemy.tscn, main.tscn, ui/hud.tscn)
scripts/       # .gd next to scenes or here; one script per scene root
autoload/      # singletons: game_state.gd, audio.gd, save.gd (registered in Project Settings > Autoload)
resources/     # .tres data: weapons, enemies, levels as custom Resource classes
assets/        # art, audio, fonts
tests/         # GUT or gdUnit4
```

**Architecture:**
- Composition with scenes and nodes; "call down, signal up" (parents call children's methods, children emit
  signals).
- Shared state in autoloads; game data in custom `Resource` classes (`class_name WeaponData extends Resource`
  with `@export` fields), so the user can edit balance in the inspector.
- Typed GDScript everywhere: `var speed: float = 200.0`, `func hit(amount: int) -> void`, `Array[Enemy]`,
  `Dictionary[String, int]` (4.4+).
- Commit the `.uid` files (4.4+) with their scripts and resources.
- Jolt is the default 3D physics for new projects (4.6+).

**Modern APIs (Godot 3 code is the most common AI mistake):**

| Do not use (Godot 3) | Use (Godot 4) |
|---|---|
| `yield(obj, "signal")` | `await obj.signal`; timers: `await get_tree().create_timer(1.0).timeout` |
| `KinematicBody2D/3D`, `move_and_slide(vel, Vector2.UP)` | `CharacterBody2D/3D`: set `velocity` (and `up_direction`), then call `move_and_slide()` with no arguments |
| `export var x = 1`, `onready var`, `tool` | `@export var x: int = 1`, `@onready var`, `@tool` |
| `setget` | `var hp: int: set = _set_hp` (or an inline `set(value):`) |
| `connect("pressed", self, "_on_pressed")`, `emit_signal("died")` | `pressed.connect(_on_pressed)`, `died.emit()` |
| `Spatial`, `Position2D`, `instance()`, `rand_range()` | `Node3D`, `Marker2D`, `instantiate()`, `randf_range()` |
| `Tween` node, `File`, `Directory` | `create_tween()`, `FileAccess`, `DirAccess` |
| `get_tree().change_scene("res://x.tscn")` | `get_tree().change_scene_to_file("res://x.tscn")` |
| `TileMap` with layers | `TileMapLayer` nodes (4.3+) |

**Verify:** `godot --headless --quit` loads the project and prints script errors (run it from the project
folder). Tests with GUT or gdUnit4. Manual: press F5.

**AI-editing note:** the AI can write `.tscn` files, but they are fragile. For beginners, have the AI write the
scripts, then give numbered editor steps for building the scene ("Add a CharacterBody2D named Player, add a
CollisionShape2D child..."), or build simple node trees in code in `_ready()`.

**Docs:** https://docs.godotengine.org/en/stable/ · GDScript style guide:
https://docs.godotengine.org/en/stable/tutorials/scripting/gdscript/gdscript_styleguide.html

## Unity

**Pin:** Unity **6.3 LTS** (6000.3) for stability (supported until Dec 2027), or 6.6 for the newest features.
C# on Mono, so do not assume the newest .NET or C# features. URP is the default render pipeline. The Input
System package is the default for new projects.

**Layout:**
```text
Assets/
  _Project/
    Scripts/{Core,Player,Enemies,UI,Data}/   # one MonoBehaviour per file; namespaces match folders
    Data/            # ScriptableObject assets (weapons, enemies, waves)
    Prefabs/  Scenes/  Art/  Audio/  Input/  # Input/ holds the .inputactions asset
  Tests/{EditMode,PlayMode}/
Packages/manifest.json
```

**Architecture:**
- Small MonoBehaviours with one job each; data in ScriptableObjects; plain C# classes for logic that needs no
  scene (easy to test).
- Events (C# events or a ScriptableObject event channel) instead of `Find` lookups. Inject references with
  `[SerializeField] private` fields.
- An assembly definition (`.asmdef`) for `_Project/Scripts` and for the tests.

**Modern APIs:**

| Do not use | Use |
|---|---|
| `rb.velocity`, `rb.drag`, `rb.angularDrag` (2D too) | `rb.linearVelocity`, `rb.linearDamping`, `rb.angularDamping` |
| `FindObjectOfType<T>()`, `FindObjectsOfType<T>()`, and in 6.4+ also `FindFirstObjectByType` | `FindAnyObjectByType<T>()`, `FindObjectsByType<T>(FindObjectsSortMode.None)`, or better, serialized references |
| `Input.GetAxis`, `Input.GetKey` (the old Input Manager) | The Input System: an `InputActionAsset` with `PlayerInput`, or `Keyboard.current.spaceKey.wasPressedThisFrame` |
| `OnGUI` for game UI | UI Toolkit (UXML/USS) or uGUI with TextMeshPro |
| Custom render passes with `Execute` | `RecordRenderGraph` (Render Graph is always on in 6.3+) |
| `public` fields for the inspector | `[SerializeField] private` |
| `GetComponent` in `Update` | Cache it in `Awake` |

**Verify:** compile errors in the Console. Tests: `Unity -batchmode -projectPath . -runTests -testPlatform
EditMode -testResults results.xml`. Manual: press Play.

**AI-editing note:** scenes and prefabs are YAML that AI edits badly. Options: (a) the AI writes scripts and an
editor script (`[MenuItem]`) that builds the prefabs or scene setup; (b) numbered editor steps for the user;
(c) Unity's official MCP server (part of Unity AI, package `com.unity.ai.assistant`) lets Claude Code, Cursor or
Codex act in the editor.

**Docs:** https://docs.unity3d.com/Manual/ · https://docs.unity3d.com/ScriptReference/

## Unreal Engine

**Pin:** Unreal **5.8**. C++ with Blueprint subclasses for tuning.

**Rules:** Enhanced Input (`UInputAction`, `UInputMappingContext`, added through
`UEnhancedInputLocalPlayerSubsystem::AddMappingContext`, bound with `UEnhancedInputComponent::BindAction(Action,
ETriggerEvent::Triggered, this, &AMyCharacter::Move)`), not `BindAxis`/`BindAction` with the old project-settings
mappings. `TObjectPtr<>` for `UPROPERTY` object pointers. Chaos physics, not PhysX. `FVector` is double precision.
Gameplay Ability System for ability-heavy games.

**Vibecoding reality:** Blueprints are binary, so AI cannot edit them as text; C++ compiles are slow and errors are
verbose. Use C++ for the systems and expose `UPROPERTY(EditAnywhere)` tunables for Blueprint children the user sets up
by following steps. Epic's Unreal MCP plugin (experimental in 5.8, off by default) can let agents act in the editor.

**Docs:** https://dev.epicgames.com/documentation/en-us/unreal-engine

## Web games

**Setup (for all of them):** Vite + TypeScript (strict) with ES modules, not CDN script tags or globals.
Phaser: `npm create @phaserjs/game@latest` and pick Vite + TypeScript. Others: `npm create vite@latest my-game --
--template vanilla-ts`, then `npm i <library>`.

**Verify:** `npm run build` (type-checks and bundles) and `npx tsc --noEmit`; unit tests with Vitest for the
logic; a Playwright smoke test that loads the page and checks the console for errors. Manual: `npm run dev`.

**Architecture for every web game:**
- Keep the game state and rules in plain TypeScript modules with no rendering, and let the scenes or renderer read
  from them. That is testable and survives a framework change.
- A fixed timestep for physics and logic; delta time for everything else.
- `src/config.ts` for tunables, `src/data/` for content (levels, enemies, cards as typed objects or JSON).
- Save with `localStorage`, using a versioned save object with migrations.

| Framework | Pin | Do not use | Use |
|---|---|---|---|
| **Phaser** (2D) | **4.x** (4.0 stable since Apr 2026) | Phaser 2/CE `game.state`; Phaser 3 pipeline, FX and mask code without checking the v4 changes | Scenes (`class Game extends Phaser.Scene`), Arcade physics for most 2D; check the Phaser 4 migration notes for rendering features |
| **Three.js** (3D) | **r187** | `THREE.Geometry`, `examples/js` globals, `renderer.outputEncoding`, a manual `requestAnimationFrame` loop | `BufferGeometry`, `import ... from 'three/addons/...'`, `outputColorSpace`, `renderer.setAnimationLoop()`; for WebGPU: `import * as THREE from 'three/webgpu'` and TSL from `three/tsl` (GLSL `ShaderMaterial` does not run there) |
| **PixiJS** (2D rendering) | **v8** | `new Application({...})` used at once, `app.view`, `Loader`, `beginFill/drawRect/endFill`, `@pixi/*` packages | `const app = new Application(); await app.init({...})`, `app.canvas`, `Assets.load`, `graphics.rect(...).fill(...)`, the single `pixi.js` package |
| **Babylon.js** (3D, batteries included) | **9.x** | Cannon or Ammo physics, UMD `BABYLON` globals | `@babylonjs/core` ES modules, Havok physics v2 (`HavokPlugin`, `PhysicsAggregate`) |
| **KAPLAY** (simple 2D, beginner friendly) | **3001.x** stable | `kaboom()` (Kaboom.js is dead) | `import kaplay from "kaplay"; kaplay()` |
| **Excalibur** (2D, TypeScript first) | **1.0.x** | 0.30-era names (1.0 renamed things) | The 1.0 API docs |

Multiplayer on the web: an authoritative server with Colyseus or plain WebSockets (`ws`); the server checks every
action. Docs: https://docs.phaser.io · https://threejs.org/docs · https://pixijs.com/8.x/guides ·
https://doc.babylonjs.com · https://kaplayjs.com

## Bevy

**Pin:** `bevy = "0.20"` in `Cargo.toml`, and say in the rules file: "Use only the Bevy 0.20 API. Bevy breaks its
API every release, and most examples online are older." Docs: https://bevy.org/learn/ and the release notes for 0.20.

| Do not use | Use |
|---|---|
| `SpriteBundle`, `Camera2dBundle`, any `*Bundle` | Required components: `commands.spawn((Sprite::from_image(handle), Transform::default()))`, `Camera2d` |
| `EventReader` / `EventWriter` (for buffered events) | `MessageReader` / `MessageWriter` (0.17+) |
| `query.single()` that panics | `query.single()` returns a `Result`: handle it or use `?` in systems that return `Result` |
| `time.delta_seconds()`, `Color::rgb()` | `time.delta_secs()`, `Color::srgb()` |
| `add_system(foo)` | `add_systems(Update, foo)` |

**Verify:** `cargo check`, `cargo clippy`, `cargo test`, then `cargo run`. Turn on `dynamic_linking` for
development builds to speed up compiles.

## LÖVE

**Pin:** LÖVE **11.5** (12.0 is not released). Colours are 0-1, not 0-255. `love.load`, `love.update(dt)`,
`love.draw`; states as tables with those functions; libraries such as bump.lua (collision) and anim8 (animation)
vendored into `lib/`. Verify: `love .`. Docs: https://love2d.org/wiki/Main_Page

## pygame-ce

**Pin:** `pygame-ce` **2.5.x** (`pip install pygame-ce`; uninstall `pygame` first). The code still says
`import pygame`. Upstream pygame has no wheels for new Python versions. Use `pygame.sprite.Group`, a fixed-FPS
`Clock.tick(60)` with `dt`, one `Game` class with a state stack (menu, play, pause), and data in dataclasses.
Verify: `python -m py_compile`, `pytest` for the logic, `python main.py`. Docs: https://pyga.me/docs/

## Defold and MonoGame

- **Defold 1.13.x:** Lua; 2D-focused; small builds for web and mobile. Collada models are not supported in 1.13
  (use glTF). Docs: https://defold.com/manuals/
- **MonoGame 3.8.5:** C#, code-only, a framework rather than an editor. Project templates come from `dotnet new
  install MonoGame.Templates.CSharp`. Docs: https://docs.monogame.net

## Universal rules for any engine

Put the relevant ones in every rules file:

- Frame-rate independence: movement uses delta time; physics on the fixed step.
- No allocation in hot loops: pool bullets, enemies and particles.
- Data-driven content: enemies, items, levels and waves are data files or typed objects, not if-chains.
- One source of truth for the game state; the UI reads it and never owns it.
- A save format with a version number and migrations from the first save.
- Seeded RNG for anything procedural, so bugs can be replayed.
- Input through an action map (jump, attack), not raw keys scattered in code; rebindable later.
- A debug overlay (FPS, entity count, state) behind a key from Phase 1. It makes AI-written bugs visible.
