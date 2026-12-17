---
title: "Weapon Stat"
url: "https://wiki.torn.com/wiki/Weapon_Stat"
last_edited: "27 June 2025, at 13:10"
saved: "2026-12-16"
---

# Weapon Stat

Every weapon in Torn comes with multiple stats associated - each have a unique **Damage** and **Accuracy** value, each weapon of the same kind has a **Stealth** rating, and you can start to earn **Weapon Experience** if you have completed the [CBT3870 Bachelor of Military Arts and Science](../education/Education-Combat%20Training.md).

Every weapon in Torn comes with an unique internal Damage and Accuracy value. The basics of these values, and their calculus, are outlined below. This section will be updated when everything is fully understood.

## Quality

The **Quality** (displayed as a percentage value) that each weapon displays is essentially a combination of the weapon's **Damage** and **Accuracy**, with a score that reflects the range of its potential in each stat. 50% of the weight is assigned to Damage and 50% to Accuracy.

- For example: A weapon has a **Damage** value range between 30.00 and 35.00, and an **Accuracy** value range between 50.00 and 55.00. If there is a listing for this weapon that has 32.00 Damage (a 40 percentile in the value range) and 54.50 Accuracy (a 90 percentile in the value range), then this weapon would have a **Quality** rating of 65%.

### Damage

The **Damage** stat represents how much damage you will be able to deal to an opponent.

The Damage weapon stat is simply a multiplier used in the calculation of damage you deal in a fight. Fists have a multiplier of 10.00 - so a weapon with a multiplier of 50.00 will do 5x as much damage assuming no other modifiers.

### Accuracy

The **Accuracy** stat is a measure of your hit chance (%) facing an opponent whose dexterity is equal to your speed.

- For example: if you have 1,000,000 speed and your opponent has 1,000,000 dexterity, using a 60.00 Accuracy weapon will allow you to hit this opponent 60% of the time.

The **Displayed Accuracy** value represents a "hit chance" modifier. Displayed Accuracy is calculated as `50% (base accuracy) + hit-chance-modifier`.

- For example: a weapon with a Displayed Accuracy value of 60.00 is `50% base value + (+10%) hit-chance-modifier`, and a weapon with a Displayed Accuracy value of 35.00 is `50% base value + (-15%) hit-chance-modifier`.

The effectiveness of this hit-chance-modifier is dependent upon your *basic hit chance*, a weighted ratio [calculated](Battle%20Stats.md#stat-weights) using your **Speed** versus your opponent's **Dexterity**. When your basic hit chance is 50%, the hit-chance-modifier is maximally effective. When your basic hit chance is 0% or 100%, the hit-chance-modifier is minimally (0%) effective.

## Rate of Fire

Please see main article for [Rate of Fire](Rate%20of%20Fire.md).

## Weapon Experience

To unlock Weapon Experience, you must complete [CBT3870 Bachelor of Military Arts and Science](../education/Education-Combat%20Training.md).

Once you have the ability to earn weapon experience, every **damaging** hit you make with a certain weapon will contribute a small amount of experience toward that weapon. It takes approximately 2,000 damaging hits to go from 0 to 100% XP.[^1]

A weapon with 100% earned experience will provide you with a 10% boost to [Damage](#damage), and a +2 bonus to Accuracy.

You will receive the bonus to Damage and Accuracy gradually as you increase Weapon XP, rather than all at once. I.e. 50% XP will provide a 5% boost to Damage and +1 bonus to accuracy.

## Stealth

There are many factors that contribute to whether you can stealth a successful attack or not; one of these is a weapons stealth rating. The exact formula is unknown, but the higher the stealth rating on your weapon, the more likely it is that your successful attacks will be anonymous.

*See also: [Stealthing](Stealthing.md)*

## Historical Notes

- Before the [second Accuracy rebuild](https://www.torn.com/forums.php#/p=threads&t=16114699), Accuracy acted as a multiplier to ones speed, increasing the speed to dexterity ratio and therefore increasing a players hit chance.

- The "Quality" rating was introduced with the [14/01/20 Patch List](https://www.torn.com/forums.php#/p=threads&f=1&t=16138978&b=0&a=0), after being first announced in the [this](https://www.torn.com/forums.php#/p=threads&f=1&t=16032407&b=0&a=0) announcement on 26/01/18.

## References

[^1]: Proxima, [Best ways to increase my Weapon exp?](https://www.torn.com/forums.php#/p=threads&t=16218431&to=21343134) (27/03/21).

**[Attacking](Attack.md)**

- **The Engine:** [The Basics](Attack.md) · [Battle Stats](Battle%20Stats.md) · [Distraction](Distraction.md) · Weapon Stats · [Weapon Bonus](Weapon%20Bonus.md) · [Elo](Elo.md)
- **Equipment:** [Weapon](../items/overviews/Weapon.md) · [Armor](../items/overviews/Armor.md) · [Loadout](Loadout.md)
- **Results:** [Leave](Leave.md) · [Mug](Mug.md) · [Hospitalize](Hospitalize.md) · [Arrest](Arrest.md)
