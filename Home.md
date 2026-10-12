# LC FTB Hook

Welcome to the wiki for **LC FTB Hook**, a NeoForge mod that turns land claiming into a real, paid economy. Chunks cost money to claim, protections cost ongoing upkeep, unpaid teams lose protection first and can be sieged in war, and land can be subdivided into independently protected Regions or sold off chunk by chunk on a player marketplace.

It works with **either claim mod** and **either currency mod**:

| Claim mod | Currency mod |
|---|---|
| [FTB Chunks](https://www.curseforge.com/minecraft/mc-mods/ftb-chunks-neoforge) + [FTB Teams](https://www.curseforge.com/minecraft/mc-mods/ftb-teams-neoforge) | [Lightman's Currency](https://www.curseforge.com/minecraft/mc-mods/lightmans-currency) |
| [Open Parties and Claims](https://www.curseforge.com/minecraft/mc-mods/open-parties-and-claims) (OPAC) | [Create: Numismatics](https://www.curseforge.com/minecraft/mc-mods/numismatics) |

Any combination works: FTB + Lightman's, FTB + Numismatics, OPAC + Lightman's, OPAC + Numismatics. You need exactly one of each; see [Installation](Installation).

> **Minecraft:** 1.21.1 · **Loader:** NeoForge · **Side:** Both (required on server and client) · **Current version:** 4.3.0

## What this mod adds

- **Paid claiming and upkeep.** Claiming costs money, protecting your land costs recurring upkeep, and unpaid protections are switched off automatically in a configurable order.
- **Team bank accounts.** Every party gets its own account in the active currency mod. Claims, upkeep and refunds go through it.
- **Regions.** Subdivide your territory into named areas, each with its own protection settings and dismantle priority. All protections of your claim mod are available: 9 with FTB Chunks, 49 with OPAC.
- **Chunk Marketplace.** Sell state-owned land to players or buy it back, or let a player privately own and loosen protection on a single chunk inside your territory.
- **Wars.** Declare war on rival teams to raise their upkeep costs.
- **Server teams (FTB Chunks).** Admin-run teams without players, for example for the spawn, claim for free and keep FTB's own protection settings.
- **Own menus.** Press **N** for the Claims menu: regions, wars, and everything about the chunk you're standing in. It works with both claim mods.
- **Xaero's World Map integration.** Claims, regions, ownership and sale prices show up on the World Map, with a right-click menu for the marketplace and region assignment.
- **Data safety.** The mod checks its own data at every start, never deletes anything that holds money, and backs its data up before every start.

## Pages

- **[Installation](Installation)**: requirements, choosing the backends, first launch
- **[Getting Started](Getting-Started)**: funding your team, claiming, protecting, Regions
- **[Features](Features)**: every system this mod adds, in detail
- **[Configuration](Configuration)**: both config files, every key, its default and what it does
- **[Commands](Commands)**: full `/lc_ftb_hook` command reference
- **[FAQ](FAQ)**

For version history, see [CHANGELOG.md](https://github.com/ManOfKott/lc-ftb-hook/blob/main/CHANGELOG.md) in the main repository. To report a bug or request a feature, open an [issue](https://github.com/ManOfKott/lc-ftb-hook/issues). Please attach your full `latest.log`, since it shows which backends and versions are in use.
