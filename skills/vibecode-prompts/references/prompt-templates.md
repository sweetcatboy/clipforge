# Prompt templates and tool profiles

Templates for every part of the vibe pack. `<<DOUBLE ANGLE>>` marks what you fill in. Fill in as much as you
can from the brief and the platform reference, and leave only what the user truly has to supply (an asset id, a
group name). Remove any section that does not apply rather than leaving it empty.

## Contents

1. [Tool profiles](#1-tool-profiles): where the rules file goes and how to adapt the prompts for each tool
2. [Rules file](#2-rules-file-agentsmd)
3. [Kickoff prompt](#3-kickoff-prompt)
4. [Phase prompt](#4-phase-prompt)
5. [Feature prompt](#5-feature-prompt-existing-project)
6. [Toolkit prompts](#6-toolkit-prompts)
7. [Pack README](#7-pack-readme)
8. [Example: a strong phase prompt](#8-example-a-strong-phase-prompt)

## 1. Tool profiles

Write the rules file once as `AGENTS.md`. The README tells the user where it goes for their tool:

| Tool | Rules file | Prompt style |
|---|---|---|
| **Claude Code** | `CLAUDE.md` in the project root, containing one line: `@AGENTS.md` (it imports the file). Claude Code reads `AGENTS.md` by itself only when there is no `CLAUDE.md`, so the import is the safe pattern | Agentic: it runs builds, tests and git. Suggest plan mode (Shift+Tab, or `/plan`) for the kickoff. It can use MCP servers (Roblox Studio MCP, Unity MCP) |
| **Cursor** | Reads `AGENTS.md`. For more control: `.cursor/rules/project.mdc` with frontmatter `alwaysApply: true` (a plain `.md` in that folder is ignored; `.cursorrules` is deprecated) | Agent mode runs commands. Use `@file` mentions for context |
| **GitHub Copilot** (VS Code, CLI, coding agent) | `.github/copilot-instructions.md`. It also reads `AGENTS.md`. Scoped rules: `.github/instructions/<name>.instructions.md` with `applyTo: "src/**"` frontmatter | Use agent mode for multi-file work |
| **OpenAI Codex** (CLI, IDE, cloud) | `AGENTS.md` | Agentic. Ask it to run the build |
| **Gemini CLI** | `GEMINI.md`. It reads `AGENTS.md` only when it is added to `context.fileName` in settings (`"context": {"fileName": ["AGENTS.md", "GEMINI.md"]}`) | Agentic |
| **Devin Desktop (formerly Windsurf)**, Zed, Jules | `AGENTS.md`. Devin Desktop also has `.devin/rules/` (`.windsurf/rules/` still works) | Agentic |
| **Chat apps** (ChatGPT, Claude.ai, Gemini) | Put the rules in a Project's instructions or knowledge, or paste them at the top of the first message | It cannot run code. Ask for complete files with their paths, one file per code block, and paste errors back by hand |
| **Roblox Studio Assistant** | Assistant Skills (Markdown files with frontmatter): turn the rules file into a skill, or paste a 3-6 line context header at the start of each chat | Works inside Studio and can insert scripts and objects. Send the kickoff with `/plan` (Planning Mode), then one phase per request. Keep each request to one system. Name the script type and where it goes |
| **Browser builders** (Lovable, Bolt, Replit Agent, Rosebud) | Their project instructions or knowledge setting | Only for web games. Name the framework (Phaser, Three.js) or it picks React DOM, which is wrong for games |

Agentic tools get "run `<<build/test command>>` and fix every error before you finish". Chat tools get "give
complete files; I will paste them in and send you the errors".

Roblox has three ways to vibecode; `roblox.md` explains each one. Write the setup steps for the user's way:
- **A. Roblox's coding harness (Script Sync + the Studio MCP server + Git):** scripts sync to files on disk, and
  the agent can also run play tests and read the console in Studio. The default for agentic tools (Claude Code,
  Cursor, Codex, Gemini CLI).
- **B. Rojo:** the whole project lives in git and Rojo syncs it into Studio. For existing Rojo projects, Wally
  packages and teams.
- **C. Studio Assistant or chat copy-paste:** nothing to install, with the most manual steps.

## 2. Rules file (`AGENTS.md`)

80-200 lines. Every line should change what the AI does; cut generic advice ("write clean code").

````markdown
# <<Project name>>: project rules for AI assistants

Read this file before every task. At the end of every task, update **Current state**.

## Project
<<2-3 sentences: the game, the platform, who it is for, the current goal.>> The design is in `BRIEF.md`.

## Stack (pinned)
- <<Platform and exact version>>
- <<Language and version; typing mode>>
- <<Build, sync or package tools and versions>>
- <<Libraries and versions, each with what it is for>>
If you can browse, check these against the official docs before the first build, and tell me if any is outdated.

## Project layout
```text
<<file tree, with a 3-8 word comment for each folder or key file>>
```

## Architecture
- <<Authority model, as a rule with its reason>>
- <<Module ownership: which module owns which state, and how others reach it>>
- <<Data and persistence approach>>
- Every tunable number (speeds, costs, cooldowns, damage) lives in `<<Config path>>`. Never hard-code one in logic.
- <<Communication pattern: remotes, events, signals, packets>>

## Code style
- <<Language-specific: strict typing, naming, file naming>>
- One responsibility per module. Split any file over ~300 lines.
- Logs start with the system name, like `[Shop] bought <<item>> for <<player>>`. No logs every frame.
- Handle failure where it can happen (network, data, missing objects) with a clear message.

## Modern APIs only
| Do not use | Use instead | Why |
|---|---|---|
| <<from the platform reference: 6-15 rows most relevant to this game>> | | |

## Security and performance
- <<platform rules from the reference that apply to this game>>

## Verify every change
- Build or run: `<<command>>` (or <<Studio: press Play / Start a 2-player local server>>)
- Tests: `<<command>>`, or "none yet"
- Before saying a task is done: it builds with no errors or warnings, and you have described how to test it.

## How to work with me
- I am <<level>>. Explain changes in plain words, briefly.
- Plan first: say which files you will create or change, then build.
- Change only what the task needs. Do not rename, move or reformat unrelated code.
- Ask before adding a dependency or changing **Architecture**.
- Write complete, working code: no placeholders, no `TODO`, no "the rest stays the same".
- If something is unclear, pick the reasonable option, say what you picked, and go on.
- End every task with: files changed, how to test, known issues.

## Current state
- Phase: 0 of <<N>>, not started
- Done: none yet
- Next: Phase 1, <<name>>
- Known issues: none

## Docs
- <<4-8 official links for this stack>>
````

## 3. Kickoff prompt

300-900 words. It sets up the project and builds phase 1 only.

````text
You are a senior <<platform>> developer and game designer. We are building <<GAME NAME>>, <<one-line pitch>>.
I direct, you write the code. I am <<level, e.g. "new to coding: I can follow steps but not debug">>.

# Read first
The project rules are in AGENTS.md <<chat: "(pasted at the end of this message)">>. Follow them; they override your
defaults. Use the APIs in its "Modern APIs only" table, never the old ones.

# The game
- Fantasy: <<one line>>
- Core loop: <<30 s>> / <<5 min>> / <<session>>
- Player verbs: <<list>>

# This session: setup and Phase 1, "<<slice name>>"
## Setup
<<numbered steps: create the project from the template, folder layout, tooling, config file. Agentic: "do these".
Beginner + chat: "walk me through these one at a time".>>

## Build
- <<feature with numbers, e.g. "Clicking the tool gives +1 Shards (Config.ShardsPerClick), at most 8 clicks/s">>
- <<feature>>
- <<a config file with every tunable above>>

## Not in this phase
<<things the AI might be tempted to add: shops, pets, UI polish, monetization>>

# Done when
- [ ] <<observable check>>
- [ ] <<observable check, including persistence or multiplayer if relevant>>
- [ ] It builds or runs with no errors in <<the output window / console / Gradle>>.

# How I will test it
1. <<exact steps for a non-coder>>
2. <<what they should see>>

# How to work
1. First reply with: your plan (5-10 bullets), the files you will create, and any question that blocks you.
   <<agentic: "If nothing blocks you, go ahead."  chat: "Then wait for my go.">>
2. Build it. <<agentic: "Run `<<build/test command>>` and fix every error before you finish.">>
3. End with: files created or changed, the test steps above (adjusted if needed), anything not done, and the
   Current state section in AGENTS.md updated.
````

## 4. Phase prompt

120-400 words each. Phases run in order, and each ends playable. Repeat the 1-3 platform rules this feature is
most likely to break; do not repeat the whole rules file.

````text
Phase <<N>> of <<TOTAL>>: <<name>>

Context: read AGENTS.md first. Done so far: <<one line per finished phase>>. Read each file before changing it.
Build on the existing systems (<<CurrencyService, Config, ...>>); do not write parallel ones.

Goal: <<one sentence: what the player can do after this phase that they could not before>>

Build:
- <<feature with numbers and where it lives>>
- <<feature>>
- <<new tunables go in Config>>

Rules that matter here:
- <<e.g. "The server decides if a purchase is allowed; the client only asks. Exploiters can fire any remote.">>

Done when:
- [ ] <<observable check>>
- [ ] Everything from earlier phases still works: <<one quick regression check>>

Test:
1. <<steps>>

Finish: list the changed files, give the test steps and update Current state in AGENTS.md. Do not start Phase <<N+1>>.
````

**Phase order:** the core verb comes first (Phase 1 is the thing the player does most). Then the loop that gives the
verb a purpose (rewards, spending). Then persistence (if not already in Phase 1). Then content variety, then
social and multiplayer features, then monetization and polish. A security and performance pass and a release
checklist come last.

## 5. Feature prompt (existing project)

````text
Add <<feature>> to my <<platform>> game.

Context: <<what the game is; the relevant existing modules, with paths, and what each owns; data shapes>>.
Read <<files>> before you change anything. Rules: AGENTS.md <<or: the key rules, if they have no rules file>>.

What it does:
- <<behaviour with numbers>>
- <<edge cases: player leaves mid-action, not enough currency, inventory full, on cooldown>>

How it fits:
- <<where the logic goes; which existing system to reuse; the authority rule>>
- New tunables go in <<Config>>.

Done when:
- [ ] <<checks>>

Test:
1. <<steps>>

Do not change unrelated code or add dependencies without asking. End with the changed files and how to test.
````

## 6. Toolkit prompts

Put all of these in `prompts/toolkit.md`, each with a one-line "use when".

**Bug fix:** use when something is broken and you have an error or a clear symptom.

````text
Bug: <<what is wrong, in one line>>
Expected: <<what should happen>>
Actual: <<what happens>>
Steps to reproduce:
1. <<...>>
Full error output (unedited):
<<paste the whole error, including the stack trace and line numbers>>
Changed just before it broke: <<what you or the AI did last>>

First, explain the root cause in 2-3 sentences, with the file and line. Then fix the cause, not the symptom, with
the smallest change. Do not touch unrelated code. Add a guard or a clear log so this kind of bug is obvious next
time. Then tell me how to check that it is fixed.
````

**Break a fix loop:** use when 2-3 fixes have not worked. Patching blind makes it worse.

````text
Stop. We have tried <<N>> fixes and it is still broken, so guessing is not working. Do not change any logic yet.
1. List the 3 most likely root causes, ranked, with the evidence for and against each.
2. For each, give one quick check (a log, a value to inspect) that would confirm or rule it out.
3. Add only those temporary logs, tagged [DEBUG], and tell me exactly what to do and what to paste back.
````

**Resume:** use at the start of every new chat or session.

````text
We are continuing <<GAME NAME>>. Read AGENTS.md (especially Current state) and skim <<src folder>>.
Then tell me in 5 bullets: what exists, what works, what is next, and any problems you notice. Do not change
anything yet.
````

**Security pass:** use before publishing, and after any phase that adds remotes, commands or packets.

````text
Review <<scope>> for security problems. Think like an attacker who <<Roblox: "runs exploit scripts and can fire
any RemoteEvent or RemoteFunction with any arguments, at any rate" | Minecraft plugin: "has a hacked client and
no permissions, and clicks GUIs in unexpected ways" | mod: "sends custom payloads with any values">>.
For each issue: file and line, how it is exploited, severity, and the fix. Check at least: <<platform security
checklist from the reference>>. Then fix the high and medium ones and list what you changed.
````

**Performance pass:** use when the game lags or before a launch.

````text
The game <<symptom: "drops to 30 FPS with 20 players" / "server TPS falls in fights">>. Find the likely causes in
<<scope>>: work done every frame or tick that could run less often, things created and destroyed in loops,
expensive queries in hot paths, <<platform-specific: "remotes fired every frame" / "main-thread database calls"
/ "chunk loads">>. Rank them by impact, fix the top 3 without changing behaviour, and tell me how to measure the
difference (<<MicroProfiler / Spark profiler / the engine profiler>>).
````

**Tune the feel:** use after playtests. It changes numbers, not code.

````text
Playtesters say: <<feedback, e.g. "the first upgrade takes too long, combat feels floaty">>.
The current values in <<Config path>>:
<<paste>>
Suggest new values, with a one-line reason for each, and change only the config. If a fix needs code changes,
describe them and wait for my OK.
````

**Refactor:** use when a file is getting huge or the AI keeps breaking things in it.

````text
Refactor <<file or system>> to <<goal: "split into modules by responsibility" / "remove the duplicated damage
code">>. Behaviour must stay exactly the same. Work in small steps and keep it building after each. List what
moved where, and update Project layout in AGENTS.md.
````

**Explain:** use to learn the code and to tweak it yourself.

````text
Explain how <<system>> works for someone new to <<language>>: the flow from <<player action>> to <<result>>, which
file does what, and the lines I would change to tweak <<X>>. Keep it under 250 words.
````

**Update the rules:** use at the end of a session.

````text
Update AGENTS.md: refresh Current state, add new modules to Project layout, and add any rule we learned the hard
way this session (one line each, with the reason). Keep it under 200 lines.
````

**Release check:** use before publishing.

````text
We are about to <<publish / release v1.0>>. Go through this checklist and report pass or fail for each item, with
the fix: <<platform release checklist from the reference>>.
````

## 7. Pack README

````markdown
# <<GAME NAME>>: vibe pack

<<one-line pitch>>. Built for <<platform/version>> with <<AI tool>>.

## Setup (once)
1. <<install steps for this platform and tool, numbered, with links. Include every tool the pack relies on
   (ClipForge, Rojo, a test server, a library), or a link to its setup page.>>
2. Put `AGENTS.md` in the project root. <<tool-specific step: "For Claude Code, also create CLAUDE.md containing
   only: @AGENTS.md">>
3. <<git init and the first commit, or "Studio: File > Publish to Roblox, so version history is on">>

## Build it
1. Open <<tool>> in the project folder and paste `prompts/01-kickoff.md` (it sets up the project and builds
   Phase 1).
2. When it finishes, do the "How I will test it" steps. Move on only when every "Done when" item passes.
3. Save a checkpoint: <<"git commit -am 'Phase 1 works'" / "publish to save a version">>. If a later phase breaks
   things, you can go back to it.
4. Paste the next phase prompt. One phase per session works best. In a new session, paste "Resume" from
   `prompts/toolkit.md` first.

## When things go wrong
- Error message: the **Bug fix** prompt, with the whole error.
- Two fixes did not work: the **Break a fix loop** prompt.
- The AI made a mess: go back to your last checkpoint and run the phase again, with more detail where it went wrong.

## Phases
<<numbered list, one line each>>
````

## 8. Example: a strong phase prompt

What the quality bar looks like (Roblox simulator, phase 2). Each line is specific, has a number or a reason, and
can be checked:

````text
Phase 2 of 6: Sell and upgrade

Context: read AGENTS.md first. Done so far: Phase 1, clicking the Pickaxe tool gives Ore, shown in leaderstats and
saved with ProfileStore. Build on DataService and Config; do not add another data path.

Goal: players sell Ore for Coins and spend Coins on Pickaxe upgrades that raise Ore per click.

Build:
- A SellPad part in Workspace (tagged "SellPad"). Standing on it converts all Ore to Coins at Config.CoinsPerOre = 2.
  One sale per 1 s per player.
- An upgrade shop UI (ScreenGui, opens with a button bottom-left; mobile-friendly, 44 px minimum buttons) that lists
  Config.PickaxeUpgrades: { Name, Cost, OrePerClick }, 6 tiers, costs 50 -> 12,000 (growth about 2.8x).
- Buying sends one RemoteFunction call, PurchaseUpgrade(tierIndex). The server checks the tier is the next one,
  the player has the Coins, then deducts the Coins and sets the tier in the profile. It returns { ok, reason }. The
  UI shows the reason on failure.
- Ore per click reads the player's tier from the profile, never from the client.

Rules that matter here:
- The client only asks; the server decides. Exploiters can call PurchaseUpgrade with any number, any number of
  times: validate the type and range, and rate-limit to 5 calls/s.

Done when:
- [ ] Selling 10 Ore gives 20 Coins, and leaderstats update at once.
- [ ] Buying tier 1 costs 50 Coins and Ore per click goes from 1 to 2.
- [ ] Buying out of order, or without enough Coins, fails with a message, and no Coins are taken.
- [ ] After leaving and rejoining, Coins and the tier are kept.

Test:
1. Press Play. Click 10 times, walk onto the green SellPad: Coins goes to 20.
2. Earn 50 Coins, open the shop, buy tier 1: Coins drops by 50, and each click now gives 2 Ore.
3. Stop and Play again: your Coins and tier are still there.

Finish: list the changed files, give the test steps, update Current state. Do not start Phase 3.
````
