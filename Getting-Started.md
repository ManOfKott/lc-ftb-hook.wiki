# Getting Started

This walkthrough assumes the mod is installed per [Installation](Installation). It works the same with FTB Chunks and OPAC; where they differ, both are described.

## 1. Solo or party

You can play solo or in a party (FTB Teams party or OPAC party). A **solo player** pays everything from their own bank account. A **party** gets its own **team account** in the active currency mod as soon as it is founded, and its claims, upkeep and refunds go through that account.

Only a party's **officers and owner** may claim or unclaim for it. Plain members can't, not even within the free chunks.

## 2. Fund your account

| Currency mod | Personal account | Party account |
|---|---|---|
| Lightman's Currency | Your normal bank account (ATM) | The party's Lightman's Currency team account. Select it in the ATM; officers and owner are its admins. |
| Create: Numismatics | Your normal account (Bank Terminal) | `/lc_ftb_hook team_bank deposit <amount>` moves money from your account to the party's. Officers and owner can also bind a bank card to it with `/lc_ftb_hook team_bank card` and open it at a Bank Terminal. |

`/lc_ftb_hook team_bank balance` shows the party's balance with either currency mod. Amounts are in the currency's smallest coin: a Lightman's copper coin or a Numismatics spur.

## 3. Claim your first chunk

Claim as you normally would with your claim mod:

- **FTB Chunks:** the FTB Chunks map (or the right-click menu on Xaero's World Map).
- **OPAC:** OPAC's menu (default key `'`), or select an area on Xaero's World Map and choose Claim.

Each claim charges the current claim price; see `claimPricingMode` in [Configuration](Configuration) for how it rises as you claim more. If you can't afford it, the claim is refused and you're told the price and your balance. Nothing is ever charged for a claim that doesn't happen. Area claims are checked as a whole: either every chunk is paid for, or none is claimed.

A freshly claimed chunk is **unprotected** until your team's next upkeep settlement; see [Protection upkeep](Features#protection-upkeep).

## 4. Set up protection

Press **N** to open the **Claims** menu (rebindable under Controls → LC FTB Hook). With FTB Chunks the same screens also open from the **Regions** button on the FTB Teams team screen.

Every team starts with one **Default** region that contains all its claims. Open it in the region list to see every protection of your claim mod. Each protection you switch on adds to your recurring upkeep, and the screen shows the price as you go. A change you can't currently afford is queued ("pending") and applies at the next settlement you can pay.

Protections that control *who* may do something have four levels: **Public**, **Allies**, **Team** and **Private**. See [Region protection settings](Features#region-protection-settings).

## 5. Create more Regions

Want part of your land protected differently, say an open border strip while your base stays locked? Create a new region in the region list, then assign chunks to it: from the N menu ("This chunk"), the FTB Chunks map (Shift+right-click), or Xaero's World Map right-click menu ("Assign to Region", or "New Region from Selection…"). Each region is billed and dismantled on its own; see [Regions](Features#regions).

## 6. Try the marketplace

Officers and the owner can **Sell as Country** to list a chunk, and other players can **Buy** it. See [Chunk Marketplace](Features#chunk-marketplace) for private ownership, whitelists/blacklists and expropriation.

## 7. (Optional) Declare war

From the **Wars** button in the N menu (or the FTB team screen) you can declare war on another team to raise their costs; see [Wars](Features#wars).

## Next steps

- [Features](Features) explains every system in detail.
- [Configuration](Configuration) lets you tune prices, upkeep timing and dismantle order.
- `/lc_ftb_hook upkeep_details` and `/lc_ftb_hook upkeep_priority` ([Commands](Commands)) are the best in-game diagnostics when a price or the dismantle order looks unexpected.
