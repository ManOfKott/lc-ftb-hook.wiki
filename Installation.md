# Installation

## Requirements

| Mod | Version |
|---|---|
| [FTB Library](https://www.curseforge.com/minecraft/mc-mods/ftb-library-neoforge) | `2101.1.35` or newer |
| [FTB Teams](https://www.curseforge.com/minecraft/mc-mods/ftb-teams-neoforge) | `2101.1.11` or newer |
| [FTB Chunks](https://www.curseforge.com/minecraft/mc-mods/ftb-chunks-neoforge) | `2101.1.22` or newer |
| [Lightman's Currency](https://www.curseforge.com/minecraft/mc-mods/lightmans-currency) | `1.21-2.3.0.5` or newer |
| NeoForge | `21.1.250` or newer |
| Minecraft | `1.21.1` |

All four companion mods are **required** — the mod refuses to start if FTB Chunks or Lightman's Currency is missing entirely, and NeoForge itself blocks loading if FTB Library/Teams/Chunks or Lightman's Currency are below their listed minimum version.

### Optional: Xaero's World Map integration

If [Xaero's World Map](https://www.curseforge.com/minecraft/mc-mods/xaeros-world-map) (and the [FTB Chunks x Xaero's Compat](https://www.curseforge.com/minecraft/mc-mods/ftb-chunks-x-xaeros-compat) addon) are also installed **client-side**, claimed chunks, regions, ownership, and marketplace listings show up directly on the World Map — see [Features](Features#xaeros-world-map-integration). This integration is entirely optional: it's never required to start the mod, and is built to degrade gracefully (log a warning once, then quietly disable itself) rather than crash if a future Xaero update changes something underneath it.

## Version checking

- **Missing FTB Chunks or Lightman's Currency** → the mod refuses to start and the log names exactly which one is missing.
- **FTB Chunks or Lightman's Currency present but at a different exact version than this mod was built against** → the mod still starts, but logs a warning. This is usually harmless for a patch-level release; open an issue if something actually breaks.
- **FTB Library/Teams below their minimum version** → blocked by NeoForge's own dependency resolution before this mod even loads.
- **Xaero's World Map** → never checked or required, just logged if present (see above).

## Steps

1. Download the mod jar and place it in your `mods/` folder.
2. Install FTB Library, FTB Teams, FTB Chunks, and Lightman's Currency (versions above) into the same `mods/` folder.
3. Start the server (or single-player world). The config file is generated automatically on first launch at:
   ```
   config/lc_ftb_hook-server.toml
   ```
4. Tune the config to your liking — see [Configuration](Configuration).
5. In-game, follow [Getting Started](Getting-Started) to walk through claiming your first chunk and setting up protection.

> **Both sides required.** Install the mod on **every client as well as the server** — it registers custom network payloads and client-side UI (info panels, region/marketplace screens).
