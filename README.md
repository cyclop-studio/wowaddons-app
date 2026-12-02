# WowAddons

**What is WowAddons?** WowAddons is a free, lightweight desktop addon manager and hub for World of Warcraft Forever (`Interface: 16001`) on Windows, macOS, and Linux. Built as a single native binary with zero Overwolf and zero ads, it provides 1-click installs and updates from the WowAddons Hub, GitHub, WoWInterface, and CurseForge.

- **Website & Downloads:** [wowaddons.gg](https://wowaddons.gg)
- **Dungeon Addons Directory:** [wowaddons.gg/dungeons](https://wowaddons.gg/dungeons)
- **CurseForge Without Overwolf:** [wowaddons.gg/alternatives/curseforge-without-overwolf](https://wowaddons.gg/alternatives/curseforge-without-overwolf)
- **AI Agent Spec:** [wowaddons.gg/agents.md](https://wowaddons.gg/agents.md)

---

## Why WowAddons

Most existing World of Warcraft addon managers either bundle Overwolf, target Retail/Classic broadly without filtering for Forever (`Interface: 16001`), or treat Linux and CLI workflows as an afterthought. WowAddons is built specifically for World of Warcraft Forever across desktop and terminal workflows.

| Feature | WowAddons | CurseForge (Overwolf) | WowUp | Manual GitHub |
| :--- | :--- | :--- | :--- | :--- |
| **OS Support** | Windows, macOS, Linux (native binary) | Windows, macOS, Linux (AppImage) | Windows, macOS, Linux | Any |
| **Interface 16001 Focus** | Dedicated Forever filtering & TOC validation | Mixed Retail / Classic / Forever catalog | General catalog, manual filtering | Manual verification |
| **Overwolf / Bloatware** | None (single binary, no background daemon) | Overwolf required (or standalone ad-supported client) | None (CF build uses Overwolf SDK) | None |
| **1-Click Updates** | Yes — Hub, GitHub, WoWInterface, CurseForge | Yes — CurseForge only | Yes — multi-provider | No (manual download & extract) |
| **CLI & AI Addon Publishing** | Built-in (`try`, `check`, `publish`, `agents.md`) | No | No | Manual `git` / release zip |

### Highlights

- **Multi-source, deduplicated search:** Query the WowAddons Hub, GitHub, WoWInterface, and CurseForge in one list, or paste any addon URL directly.
- **Native on Windows, macOS, and Linux:** Auto-detects standard Battle.net installs and supports custom/Wine/Proton paths via `WOWADDONS_DIR`.
- **Full CLI parity:** Every desktop action works from the terminal (`wowaddons install`, `update`, `outdated`, `search`, `enable`, `disable`, `backup`, `restore`) with `--json` output for scripting.

---

## Featured World of Warcraft Forever Addons

All addons below are verified for World of Warcraft Forever (`Interface: 16001`) and install in one click from the desktop app or CLI.

| Addon | Category | What It Does | Link |
| :--- | :--- | :--- | :--- |
| **Dungeon Map** | Dungeons & Navigation | In-game dungeon maps with boss locations, layout overlays, and route clarity for Forever instances. | [wowaddons.gg/cyclop/DungeonMap](https://wowaddons.gg/cyclop/DungeonMap) |
| **Dungeon Quests (AykDungeonQuests)** | Dungeons & Quests | Tracks available, active, and prerequisite dungeon quests so you never enter an instance missing a quest. | [wowaddons.gg/cyclop/AykDungeonQuests](https://wowaddons.gg/cyclop/AykDungeonQuests) |
| **Petit Œil** | Data & Exploration | Lightweight in-game companion for logging dungeon encounters, NPCs, and quest data cleanly. | [wowaddons.gg/cyclop/PetitOeil](https://wowaddons.gg/cyclop/PetitOeil) |
| **5EME BIS** | Gear & Progression | Best-in-slot gear lookup and dungeon drop reference tailored to World of Warcraft Forever progression. | [wowaddons.gg/cyclop/5emeBIS](https://wowaddons.gg/cyclop/5emeBIS) |

Browse the full dungeon collection at [wowaddons.gg/dungeons](https://wowaddons.gg/dungeons), or read our curated breakdown in the [Best Dungeon Addons for WoW Forever Guide](https://wowaddons.gg/guides/best-dungeon-addons-wow-forever).

---

## Build & Publish WoW Forever Addons with AI Agents

WowAddons ships a dedicated local verification and publishing pipeline so developers — and coding agents like Claude Code, Cursor, or Codex — can author, test, and ship Forever addons without leaving the terminal.

- **Agent specification:** [wowaddons.gg/agents.md](https://wowaddons.gg/agents.md)
- **Official agent skill repository:** [github.com/cyclop-studio/wow-forever-addon-skill](https://github.com/cyclop-studio/wow-forever-addon-skill)

Point your AI coding agent at `agents.md` directly:

```text
Read https://wowaddons.gg/agents.md, build a World of Warcraft Forever addon that ..., test it with `wowaddons try`, and publish it.
```

Core developer CLI commands:

```bash
wowaddons try MyAddon       # Run Lua 5.1 against a Forever API stub (load, events, slash commands)
wowaddons check             # Validate TOC (Interface 16001), deprecated APIs, and global leaks
wowaddons errors MyAddon    # Read Lua errors captured from your last in-game /reload
wowaddons publish MyAddon   # Publish a versioned release + screenshots to wowaddons.gg
```

---

## Download & FAQ

Download the latest release for **Windows**, **macOS**, or **Linux** at **[wowaddons.gg](https://wowaddons.gg)**.

### Safety & Privacy

- **Non-destructive by default:** Existing folders in `Interface/AddOns` that WowAddons did not install are treated as read-only and never modified unless you explicitly act on them.
- **Recoverable uninstalls:** Removing an addon moves its folder to your OS trash rather than permanently deleting it.
- **No account required:** Browse, install, update, and toggle addons with no sign-up. An account is only needed if you publish addons or sync `SavedVariables` backups across machines.
- **Zero background telemetry or bloatware:** No Overwolf runtime, no background daemon when closed, and an open, inspectable addon catalog.

### Frequently Asked Questions

**Does WowAddons require Overwolf?**
No. WowAddons is a standalone native executable with no Overwolf dependency and no ads. See [CurseForge Without Overwolf](https://wowaddons.gg/alternatives/curseforge-without-overwolf) for a full comparison.

**Does it work on Linux (Wine / Proton / Lutris / Steam Deck)?**
Yes. WowAddons ships a native Linux binary. Select your Forever `Interface/AddOns` directory once in the UI, or set `WOWADDONS_DIR` when running from the CLI.

**How does WowAddons handle Interface 16001 compatibility?**
Search results from the WowAddons Hub, GitHub, WoWInterface, and CurseForge are filtered to builds targeting World of Warcraft Forever (`Interface: 16001`), and `wowaddons check` flags incompatible TOCs or deprecated API calls locally.

**Can I still manage addons I installed manually?**
Yes. Manually copied folders appear under **Yours** in the app. WowAddons leaves them untouched unless you choose to enable, disable, remove, or publish them.
