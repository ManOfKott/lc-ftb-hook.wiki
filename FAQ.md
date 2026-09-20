# FAQ

**What happens if a claimed chunk with a private owner or marketplace listing gets unclaimed?**
Both the region assignment and any marketplace ownership/listing on that chunk are cleared. Re-claiming it later starts fresh in the Default region, state-owned, unlisted.

**Why can't I list a chunk for sale right after claiming it?**
A freshly claimed chunk is under the same "not settled yet" cooldown that leaves it unprotected until the team's next successful upkeep settlement — see [Protection Upkeep](Features#protection-upkeep). This does **not** apply to a chunk you just privately *bought* — that one can be resold immediately.

**Can I price a chunk sale in Emeralds or Emerald Blocks?**
No. Every price-setting screen rejects Emerald-based currency, whether it's Lightman's Currency's "Coins" chain Emerald Coin or its separate real-Emerald "Emeralds" chain. Use any other coin denomination.

**Can the Default region be renamed or deleted?**
No — every team always has exactly one Default region that can't be renamed or deleted. It implicitly catches any chunk not explicitly assigned to another region. Deleting a non-default region reassigns its chunks back to Default.

**Does deleting a region delete the chunks in it?**
No. Chunks are never unclaimed as a side effect of a region change — deleting a region only moves its chunks back into Default.

**Do Regions or private ownership change how much upkeep my team pays overall?**
Region assignment does — each region has its own protection settings and therefore its own price. Private ownership of a chunk does not — a privately-owned chunk still counts toward its region's chunk total for billing exactly like a state-owned one.

**Who can bypass a privately-owned chunk's protection?**
The chunk's own private owner, anyone on their whitelist, and — always, even if blacklisted — the team's officers and owner, within their own team's land.

**Does this integrate with Xaero's Minimap, or only the World Map?**
Only the **World Map**. The Minimap has no equivalent integration.

**The mod won't start — how do I find out why?**
Check your log. Only a genuinely *missing* FTB Chunks or Lightman's Currency (or an FTB Library/Teams/Chunks/Lightman's Currency version below the required minimum) blocks startup, and the error names exactly which dependency and version is the problem — see [Installation](Installation).

**A protection change I made says "pending" — when does it apply?**
At your team's next successful upkeep settlement. Switching between Allies/Team/Private (which cost the same) always applies immediately since it's never a price change; anything that would raise your bill beyond what you can currently afford is queued instead.
