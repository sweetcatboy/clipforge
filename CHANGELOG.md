# Changelog

## Unreleased

**New**

- **Vibecoding prompts** (`vibecode-prompts` skill, `/clipforge:vibe`). It turns a game idea into a prompt pack
  for building it with an AI coding tool (Claude Code, Cursor, Copilot, Codex, Gemini, Roblox Studio Assistant, chat
  apps):
  - a game brief;
  - an `AGENTS.md` / `CLAUDE.md` rules file with pinned versions, the folder layout, the security model and a table
    of outdated APIs next to their modern replacements;
  - a kickoff prompt and phase prompts with done-when checks and test steps;
  - fix-it and maintenance prompts;
  - docs links.

  It covers Roblox (Script Sync + Studio MCP, Rojo, Studio Assistant), Paper / Folia / Velocity plugins, Fabric /
  NeoForge / Forge mods, datapacks, Bedrock add-ons, and Godot, Unity, Unreal, web frameworks, Bevy, LÖVE and
  pygame-ce, plus genre blueprints for common game types. It also improves prompts you already wrote. Roblox combat
  games plan their animations and VFX with ClipForge.

## 1.3.0

**New**

- **Try in game.** A tool in StarterPack that plays an animation and its linked effects when you click it (with
  hit-stop and camera shake). Press Play, equip it and click to see how it really looks. It holds a weapon:
  - the one attached to the preview rig (**Anim > Try in game**, or **Try in game** on a finished job);
  - or the selected weapon (**Models > Try with animation**, which plays the last animation you played).

  It plays in Studio play tests without publishing. For a live game, put the published animation id in the tool's
  `AnimationId` attribute.
- **Video animations have Hit markers.** The frames where a hand or foot moves fast and then stops sharply (a punch,
  a kick or a slash landing) get a `Hit` marker. Effects, hit-stop and damage line up with the clip's real contact.
- **Effects can attach to the weapon.** The new `Weapon` attach point puts an effect at the middle of the held
  weapon's blade.
- **Repeats:** "triple jump", "double slash", "jab x3" and "kick three times" repeat the move.
- **Effect for a move:** an effect-only request that names a move ("dodge" with VFX chosen) makes that move's own
  effect instead of a generic impact.

**Fixed**

- **Animation + VFX: the effect never played with the animation in Studio.** The plugin looked for saved effects
  inside itself instead of in the place, so every preview of a saved effect by name failed silently. Now:
  - **Anim > Play** plays the animation with its linked effects firing on their hits (with hit-stop);
  - the preview after a build does the same;
  - the Ability card fills in from the linked ability.
- **Every animation made with an effect becomes an ability.** Before, a clip whose effect had no clear peak got no
  ability at all.
- **Plugin updates deleted saved abilities.** Refreshing the runtime after an update replaced the `Abilities` module
  together with the abilities saved inside it. They are now moved into the new copy.
- Studio previews of saved abilities and cutscenes by name (plugin side) failed the same way as effects.

## 1.2.1

Fixes from bug testing, including requests from a real session.

**Words**

- Unclear messages ("make a vfx", a typo, a stray word) now ask what to make instead of building a random effect or
  a glowing cube. "surprise me" / "something cool" still makes a generated piece.
