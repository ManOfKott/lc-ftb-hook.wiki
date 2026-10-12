# FAQ

## Setup

**Do I need FTB Chunks and Lightman's Currency?**
No. You need one claim mod (FTB Chunks or Open Parties and Claims) and one currency mod (Lightman's Currency or Create: Numismatics), in any combination. See [Installation](Installation).

**NeoForge says "Mod lc_ftb_hook requires ftbchunks …" or "requires lightmanscurrency …" although I use OPAC/Numismatics.**
That machine runs an old version (3.x) of the mod, where FTB Chunks and Lightman's Currency were still required. Check the jar in the server's `mods/` folder, not only your client's, and update it to 4.0.0 or newer.

**The mod won't start. How do I find out why?**
Search your `latest.log` for `LC FTB Hook`. If no claim mod or no currency mod is installed, it says exactly what is missing. If a companion mod is below its minimum version, NeoForge names it.

**I have both FTB Chunks and OPAC installed. Which one is used?**
FTB Chunks, unless you set `claimBackend = "OPAC"` in `[backends]` ([Configuration](Configuration#backends)). The same goes for Lightman's Currency vs. Numismatics with `currencyBackend`. The startup log states the choice.

**Why are the prices in the config so large?**
They are in tenths of a copper, so that prices can be fractions of a coin. `100000` means 10,000 copper. See [Configuration](Configuration#prices-are-in-tenths-of-a-copper).

## Money and claiming

**I can't claim past my free chunks, and the log says "Missing LC team bank account for party …".**
Update to 4.3.0 or newer. Before that, the first party on a new world (whose Lightman's Currency team got id 0) lost its account link. The error message now also states the reason when a party has no account.

**How does a party with Numismatics pay?**
Deposit with `/lc_ftb_hook team_bank deposit <amount>`. Officers and the owner can bind a bank card to the party account with `/lc_ftb_hook team_bank card` and open it at a Bank Terminal. See [Commands](Commands).

**Why can't a member of my party claim?**
Only a party's officers and owner may claim or unclaim for it, free chunks included. Promote the player.

**How do I claim the spawn without paying for it?**
With FTB Chunks, create a server team (`/ftbteams server create spawn`) and claim for it with `/ftbchunks admin claim_as spawn`. Server teams claim for free, have no upkeep, and use FTB's own protection settings. See [Server teams](Features#server-teams-ftb-chunks).

**An admin claimed for my team with `claim_as`. Who paid?**
Your team, from its account, and an unclaim refunds your team.

**Can I price a chunk sale in Emeralds?**
Not with Lightman's Currency: price screens reject the Emerald Coin and the separate "Emeralds" chain. Use any other coin.

## Protection and upkeep

**A protection change says "pending". When does it apply?**
At your team's next upkeep settlement you can pay. Switching between Allies, Team and Private costs the same and always applies immediately.

**My freshly claimed chunk isn't protected. Why?**
A new claim is unprotected until the next successful upkeep settlement, so protection can't be used before it's paid for. See [Protection upkeep](Features#protection-upkeep).

**Can I change protections in OPAC's own menu?**
No. With OPAC the protections are managed through regions and kept in sync with OPAC's sub-configs. Re-claiming your own chunk to switch its OPAC sub-config is refused for the same reason.

**My force-load doesn't apply right away.**
Force-loads and their removal are queued to the next upkeep period, because they change your bill.

## Regions and marketplace

**Can the Default region be renamed or deleted?**
No. Every team has exactly one Default region holding every chunk not assigned elsewhere. Deleting another region moves its chunks back to Default; it never unclaims anything.

**Do Regions or private ownership change what my team pays?**
Regions do, since each has its own protection settings. Private ownership doesn't: a privately owned chunk counts towards its region's bill like any other.

**Why can't I list a chunk right after claiming it?**
A freshly claimed chunk can't be sold until the next successful upkeep settlement. A chunk you just bought can be resold immediately.

**What happens to ownership and listings when a chunk is unclaimed?**
They are cleared. If the chunk is claimed again later, it starts in the Default region, state-owned and unlisted.

**Who can bypass a privately owned chunk's protection?**
Its owner, players on its whitelist, and always the team's officers and owner within their own land, even if blacklisted.

**Does this integrate with Xaero's Minimap?**
Only with Xaero's **World Map**.

## Safety

**Can an update break my world's claims or bank accounts?**
Every release is tested against copies of real server worlds. At every start the mod backs up its own data to `world/data/lc_ftb_hook_backups/`, checks it for inconsistencies, and never deletes a team account that still holds money.
