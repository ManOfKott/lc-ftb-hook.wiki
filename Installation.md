# Installation

## Requirements

You need **one claim mod** and **one currency mod**. Everything else is optional.

| | Mod | Version |
|---|---|---|
| Always | NeoForge | `21.1.250` or newer |
| Always | Minecraft | `1.21.1` |
| Claim mod, option 1 | [FTB Library](https://www.curseforge.com/minecraft/mc-mods/ftb-library-neoforge) + [FTB Teams](https://www.curseforge.com/minecraft/mc-mods/ftb-teams-neoforge) + [FTB Chunks](https://www.curseforge.com/minecraft/mc-mods/ftb-chunks-neoforge) | `2101.1.35` / `2101.1.11` / `2101.1.22` or newer |
| Claim mod, option 2 | [Open Parties and Claims](https://www.curseforge.com/minecraft/mc-mods/open-parties-and-claims) | `0.31` or newer |
| Currency mod, option 1 | [Lightman's Currency](https://www.curseforge.com/minecraft/mc-mods/lightmans-currency) | `1.21-2.3.0.5` or newer |
| Currency mod, option 2 | [Create: Numismatics](https://www.curseforge.com/minecraft/mc-mods/numismatics) | `1.1.0` or newer |

All of these are declared as **optional** dependencies. NeoForge only checks their minimum version if they are installed. The mod itself checks at startup that at least one claim mod and one currency mod are present.

> **Getting "Mod lc_ftb_hook requires ftbchunks …" or "requires lightmanscurrency …" from NeoForge?** Then that machine runs an **older version (3.x)** of this mod, where FTB Chunks and Lightman's Currency were still required. Check the jar name in the `mods/` folder of the server (not only your client) and update it to 4.0.0 or newer.

### Optional

- **[Xaero's World Map](https://www.curseforge.com/minecraft/mc-mods/xaeros-world-map)** (client side): claims, regions, ownership and marketplace listings on the World Map. See [Features](Features#xaeros-world-map-integration). With FTB Chunks you also need the [FTB Chunks x Xaero's Compat](https://www.curseforge.com/minecraft/mc-mods/ftb-chunks-x-xaeros-compat) addon for FTB claims to show on the map; OPAC claims show on Xaero's maps natively. The integration is never required and turns itself off with a single log warning if a Xaero update changes something underneath it.

## Choosing the backends

With only one claim mod and one currency mod installed there is nothing to choose. If you have both claim mods or both currency mods installed (for example FTB Chunks for another reason), set them in `config/lc_ftb_hook-server.toml`:

```toml
[backends]
    claimBackend = "AUTO"      # AUTO, FTB or OPAC
    currencyBackend = "AUTO"   # AUTO, LIGHTMANS_CURRENCY or NUMISMATICS
```

`AUTO` picks FTB before OPAC and Lightman's Currency before Numismatics. The startup log says which one is used, e.g. `Using claim backend OPAC (AUTO: highest-priority installed)`. An unknown or not installed value falls back to `AUTO` with a warning. Changing a backend needs a server restart.

## Startup checks

- **No claim mod or no currency mod installed:** the mod refuses to start and the log says exactly what is missing (`LC FTB Hook cannot load: …`).
- **FTB Chunks or Lightman's Currency at a different exact version than the mod was built against:** the mod starts and logs a warning. This is usually harmless.
- **A companion mod below its minimum version:** NeoForge blocks loading and names the mod.
- **Xaero's World Map, OPAC, Numismatics:** their versions are only logged.

## Steps

1. Put the mod jar into the `mods/` folder of the **server and every client**. It adds network messages and client screens, so both sides need it.
2. Add your claim mod and currency mod (see above).
3. Start the server or a singleplayer world. Two config files are generated:
   ```
   config/lc_ftb_hook-server.toml               (prices, upkeep, backends, war)
   config/lc_ftb_hook-protection-prices.toml    (price of every protection, dismantle order)
   ```
4. Tune them to your server's economy. See [Configuration](Configuration).
5. In game, follow [Getting Started](Getting-Started).

## Updating

Update the jar on the server and all clients. New versions keep existing saves working. At every server start the mod copies its own world data to `world/data/lc_ftb_hook_backups/` (the newest 10 copies are kept), so an update can always be rolled back.
