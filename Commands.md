# Commands

All commands live under `/lc_ftb_hook`. Regions and the marketplace are entirely menu/right-click driven (see [Features](Features)) and have no command equivalent.

| Command | Who can use it | Description |
|---|---|---|
| `/lc_ftb_hook upkeep_details` | Solo: anyone. Party: owners/officers (or ranked members with purchase permission) | Show the time until the next upkeep charge and the latest upkeep cost breakdown |
| `/lc_ftb_hook upkeep_priority` | Same as above | Show the current per-region protection dismantle order |
| `/lc_ftb_hook force_upkeep` | Server (permission level 2) | Debug/testing: makes every tracked team's upkeep settlement run on the very next server tick |
| `/lc_ftb_hook clear_wars` | Server (permission level 2) | Clears all active/pending war state for every tracked team |
| `/lc_ftb_hook seed_test_teams [count]` | Server (permission level 2), requires `debugTestTeamCommands=true` | Debug tool: seeds `count` (default set in code, capped at 100) fake test teams |
| `/lc_ftb_hook clear_test_teams [count]` | Same as above | Debug tool: removes fake test teams seeded above |
| `/lc_ftb_hook count_test_teams` | Same as above | Debug tool: reports how many fake test teams currently exist |