- Word forms are understood: "exploding", "punching", "freezing", "zap", "nuke", "fireworks", "turns into",
  "becomes", "summon", "super saiyan"... (in the plugin's VFX search too).
- Fixed misreads:
  - "lightning kick" and "kick with lightning" made only an effect;
  - "cross slash" made a cross punch;
  - "meteor strike" made a meteor model;
  - "fighting idle" made the relaxed idle (the move is now called Fighting Idle);
  - "punch" made the three-hit combo;
  - "throw a fireball" and "bow with petals" had no effect;
  - "jab cross hook uppercut" made one move.
- An effect said outright is always made with the move ("turns into a black hole").
- Both mode: when no move matches, the effect is still made, and the job says so (it used to fail outright).
- A one-off effect (a black hole, an explosion) fires once, on the last hit, instead of on every hit of a multi-hit
  move. Summoned effects appear in front of the character instead of at the hand.
- The same request sent twice within 5 seconds (a double-click) makes one job, not two copies in your place. The
  Create tab's Generate button is busy while it sends.
- Option text such as `"mirror": "false"` is read as false; a bad speed gets a clear error.

**Server, MCP and docs**

- Bad numbers in the API (`?limit=abc`, `?wait=nan`) returned no answer or could hang a request; they are now a 400.
  Every request gets an answer, even if something goes wrong.
- MCP: a first message starting with a byte-order mark (some shells add one) was silently dropped, so the client
  never got its `initialize` reply. Unreadable lines now get a JSON-RPC parse error.
- `"... that explodes"` picked the explosion as the main effect instead of the fireball.
- The installer no longer claims Studio reloads the plugin by itself: restart Studio after an update.

## 1.2.0

**New**

- **Animations from words**: a library of 40+ hand-keyed moves (jab, cross, hook, uppercut, front and roundhouse
  kicks, sword slash, thrust, overhead slam, spin attack, spell cast, power up, energy beam, throw, ground pound,
  block, idle, fighting idle, walk, run, sprint, jump, backflip, front flip, dash, dodge roll, hit reaction,
  knockdown, dizzy, and emotes: wave, cheer, dance, clap, bow, point, salute, shrug, flex, laugh, victory pose, sad)
  plus punch, sword and kick combos. "jab then cross then uppercut" chains moves; speed, power, side and loop words
  are read. Baked onto any R15 or R6 rig with a Hit marker on contact frames.
- **Make anything from a message**: words go to a router that decides what to make: an animation, an effect, both
  linked as an ability ("fire punch", "kamehameha"), a generated piece, a model or a cutscene. New job kind `auto`
  (the default for words), `POST /api/preview` (what words would make, without a job), MCP tools `clipforge_make`
  and `clipforge_animation_from_prompt`, Discord `!make` and mentions, `!anim` with words, `/clipforge:make`, and
  an Auto choice in the plugin's Create tab and on the server page.
- **Hit-stop** on ability hits (0.03 + 0.045 x strength seconds) and a rotation-led trauma camera shake.
- **VFX**: hits get a real hot frame (a two-layer impact stamp with a solid core that reads in daylight), layered
  shock sheets flat to the strike, smoke puffs and a dim linger: punch, critical, hit spark, uppercut, shockwave,
  crater slam, thrust, parry, landing and dash.
- **Cutscenes**: depth of field that follows the subject, sized from the shot; mood grades (boss, victory, defeat,
  reveal, cold, flashback); handheld camera drift; crash zooms (`zoom` event); letterbox sized for 2.39:1 on the
  actual screen; a new title card (band wipe, the name lands with a sheen, a flash and a small shake, the epithet
  follows); in games the other UI, core UI and mouse icon hide while it plays, the camera blends back to gameplay,
  and a death, respawn or overrun ends it. Templates use longer lenses (boss intro adds a close-up insert).
- **Models**: stylised proportions (a 4-stud one-handed sword, 1:8 blade), edge bevels, fullers, grip wraps, gems,
  a swing trail on every weapon, and a light and sparkles on glowing ones.

**Fixed**

- Held weapons: attaching a model to a rig left the blade behind where the model was built.
- Text animation holds no longer snap back to the stance at the end of a contact hold.
- Cutscene events: one failing event no longer stalls (and re-fires) the rest.

## 1.1.0

**New**

- **100-effect library** (was 11 base effects): combat (spin slash, claw strike, punch barrage, knockback, blood
  splatter, stun stars, muzzle flash, bullet impact...), elements (earthquake, earth spikes, lava burst, ice
  shatter, frost nova, chain lightning, steam, acid...), magic (smoke bomb, curse, life drain, arcane bolt, shield
  break, mana burst, time stop, star fall...), movement (super jump, launch pad, slide dust, jet burst...), game feel
  (coin burst, egg hatch, loot beam, quest complete, rebirth, XP gain, boss spawn...) and ambient loops (rain, snow,
  falling leaves, cherry blossoms, bubbles, spirit wisps, light rays...). Search, categories and favourites in the
  plugin's VFX tab.
- **VFX generator** for showcase pieces: glowing or wireframe cubes, crystals and orbs with orbit rings, wings,
  halos, hearts, rune circles, light shafts, lightning arcs, nebula, stars, floating squares, petals, leaves,
  chromatic fringes; plus impact and black-hole modes. Reroll for variations.
- **Cutscenes**: templates (boss intro, victory, dramatic reveal, ability showcase, map flyover, dialogue, defeat),
  cutscenes from a description with dialogue, or from a clip's own editing and camera work (cuts, push-ins,
  orbits, tilts, shot sizes, shake, flashes, fades). Letterbox, typewriter subtitles, titles, effects, slow motion.
  Shots scale with the filmed character's size.
- **Models**: 17 weapon and prop types in 6 styles with a glow colour; attach to a rig, make a Tool or save.
- **Abilities**: an animation and its effects in sync; clips with both get one automatically, firing the effect
  on the detected hit.
- **Customisable look**: Studio, Dark, Midnight and Light themes, any accent colour, text size and density.
- **Bots**: new job kinds `generate`, `cutscene` (prompt or clip) and `model`; `GET /api/catalog`; MCP tools
  `clipforge_generate_vfx`, `clipforge_make_cutscene`, `clipforge_make_model`; CLI `--kind generate|cutscene|model`;
  Discord `!gen`, `!cutscene`, `!model`. Claude commands `/clipforge:generate`, `/clipforge:cutscene`,
  `/clipforge:model`.
- Prompts now match the whole library and recolour by element ("ice slam", "fire tornado"), the same way in the
  plugin and on the server.

**Fixed**

- Long clips (about 10 s and up) could never be built in Studio: their saved motion data went over Roblox's
  200,000-character script limit, and the plugin retried forever. Motion data is now split into parts, a failed
  build is reported once (with **Build here** to retry), and the server pauses a job after 3 failed builds so older
  plugin versions stop retrying.
- Building several models in a row stacked them on top of each other; they now line up side by side.
- Cutscene dialogue no longer resizes while it types; titles sit in the lower third.

## 1.0.0

First release: clips from YouTube, TikTok, Instagram, X and more into Roblox animations (pose tracking,
retargeting to R15/R6) and VFX (palette, timing and motion read into 11 professional base recipes); Studio plugin,
local bot server with REST API, MCP tools, CLI, Discord bot example and a Claude Code plugin.
