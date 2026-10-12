# Commands

All commands live under `/lc_ftb_hook`. Regions, the marketplace and wars are menu-driven: press **N**, or use the FTB/Xaero maps (see [Features](Features)).

## Players

| Command | Who | Description |
|---|---|---|
| `/lc_ftb_hook upkeep_details` | Solo players; in a party, whoever may spend the party's money | Time until the next upkeep charge and the latest cost breakdown. |
| `/lc_ftb_hook upkeep_priority` | Same | The current per-region protection dismantle order. |
| `/lc_ftb_hook team_bank balance` | Party members | Balance of your party's team account. |
| `/lc_ftb_hook team_bank deposit <amount>` | Party members | Moves money from your personal account to the party account. |
| `/lc_ftb_hook team_bank withdraw <amount>` | Whoever may spend the party's money | Moves money from the party account to your personal account. |
| `/lc_ftb_hook team_bank card` | Whoever may spend the party's money, **Numismatics only** | Binds the blank or bound bank card in your main hand to the party account, so it opens at a Bank Terminal. |

"Whoever may spend the party's money" means the officers and owner (with Lightman's Currency, the team's own bank access setting applies). Amounts are in the currency's smallest coin: Lightman's copper coins or Numismatics spurs. With Lightman's Currency, the ATM's team account works as well.

## Admins (permission level 2)

| Command | Description |
|---|---|
| `/lc_ftb_hook config list` | Lists every live-tunable config value. |
| `/lc_ftb_hook config get <key>` | Shows one value. |
| `/lc_ftb_hook config set <key> <value>` | Changes a value live and saves it to the file. Invalid values are rejected using the config's own limits. The `dismantleOrder` lists are edited in the file only. |
| `/lc_ftb_hook server_account` | Balance of the server account that claim and upkeep payments go to. With Lightman's Currency it also selects that account in your ATM so you can manage it there. |
| `/lc_ftb_hook force_upkeep` | Runs every team's upkeep settlement on the next server tick (for testing). |
| `/lc_ftb_hook clear_wars` | Clears all active and pending wars. |

## Related commands of other mods

| Command | Description |
|---|---|
| `/ftbteams server create <name>` | FTB Teams: creates a [server team](Features#server-teams-ftb-chunks), e.g. for the spawn. |
| `/ftbteams server settings_for <team> <setting> <value>` | FTB Teams: sets a server team's protection. |
| `/ftbchunks admin claim_as <team>` / `unclaim_as <team>` | FTB Chunks: claims or unclaims for another team. That team pays; server teams claim for free. |
| `/ftbchunks admin open_claim_gui_as <team>` | FTB Chunks: opens the claim map as another team. |
