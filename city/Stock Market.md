---
title: "Stock Market"
url: "https://wiki.torn.com/wiki/Stock_Market"
last_edited: "5 May 2026, at 21:35"
saved: "2026-12-16"
---

# Stock Market

The **stock market** is where you can buy and sell shares in a variety of stocks, for investing in **benefit blocks** or speculative trading.

## Stock Trading

### Getting Started

In order to use the stock market you must first own a **Stock Ticker**. This can be purchased for 50 [Points](../player/Point.md) from the [Points Building](../player/Point.md#points-building).

The stock market can be accessed via the URL: [https://www.torn.com/page.php?sid=stocks](https://www.torn.com/page.php?sid=stocks)

If you own any shares in any stock, you will also have the stock market icon displayed in your Information panel, with a direct link to the stock market.

### Buying and Selling

- To buy or sell shares in a particular stock, click on the cell in the "Owned" column. This will open up a panel where you can buy and sell shares, as well as a table of data regarding your current purchases.

- There are no limits to how many shares you can purchase, sell or own at any one time. Buying and selling shares is an instantaneous process, although if you attempt to do so while prices are updating it may take a few (~10) seconds before asking you to confirm the order again with the new share price.

- Buying doesn't come with any tax.

- Selling shares comes with a fee of 0.1% of the total value you sell. For example, if you sell $1,000,000 in total value, a fee of $1,000 is taken. This fee was waived between 06/04/21 and 20/04/21.

- You can sell individual purchases via the link in the purchase history table, alternatively you can also input the number of shares to sell in the input field above this table.

- Purchases can be merged into a single "position"; doing this will average all of the data, including "Bought price", "Bought date", "Profit" and "Change".

- Stocks cannot be bought or sold while in hospital, jail or traveling.

- Stocks can be bought while player is being attacked, but if player becomes unconscious(life reaches 0, but in not in hospital yet), then stocks become unavailable.

- Stocks cannot be traded directly between players. Since shares are bought and sold instantaneously, there is no longer a requirement for P2P trading. All stocks will be bought and sold via the stock market.

- The profits, losses, and fees paid are included in the personal stats under 'investments' heading. 'Profits/losses received' are not inclusive of 'fees paid'. This information is not visible to others.

### Stock Prices

Regarding the prices of the stocks, Chedburn made the following comments.[^1]

- Price movements are now every minute (instead of every 15 minutes) and are based on real-world stocks in the same industries as Torn's; we won't be able to provide any more information than this.

- Stock prices are expected to increase by an average of 10% per year; however, there are no guarantees. Some stocks can be incredibly volatile, doubling within a month or crashing significantly.

## Stock Benefits

Stock Benefits come in two types: "Passive" or "Active".

- **Passive** benefits require owning the correct number of shares for 7 days before the benefit activates. **Active** benefits pay out dividends every 7 or 31 days.

- It is possible to own multiple "increments" of each **Active** benefit stock. Every successive increment costs double that of the previous increment.
  - For example, a benefit block of FHG costs 2,000,000 shares - paying out 1 FHC every 7 days. This means the second increment costs 4,000,000 shares (for a total of 6,000,000) - paying out a second FHC every 7 days, and the third increment costs 8,000,000 shares (for a total of 14,000,000) - paying out a third FHC every 7 days.

- If you currently have time progression toward an **Active** benefit dividend, purchasing additional increments will not reset this progression. Instead, progression will continue for the previous amount owned until the dividend is ready, and after this time progression will begin toward multiple increments.
  - For example: You have 1 increment of FHG and have owned it for 3 days. You then purchase 2 more increments. After 4 days, you will receive 1 FHC. At this point progression begins again and after 7 days you will receive 3 FHCs.

- **Active** benefits cannot be stored and must be claimed before any time progression can be made toward another. This means that if you are currently receiving 1 FHC per week, you cannot go inactive for 2 weeks and collect 2 FHC. Progression toward a benefit works on a daily cron at midnight, meaning there is a 24 hours window in which to collect dividends before any time progression toward the next dividend is lost.
  - Only MCS stock dividend is capped at 10 blocks. This limits players to 1,000 energy, which also represents the maximum energy a player can hold at any given time.
  - Once a dividend is available to collect you will receive the following event: “A stock dividend from X is now available for withdrawal from the Stock Exchange.”

### Summary Table

**Stock Benefits**

| Name | Acronym | Shares | Type | Frequency | Benefit |
|---|---|---|---|---|---|
| Alcoholics Synonymous | ASS | 1,000,000 | Active | 7 days | 1x [Six Pack of Alcohol](../items/supply-packs/Six-Pack%20of%20Alcohol.md) |
| Big Al's Gun Shop | BAG | 3,000,000 | Active | 7 days | 1x Ammunition Pack ([Special Ammo](../items/ammo/Ammo.md#special-ammo)). Does not provide special ammo for following ammos: [Stone](../items/ammo/Stone.md), [Egg](../items/ammo/Egg.md), [Snow Ball](../items/ammo/Snow%20Ball.md), [Dart](../items/ammo/Dart.md), [Bolt](../items/ammo/Bolt.md), [Taser Cartridge](../items/ammo/Taser%20Cartridge.md), [Flare](../items/ammo/Flare.md), Litre of Fuel and [40mm Grenade](../items/ammo/40mm%20Grenade.md). |
| Crude & Co | CNC | 7,500,000 | Active | 31 days | $80,000,000 |
| Eaglewood Mercenary | EWM | 1,000,000 | Active | 7 days | 1x [Box of Grenades](../items/supply-packs/Box%20of%20Grenades.md) |
| Empty Lunchbox Traders | ELT | 5,000,000 | Passive | -- | 10% Home Upgrade Discount ([Property](Property.md)) |
| Evil Ducks Candy Corp | EVL | 100,000 | Active | 7 days | 1000 [Happy](../player/Happy.md) |
| Feathery Hotels Group | FHG | 2,000,000 | Active | 7 days | 1x [Feathery Hotel Coupon](../items/boosters/Feathery%20Hotel%20Coupon.md) |
| Grain | GRN | 500,000 | Active | 31 days | $4,000,000 |
| Herbal Releaf Co. | CBD | 350,000 | Active | 7 Days | 50 [Nerve](../player/Nerve.md) |
| Home Retail Group | HRG | 10,000,000 | Active | 31 days | 1x Random [Property](Property.md) |
| I Industries Ltd. | IIL | 1,000,000 | Passive | -- | 50% [Virus](../items/overviews/Viruses.md) Coding Time Reduction |
| Insured On Us | IOU | 3,000,000 | Active | 31 days | $12,000,000 |
| International School TC | IST | 100,000 | Passive | -- | Free [Education](../education/Education.md) Courses |
| Legal Authorities Group | LAG | 750,000 | Active | 7 days | 1x [Lawyer Business Card](../items/boosters/Lawyer's%20Business%20Card.md) |
| Lo Squalo Waste Management | LOS | 7,500,000 | Passive | -- | 25% Boost to [mission](../missions/Mission.md) credits and money earned |
| Lucky Shots Casino | LSC | 500,000 | Active | 7 days | 1x [Lottery Voucher](../items/supply-packs/Lottery%20Voucher.md) |
| Mc Smoogle Corp | MCS | 350,000 | Active | 7 days | 100 [Energy](../player/Energy.md) |
| Messaging Inc. | MSG | 300,000 | Passive | -- | Free Classified Advertising ([Newspaper](../site/Newspaper.md)) |
| Munster Beverage Corp. | MUN | 5,000,000 | Active | 7 days | 1x [Six Pack of Energy Drink](../items/supply-packs/Six-Pack%20of%20Energy%20Drink.md) |
| Performance Ribaldry Network | PRN | 1,000,000 | Active | 7 days | 1x [Erotic DVD](../items/boosters/Erotic%20DVD.md) |
| PointLess | PTS | 10,000,000 | Active | 7 days | 100 [Points](../player/Point.md) |
| Symbiotic Ltd. | SYM | 500,000 | Active | 7 days | 1x [Drug Pack](../items/supply-packs/Drug%20Pack.md) |
| Syscore MFG | SYS | 3,000,000 | Passive | -- | [Advanced Firewall](#additional-benefits-description) |
| TC Media Productions | TCP | 1,000,000 | Passive | -- | [Company](../companies/Company.md) Sales Boost |
| TC Music Industries | TMI | 6,000,000 | Active | 31 days | $25,000,000 |
| Tell Group Plc. | TGP | 2,500,000 | Passive | -- | [Company](../companies/Company.md) Advertising Boost |
| The Torn City Times | TCT | 100,000 | Active | 31 days | $1,000,000 |
| Torn & Shanghai Banking | TSB | 3,000,000 | Active | 31 Days | $50,000,000 |
| Torn City Clothing | TCC | 7,500,000 | Active | 31 days | 1x [Clothing Cache](../items/overviews/Cosmetic%20Cache.md) |
| Torn City Health Service | THS | 150,000 | Active | 7 days | 1x [Box of Medical Supplies](../items/supply-packs/Box%20of%20Medical%20Supplies.md) |
| Torn City Investments | TCI | 1,500,000 | Passive | -- | 10% [Bank](Bank.md) Interest Bonus |
| Torn City Motors | TCM | 1,000,000 | Passive | -- | 10% [Racing](https://wiki.torn.com/wiki/Racing) Skill Boost |
| West Side University | WSU | 1,000,000 | Passive | -- | 10% [Education](../education/Education.md) Course Time Reduction |
| Wind Lines Travel | WLT | 9,000,000 | Passive | -- | Private Jet Access ([Travel](../travel/Travel.md))<br>Immune to the [Detective Agency](../companies/Detective%20Agency.md)'s flight delay company special |
| Yazoo | YAZ | 1,000,000 | Passive | -- | Free Banner Advertising ([Newspaper](../site/Newspaper.md)) |

### Additional Benefits Description

- **Syscore MFG (SYS)** - Advance Firewall - provides protection to player and player's company against:
  - Intricate Hack - Software Corporation
    - Hack a company's bank account for up to 3% total cash
  - Proxy Hacking - Software Corporation/Cyber Cafe
    - Cancelling a targets virus programming
  - IP Tracing - Cyber Cafe
    - View lister of anonymous bounties

- **Home Retail Group (HRG)** - Random property - Each property between Trailer and Private Island has an equal chance (1/13) of being given.

- **Insured on Us (IOU)** - Possible chance to be involved in a class action lawsuit (Receive cash) when somebody in the [Law city job](../companies/Job.md#law) uses the Paralegal special.

- **Big Al's Gun Shop (BAG)** - **1x Ammunition Pack** contains special ammo matching your equipped weapon type, with the following quantities:
  - 6x for [Heavy artillery](../combat/weapon-classes/Heavy%20artillery.md) (e.g., RPG, Warhead)
  - 100x for [pistol](../combat/weapon-classes/Pistol.md) calibers like .380 ACP, .44 Special, or 12 Gauge ([Shotgun](../combat/weapon-classes/Shotgun.md))
  - 250x for calibers such as:
    - .45 ACP ([Pistol](../combat/weapon-classes/Pistol.md))
    - 5.45mm ([Rifle](../combat/weapon-classes/Rifle.md))
    - 5.56mm ([Rifle](../combat/weapon-classes/Rifle.md))
    - 7.62mm ([Rifle](../combat/weapon-classes/Rifle.md))
    - 5.7mm High Velocity ([Pistol](../combat/weapon-classes/Pistol.md)/[SMG](../combat/weapon-classes/SMG.md))
    - 9mm Parabellum ([Pistol](../combat/weapon-classes/Pistol.md))

## Patch History

Released in **Patch list #187**

**[Patch list #259 : 04/10/22](https://www.torn.com/forums.php#/p=threads&t=16299051)**

- Changed Mc Smoogle dividend increments to cap out at 10 (1,000 energy)

**[Patch list #199 : 06/07/21](https://www.torn.com/forums.php#/p=threads&t=16233821)**

- Released new stock Munster Beverage Corp. which provides Six Packs of Energy Drink.
- Fixed Monopoly requirements to be based on the current number of live stocks instead of simply 30.

**[Patch list #198 : 29/06/21](https://www.torn.com/forums.php#/p=threads&t=16232997)**

- Released new stock Alcoholics Synonymous which provides Six Packs of Alcohol

**[Patch list #197 : 22/06/2021](https://www.torn.com/forums.php#/p=threads&t=16232105)**

- Changed Stock Market sells to remove shares from the newest transaction rather than the oldest

**[Patch list #190 : 27/04/21](https://www.torn.com/forums.php#/p=threads&t=16224147)**

- Added red warnings to the Stock Market when selling shares that will interrupt a benefit or dividend cycle.
- Added ability to share Stock Market graphs by copying page URLs.

**[Patch list #189 : 20/04/21](https://www.torn.com/forums.php#/p=threads&t=16223027)**

- Added persistent column sorting on the Stock Market by tapping / clicking the headers
- Added gold variant of the Stock Market user icon to indicate collectable dividends
- Added 0.1% fee to Stock Market sales after the two week free period
- Added personal stat to record 'Stock fees paid'
- Added stock market price change headlines to the News Ticker

**[Patch list #188 : 13/04/21](https://www.torn.com/forums.php#/p=threads&t=16221793)**

- [API] Released 'user' -> 'stocks' and 'torn' -> 'stocks' selections for the new stock market

**[Patch list #187 : 06/04/21](https://www.torn.com/forums.php#/p=threads&t=16220038)**

- Released Stocks 3.0

## References

[^1]: Chedburn, [Stocks 3.0](https://www.torn.com/forums.php#/p=threads&t=16220039) (06/04/21).

**[City](City.md)**

- **West Side:** [Education](../education/Education.md) · [Your Gym](Gym.md) · [Travel agency](../travel/Travel.md)
- **North Side:** [Auction House](Auction%20House.md) · [Bazaar Directory](Bazaar%20Directory.md) · [Church](Church.md) · [Item Market](Item%20Market.md) · [Points Building](../player/Point.md#points-building) · [Points Market](../player/Point.md#points-market)
- **Red-Light:** [Casino](../casino/Casino.md) · [Dump](Dump.md) · [Loan Shark](Loan%20Shark.md) · [Missions](../missions/Mission.md) · [Raceway](Raceway.md)
- **Residential:** [Estate Agents](Estate%20Agents.md) · [Your Property](Property.md)
- **City Center:** [Chronicle Archives](../site/Newspaper.md#archive) · [City Hall](City%20Hall.md) · [Community Center](../events/TC%20Community.md) · [Hospital](Hospital.md) · [Jail](Jail.md) · [Museum](Museum.md) · [Player Committee](Committee.md) · [Staff](Staff.md) · [Visitor Center](../about-the-wiki/Main%20Page.md)
- **Financial:** [Bank](Bank.md) · [Donator House](../player/Donator.md) · [Messaging Inc](../site/Newspaper.md#classified-ads) · Stock Market
- **East Side:** [Big Al's Gun Shop](Big%20Al's%20Gun%20Shop.md) · [Bits 'n' Bobs](Bits%20'n'%20Bobs.md) · [Cyber Force](Cyber%20Force.md) · [Docks](Torn%20Docks.md) · [Jewelry Store](Jewelry%20store.md) · [Nikeh Performance](Nikeh%20Performance.md) · [Pawn Shop](Pawn%20Shop.md) · [Pharmacy](Pharmacy.md) · [Post Office](Post%20Office.md) · [Print Store](Print%20Store.md) · [Recycling Center](Recycling%20Center.md) · [Super Store](Super%20Store.md) · [Sweet Shop](Sally's%20Sweet%20Shop.md) · [TC Clothing](TC%20Clothing.md)
