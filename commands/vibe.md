---
description: Turn a game, Roblox, Minecraft plugin or mod idea into expert prompts and a reference pack for vibecoding with any AI tool (e.g. /clipforge:vibe roblox tower defense with elemental towers)
argument-hint: <your idea> [for claude code|cursor|copilot|codex|chatgpt|studio assistant] [beginner]
---

Use the `vibecode-prompts` skill (ClipForge plugin) to make a vibe pack for: $ARGUMENTS

- With no idea given, ask in one line what they want to make (platform and a one-sentence idea).
- When the words are a prompt the user wrote, improve it (the skill's "Improving a prompt the user wrote").
- When they name a feature for an existing project ("prompt to add trading to my sim"), write a feature prompt.
- Otherwise make the full pack. Write it to `vibe-pack/<slug>/` when you can write files.

Pick up the AI tool ("for cursor") and the level ("beginner", "I can't code") from the words. If they are not
given, use the skill's defaults and list them as assumptions. Ask at most one short question first, and only when
the platform is unclear (for example, a Minecraft plugin or a mod).
