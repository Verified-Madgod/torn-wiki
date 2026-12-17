---
title: "Mug"
url: "https://wiki.torn.com/wiki/Mug"
last_edited: "16 September 2026, at 22:08"
saved: "2026-12-16"
---

# Mug

One of the three main options you have after winning an attack is to **Mug** them. Mugging allows you to steal a percentage of your opponents cash on hand, and so this can be very profitable if executed well.

## Mugging Mechanics

The base percentage you are able to steal from a player is 5%. This value is then modified with a multi-dice-roll RNG up to 10%, however lower percentages closer to 5% are favoured and values close to 10% would be extremely rare.

This percentage can be increased further using merits to upgrade Masterful Looting. Masterful Looting modifies the base percentage itself by up to 50%, meaning your mug percentage would now fall between 7.5 - 15%.

With weapon bonus [Plunder](Weapon%20Bonus.md) additional 20% to 49% can be mugged, depending on the weapon bonus. Plunder and Masterful Looting modifiers are additive.

7\* [Clothing Stores](../companies/Clothing%20Store.md) provide a 75% mugging reduction, so you should make sure to check your target first!

*The table below outlines the minimum and maximum money mugged at 50% plunder with maximum mugging merits (50% bonus).*

*Values are calculated using the following formula:*

*Mugged Percentage = Base Rate \* (1 + Mugging Merits + Plunder Bonus)*

*Example (Base 5%) \* (1 + 0.50 + 0.50) = 10*

| Method | Min | Max | Max possible mug at $1,000,000 | with Clothing Store |
|---|---|---|---|---|
| Base | 5% | 10% | $100,000 | $25,000 |
| Mugging Merits | 7.50% | 15.00% | $150,000 | $37,500 |
| Plunder Only | 7.50% | 15.00% | $150,000 | $37,500 |
| Mugging Merits<br>+ Plunder | 10% | 20% | $200,000 | $50,000 |

*At minimum plunder bonus of 20%, but maximum mugging merits you can mug minimum 8.5%.*

## Mug Protection

When you are mugged, the amount you have leftover in your wallet is now "protected". Over the next 12 hours this protected value will decrease linearly towards zero. If you are mugged again, a mugger will only have access to an amount equal to (value in your wallet - value protected).

If you interact with protected funds, this invalidates the protection on them. In this context interacting with protected funds means removing them from your wallet in any way - including buying items, gambling, or depositing money into a vault. As an example:

\- You are mugged and left holding $100m. This means you have $100m protection. If you are given more money on top of this, and mugged again, the mugger will only have access to the money on top of the $100m. - If however you bank $70m leaving $30m on hand, your protection will now be set to $30m and cannot be increased again.

Any mug will fully reset any existing mug protection you may have.

## Buy-mugging

Buy-mugging is the practice of purchasing items from an unsuspecting victim's Bazaar or Item Market listings and mugging the seller instantly as the money from the purchase is deposited into their wallet.

Players can protect themselves from buy-mugging in a number of ways, including travelling and self-hosping.

## Negative Cash on Hand

In certain scenarios, a player may carry a negative cash balance due to debt or other reasons. If a player’s cash on hand is below zero, successful muggings will yield $0.

## Patch History

Released **prior** to Patch list #1

**[Patch list #119 : 26/11/19](https://www.torn.com/forums.php#/p=threads&t=16130693)**

- Refactored attacking mug system (removed old classes and code).

**[Patch list #115 : 29/10/19](https://www.torn.com/forums.php#/p=threads&t=16126128)**

- Changed mugging rates to flat-rate 5% - 10% (higher is rarer).
- Changed 'Masterful looting' merit upgrade, reducing it from 10% per upgrade to 5%.
- Changed mug protection system so interacting with protected funds removes protection.

**[Attacking](Attack.md)**

- **The Engine:** [The Basics](Attack.md) · [Battle Stats](Battle%20Stats.md) · [Distraction](Distraction.md) · [Weapon Stats](Weapon%20Stat.md) · [Weapon Bonus](Weapon%20Bonus.md) · [Elo](Elo.md)
- **Equipment:** [Weapon](../items/overviews/Weapon.md) · [Armor](../items/overviews/Armor.md) · [Loadout](Loadout.md)
- **Results:** [Leave](Leave.md) · Mug · [Hospitalize](Hospitalize.md) · [Arrest](Arrest.md)
