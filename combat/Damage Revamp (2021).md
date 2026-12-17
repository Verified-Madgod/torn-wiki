---
title: "Damage Revamp (2021)"
url: "https://wiki.torn.com/wiki/Damage_Revamp_(2021)"
last_edited: "3 November 2021, at 14:35"
saved: "2026-12-16"
---

# Damage Revamp (2021)

On 19/10/21 a revamp of the Damage system, pertaining to [Attacking](Attack.md), was released. As there are several major changes, this page is dedicated to helping you get acquainted.

## Major Changes

### The Damage Formula

- The displayed damage value on your weapon is now exactly equal to the damage multiplier used when you fight someone.

- If your fists have a damage value of 10, a weapon with a damage value of 50 will do 5x as much damage (assuming no other bonuses).

**Note:** Previously the "Damage" value on your weapon was complicated and unintuitive - it represented a value generated from an internal number that you never see as a player. This internal value was used in two **separate** calculations - one calculated the displayed weapon damage, the second calculated the actual damage multiplier used in fights.

### Damage Modifiers

- All Damage modifiers will now be added together into one passive value, which is displayed in a fight next to your battle stat passives.

**Note:** Previously each damage modifier could be grouped into three categories, depending on where it was applied in the calculation. This process resulted in some bonuses being much weaker than others (for example weapon experience), and resulted in some bonuses being additive whilst others were multiplicative.

### Mastery and Experience

- Weapon Mastery will now provide a 1% damage bonus per upgrade, for a maximum of 10%.

**Note:** Mastery previously provided 2.5% per upgrade, for a maximum of 25%.

- Weapon Experience will now provide a 10% damage bonus at 100% XP.

**Note:** Weapon Experience previously provided 25% at 100% XP - however this was applied in a logarithmic part of the calculation, and was thus equivalent to a bonus of around 2-3% for most typical weapons.

### Weapon Base Values

- Weapon Damage values now have a range of 5.00. E.g. if the base damage value is 50.00, you may see weapons of the same kind with up to 55.00 damage.

- The only exception to this are Temporary weapons, where each temp of the same kind has a single damage value.

**Note:** Previously the damage range of a weapon was dependent on the aforementioned *internal* value that the displayed damage was generated from. Weapons ranged between the base internal value to base + 10% - e.g. a weapon with an internal base damage value of 500 could be seen with damage values generated from internal values between 500 and 550.

The table below describes the changes to each weapon's damage value.

- The column "Old Displayed" is the base damage value for that weapon in the previous damage system.
- The column "Old Equivalent" shows what that base damage value would be under the revamped damage system if the weapon were directly translated.
- The column "New Multiplier" shows what the new base damage value / multiplier is after the revamp -- many have been changed.
- The column "Buff / Nerf" calculates the percentage change in the base damage values from the old system to the new system.

**Weapon Damage Changes**

| Weapon | Old Displayed | Old Equivalent | New Multiplier | Buff / Nerf (%) |
|---|---|---|---|---|
| [9mm Uzi](../items/weapons/primary/9mm%20Uzi.md) | 65.73 | 64 | 65 | 1.56 |
| [AK-47](../items/weapons/primary/AK-47.md) | 56.16 | 58.6 | 56 | -4.44 |
| [AK74U](../items/weapons/primary/AK74U.md) | 43.52 | 50.9 | 46 | -9.63 |
| [ArmaLite M-15A4 Rifle](../items/weapons/primary/ArmaLite%20M-15A4.md) | 69.86 | 66.3 | 68 | 2.56 |
| [Benelli M1 Tactical](../items/weapons/primary/Benelli%20M1%20Tactical.md) | 37.44 | 46.9 | 39 | -16.84 |
| [Benelli M4 Super](../items/weapons/primary/Benelli%20M4%20Super.md) | 58.78 | 60.1 | 59 | -1.83 |
| [Bushmaster Carbon 15](../items/weapons/primary/Bushmaster%20Carbon%2015.md) | 50.06 | 55 | 50 | -9.09 |
| [Dual Bushmasters](../items/weapons/primary/Dual%20Bushmasters.md) | 83.95 | 74 | 76 | 2.70 |
| [Dual MP5s](../items/weapons/primary/Dual%20MP5s.md) | 85.44 | 74.8 | 78 | 4.28 |
| [Dual P90s](../items/weapons/primary/Dual%20P90s.md) | 83.95 | 74 | 77 | 4.05 |
| [Dual TMPs](../items/weapons/primary/Dual%20TMPs.md) | 86.82 | 75.5 | 79 | 4.64 |
| [Dual Uzis](../items/weapons/primary/Dual%20Uzis.md) | 88.18 | 76.2 | 80 | 4.99 |
| [Egg Propelled Launcher](../items/weapons/primary/Egg%20Propelled%20Launcher.md) | 63.86 | 63 | 64 | 1.59 |
| [Enfield SA-80](../items/weapons/primary/Enfield%20SA-80.md) | 63.41 | 62.7 | 63 | 0.48 |
| [Gold Plated AK-47](../items/weapons/primary/Gold%20Plated%20AK-47.md) | 81.99 | 72.9 | 75 | 2.88 |
| [Heckler & Koch SL8](../items/weapons/primary/Heckler%20&%20Koch%20SL8.md) | 59.91 | 60.8 | 60 | -1.32 |
| [Ithaca 37](../items/weapons/primary/Ithaca%2037.md) | 49.11 | 54.4 | 49 | -9.93 |
| [Jackhammer](../items/weapons/primary/Jackhammer.md) | 71.78 | 67.4 | 69 | 2.37 |
| [M16 A2 Rifle](../items/weapons/primary/M16%20A2%20Rifle.md) | 61.49 | 61.6 | 61 | -0.97 |
| [M249 SAW](../items/weapons/primary/M249%20SAW.md) | 67.87 | 65.2 | 67 | 2.76 |
| [M4A1 Colt Carbine](../items/weapons/primary/M4A1%20Colt%20Carbine.md) | 55.62 | 58.3 | 55 | -5.66 |
| [Mag 7](../items/weapons/primary/Mag%207.md) | 56.29 | 58.7 | 56 | -4.60 |
| [Minigun](../items/weapons/primary/Minigun.md) | 71.18 | 67 | 72 | 7.46 |
| [MP 40](../items/weapons/primary/MP%2040.md) | 35.55 | 45.6 | 37 | -18.86 |
| [MP5 Navy](../items/weapons/primary/MP5%20Navy.md) | 44.78 | 51.7 | 45 | -12.96 |
| [MP5k](../items/weapons/secondary/MP5k.md) | 42.17 | 50.1 | 42 | -16.17 |
| [Neutrilux 2000](../items/weapons/primary/Neutrilux%202000.md) | 58.78 | 60.1 | 59 | -1.83 |
| [Nock Gun](../items/weapons/primary/Nock%20Gun.md) | 111.31 | 88.5 | 95 | 7.34 |
| [P90](../items/weapons/primary/P90.md) | 48.12 | 53.8 | 48 | -10.78 |
| [Pink Mac-10](../items/weapons/secondary/Pink%20Mac-10.md) | 81.47 | 72.5 | 74 | 2.07 |
| [Prototype](../items/weapons/primary/Prototype.md) | 69.86 | 66.3 | 68 | 2.56 |
| [Rheinmetall MG 3](../items/weapons/primary/Rheinmetall%20MG%203.md) | 66.76 | 64.6 | 66 | 2.17 |
| [Sawed-Off Shotgun](../items/weapons/primary/Sawed-Off%20Shotgun.md) | 40.72 | 49.1 | 41 | -16.50 |
| [SIG 550](../items/weapons/primary/SIG%20550.md) | 61.99 | 61.9 | 62 | 0.16 |
| [Skorpion](../items/weapons/secondary/Skorpion.md) | 40.72 | 49.1 | 40 | -18.53 |
| [SKS Carbine](../items/weapons/primary/SKS%20Carbine.md) | 45.96 | 52.5 | 46 | -12.38 |
| [Snow Cannon](../items/weapons/primary/Snow%20Cannon.md) | 51.82 | 56.1 | 52 | -7.31 |
| [Steyr AUG](../items/weapons/primary/Steyr%20AUG.md) | 63.86 | 63 | 64 | 1.59 |
| [SIG 552](../items/weapons/primary/SIG%20552.md) | 72.53 | 67.8 | 69 | 1.77 |
| [Tavor TAR-21](../items/weapons/primary/Tavor%20TAR-21.md) | 65.16 | 63.7 | 65 | 2.04 |
| [Thompson](../items/weapons/primary/Thompson.md) | 39.15 | 48.1 | 39 | -18.92 |
| [TMP](../items/weapons/secondary/TMP.md) | 40.72 | 49.1 | 38 | -22.61 |
| [Vektor CR-21](../items/weapons/primary/Vektor%20CR-21.md) | 50.06 | 55 | 50 | -9.09 |
| [XM8 Rifle](../items/weapons/primary/XM8%20Rifle.md) | 50.06 | 55 | 50 | -9.09 |
| [Type 98 Anti-Tank](https://wiki.torn.com/wiki/Type_98_Anti-Tank) | 79.62 | 71.6 | 78 | 8.95 |
| [Beretta 92FS](../items/weapons/secondary/Beretta%2092FS.md) | 48.12 | 53.8 | 48 | -10.78 |
| [Beretta M9](../items/weapons/secondary/Beretta%20M9.md) | 39.15 | 48.1 | 36 | -25.16 |
| [Beretta Pico](../items/weapons/secondary/Beretta%20Pico.md) | 53.43 | 57 | 54 | -5.26 |
| [Blowgun](../items/weapons/secondary/Blowgun.md) | 14.68 | 21 | 15 | -28.57 |
| [Blunderbuss](../items/weapons/secondary/Blunderbuss.md) | 45.96 | 52.5 | 46 | -12.38 |
| [BT MP9](../items/weapons/secondary/BT%20MP9.md) | 61.49 | 61.6 | 61 | -0.97 |
| [Cobra Derringer](../items/weapons/secondary/Cobra%20Derringer.md) | 60.98 | 61.4 | 61 | -0.65 |
| [Crossbow](../items/weapons/secondary/Crossbow.md) | 23.16 | 34.8 | 35 | 0.57 |
| [Desert Eagle](../items/weapons/secondary/Desert%20Eagle.md) | 58.78 | 60.1 | 59 | -1.83 |
| [Dual 92G Berettas](../items/weapons/secondary/Dual%2092G%20Berettas.md) | 63.86 | 63 | 64 | 1.59 |
| [Fiveseven](../items/weapons/secondary/Fiveseven.md) | 51.82 | 56.1 | 52 | -7.31 |
| [Flamethrower](../items/weapons/secondary/Flamethrower.md) | 67.87 | 65.2 | 67 | 2.76 |
| [Flare Gun](../items/weapons/secondary/Flare%20Gun.md) | 16.92 | 26.1 | 18 | -31.03 |
| [Glock 17](../items/weapons/secondary/Glock%2017.md) | 21.57 | 33 | 28 | -15.15 |
| [Harpoon](../items/weapons/secondary/Harpoon.md) | 47.07 | 53.2 | 47 | -11.65 |
| [Homemade Pocket Shotgun](../items/weapons/secondary/Homemade%20Pocket%20Shotgun.md) | 62.48 | 62.2 | 63 | 1.29 |
| [Lorcin 380](../items/weapons/secondary/Lorcin%20380.md) | 16.92 | 26.1 | 27 | 3.45 |
| [Luger](../items/weapons/secondary/Luger.md) | 37.44 | 46.9 | 35 | -25.37 |
| [Magnum](../items/weapons/secondary/Magnum.md) | 55.62 | 58.3 | 55 | -5.66 |
| [Qsz-92](../items/weapons/secondary/Qsz-92.md) | 61.99 | 61.9 | 62 | 0.16 |
| [Raven MP25](../items/weapons/secondary/Raven%20MP25.md) | 25.31 | 37.1 | 29 | -21.83 |
| [RPG Launcher](../items/weapons/secondary/RPG%20Launcher.md) | 78.62 | 71.1 | 77 | 8.30 |
| [Ruger 22/45](https://wiki.torn.com/wiki/Ruger_22/45) | 31.11 | 42.2 | 32 | -24.17 |
| [S&W M29](../items/weapons/secondary/S&W%20M29.md) | 47.07 | 53.2 | 47 | -11.65 |
| [S&W Revolver](../items/weapons/secondary/S&W%20Revolver.md) | 40.72 | 49.1 | 42 | -14.46 |
| [Slingshot](../items/weapons/secondary/Slingshot.md) | 21.57 | 33 | 14 | -57.57 |
| [Springfield 1911-A1](https://wiki.torn.com/wiki/Springfield_1911-A1) | 33.46 | 44 | 33 | -25.00 |
| [Taurus](../items/weapons/secondary/Taurus%20PT92.md) | 28.43 | 40 | 30 | -25.00 |
| [Tranquilizer Gun](../items/weapons/secondary/Tranquilizer%20Gun.md) | 21.57 | 33 | 15 | -54.55 |
| [USP](../items/weapons/secondary/USP.md) | 44.78 | 51.7 | 44 | -14.89 |
| [Axe](../items/weapons/melee/Axe.md) | 33.46 | 44 | 34 | -22.73 |
| [Baseball Bat](../items/weapons/melee/Baseball%20Bat.md) | 14.68 | 21 | 16 | -23.81 |
| [Blood Spattered Sickle](../items/weapons/melee/Blood%20Spattered%20Sickle.md) | 35.55 | 45.6 | 36 | -21.05 |
| [Bo Staff](../items/weapons/melee/Bo%20Staff.md) | 14.68 | 21 | 13 | -38.10 |
| [Bread Knife](../items/weapons/melee/Bread%20Knife.md) | 16.92 | 26.1 | 19 | -27.20 |
| [Bug Swatter](../items/weapons/melee/Bug%20Swatter.md) | 12.14 | 10 | 5 | -50.00 |
| [Butterfly Knife](../items/weapons/melee/Butterfly%20Knife.md) | 23.90 | 35.6 | 24 | -32.58 |
| [Chain Whip](../items/weapons/melee/Chain%20Whip.md) | 31.11 | 42.2 | 31 | -26.54 |
| [Chainsaw](../items/weapons/melee/Chainsaw.md) | 60.98 | 61.4 | 61 | -0.65 |
| [Claymore Sword](../items/weapons/melee/Claymore%20Sword.md) | 56.95 | 59.1 | 57 | -3.55 |
| [Cleaver](../items/weapons/melee/Cleaver.md) | 51.48 | 55.8 | 51 | -8.60 |
| [Cricket Bat](../items/weapons/melee/Cricket%20Bat.md) | 54.92 | 57.9 | 18 | -68.91 |
| [Crowbar](../items/weapons/melee/Crowbar.md) | 16.92 | 26.1 | 20 | -23.37 |
| [Dagger](../items/weapons/melee/Dagger.md) | 28.43 | 40 | 28 | -30.00 |
| [Devil's Pitchfork](../items/weapons/melee/Devil's%20Pitchfork.md) | 60.98 | 61.4 | 61 | -0.65 |
| [Diamond Bladed Knife](../items/weapons/melee/Diamond%20Bladed%20Knife.md) | 60.45 | 61.1 | 60 | -1.80 |
| [Diamond Icicle](../items/weapons/melee/Diamond%20Icicle.md) | 44.78 | 51.7 | 45 | -12.96 |
| [Dual Axes](../items/weapons/melee/Dual%20Axes.md) | 71.18 | 67 | 70 | 4.48 |
| [Dual Hammers](../items/weapons/melee/Dual%20Hammers.md) | 71.18 | 67 | 70 | 4.48 |
| [Dual Samurai Swords](../items/weapons/melee/Dual%20Samurai%20Swords.md) | 71.18 | 67 | 70 | 4.48 |
| [Dual Scimitars](../items/weapons/melee/Dual%20Scimitars.md) | 71.18 | 67 | 70 | 4.48 |
| [Duke's Hammer](../items/weapons/melee/Duke's%20Hammer.md) | 14.68 | 21 | 18 | -14.29 |
| [Fine Chisel](../items/weapons/melee/Fine%20Chisel.md) | 16.92 | 26.1 | 16 | -38.70 |
| [Flail](../items/weapons/melee/Flail.md) | 73.46 | 68.3 | 71 | 3.95 |
| [Frying Pan](../items/weapons/melee/Frying%20Pan.md) | 43.52 | 50.9 | 19 | -62.67 |
| [Golden Broomstick](../items/weapons/melee/Golden%20Broomstick.md) | 58.78 | 60.1 | 60 | -0.17 |
| [Guandao](../items/weapons/melee/Guandao.md) | 62.95 | 62.5 | 63 | 0.80 |
| [Hammer](../items/weapons/melee/Hammer.md) | 13.45} | 16.9 | 17 | 0.59 |
| [Handbag](../items/weapons/melee/Handbag.md) | 67.87 | 65.2 | 67 | 2.76 |
| [Ice Pick](../items/weapons/melee/Ice%20Pick.md) | 51.48 | 55.8 | 51 | -8.60 |
| [Ivory Walking Cane](../items/weapons/melee/Ivory%20Walking%20Cane.md) | 53.59 | 57.1 | 53 | -7.18 |
| [Kama](../items/weapons/melee/Kama.md) | 35.55 | 45.6 | 35 | -23.25 |
| [Katana](../items/weapons/melee/Katana.md) | 51.82 | 56.1 | 52 | -7.31 |
| [Kitchen Knife](../items/weapons/melee/Kitchen%20Knife.md) | 25.31 | 37.1 | 25 | -32.61 |
| [Knuckle Dusters](../items/weapons/melee/Knuckle%20Dusters.md) | 18.92 | 29.5 | 11 | -62.71 |
| [Kodachi](../items/weapons/melee/Kodachi.md) | 61.99 | 61.9 | 62 | 0.16 |
| [Lead Pipe](../items/weapons/melee/Lead%20Pipe.md) | 26.62 | 38.3 | 26 | -32.11 |
| [Leather Bullwhip](../items/weapons/melee/Leather%20Bullwhip.md) | 30.09 | 41.4 | 27 | -34.78 |
| [Macana](../items/weapons/melee/Macana.md) | 57.33 | 59.3 | 57 | -3.88 |
| [Madball](../items/weapons/melee/Madball.md) | 60.45 | 61.1 | 60 | -1.80 |
| [Meat Hook](../items/weapons/melee/Meat%20Hook.md) | 61.99 | 61.9 | 62 | 0.16 |
| [Metal Nunchakus](../items/weapons/melee/Metal%20Nunchaku.md) | 61.49 | 61.6 | 61 | -0.97 |
| [Naval Cutlass](../items/weapons/melee/Naval%20Cutlass.md) | 63.86 | 63 | 64 | 1.59 |
| [Ninja Claws](../items/weapons/melee/Ninja%20Claws.md) | 39.15 | 48.1 | 39 | -18.92 |
| [Pair of High Heels](../items/weapons/melee/Pair%20of%20High%20Heels.md) | 40.72 | 49.1 | 40 | -18.53 |
| [Pair of Ice Skates](../items/weapons/melee/Pair%20of%20Ice%20Skates.md) | 44.78 | 51.7 | 43 | -16.83 |
| [Pen Knife](../items/weapons/melee/Pen%20Knife.md) | 21.57 | 33 | 21 | -36.36 |
| [Penelope](../items/weapons/melee/Penelope.md) | 15.83 | 23.9 | 17 | -28.87 |
| [Petrified Humerus](../items/weapons/melee/Petrified%20Humerus.md) | 47.71 | 53.6 | 48 | -10.45 |
| [Pillow](../items/weapons/melee/Pillow.md) | 12.14 | 10 | 3 | -70.00 |
| [Plastic Sword](../items/weapons/melee/Plastic%20Sword.md) | 12.14 | 10 | 5 | -50.00 |
| [Poison Umbrella](../items/weapons/melee/Poison%20Umbrella.md) | 35.55 | 45.6 | 35 | -23.25 |
| [Riding Crop](../items/weapons/melee/Riding%20Crop.md) | 21.57 | 33 | 21 | -36.36 |
| [Rusty Sword](../items/weapons/melee/Rusty%20Sword.md) | 12.14 | 10 | 22 | 120.00 |
| [Sai](../items/weapons/melee/Sai.md) | 32.09 | 43 | 29 | -32.56 |
| [Samurai Sword](../items/weapons/melee/Samurai%20Sword.md) | 58.78 | 60.1 | 58 | -3.49 |
| [Scalpel](../items/weapons/melee/Scalpel.md) | 45.96 | 52.5 | 56 | 6.67 |
| [Scimitar](../items/weapons/melee/Scimitar.md) | 40.72 | 49.1 | 40 | -18.53 |
| [Sledgehammer](../items/weapons/melee/Sledgehammer.md) | 58.78 | 60.1 | 58 | -3.49 |
| [Spear](../items/weapons/melee/Spear.md) | 37.44 | 46.9 | 38 | -18.98 |
| [Swiss Army Knife](../items/weapons/melee/Swiss%20Army%20Knife.md) | 23.16 | 34.8 | 23 | -33.91 |
| [Taser](../items/weapons/secondary/Taser.md) | 35.55 | 45.6 | 10 | -78.07 |
| [Twin Tiger Hooks](../items/weapons/melee/Twin%20Tiger%20Hooks.md) | 50.06 | 55 | 50 | -9.09 |
| [Wand of Destruction](../items/weapons/melee/Wand%20of%20Destruction.md) | 59.91 | 60.8 | 60 | -1.32 |
| [Wooden Nunchakus](../items/weapons/melee/Wooden%20Nunchaku.md) | 23.16 | 34.8 | 22 | -36.78 |
| [Wushu Double Axes](../items/weapons/melee/Wushu%20Double%20Axes.md) | 53.43 | 57 | 53 | -7.02 |
| [Yasukuni Sword](../items/weapons/melee/Yasukuni%20Sword.md) | 63.86 | 63 | 65 | 3.17 |
| [Book](../items/weapons/temporary/Book.md) | 12.14 | 10 | 10 | 0.00 |
| [Brick](../items/weapons/temporary/Brick.md) | 48.12 | 53.8 | 28 | -47.96 |
| [Claymore Mine](../items/weapons/temporary/Claymore%20Mine.md) | 95.28 | 80 | 83 | 3.75 |
| [Fireworks](../items/weapons/temporary/Fireworks.md) | 60.98 | 61.4 | 45 | -26.71 |
| [Grenade](../items/weapons/temporary/Grenade.md) | 100.80 | 83 | 86 | 3.61 |
| [HEG](../items/weapons/temporary/HEG.md) | 116.26 | 91.2 | 90 | -1.32 |
| [Molotov Cocktail](../items/weapons/temporary/Molotov%20Cocktail.md) | 94.94 | 79.8 | 85 | 6.52 |
| [Nail Bomb](../items/weapons/temporary/Nail%20Bomb.md) | 174.34 | 121.8 | 99 | -18.72 |
| [Ninja Stars](../items/weapons/temporary/Ninja%20Star.md) | 81.82 | 72.8 | 67 | -7.97 |
| [Snowball](../items/weapons/temporary/Snowball.md) | 33.46 | 44 | 5 | -88.64 |
| [Stick Grenade](../items/weapons/temporary/Stick%20Grenade.md) | 96.99 | 80.9 | 87 | 7.54 |
| [Throwing Knife](../items/weapons/temporary/Throwing%20Knife.md) | 89.31 | 76.8 | 69 | -10.16 |
| [Trout](../items/weapons/temporary/Trout.md) | 45.96 | 52.5 | 35 | -33.33 |
| Fists | 12.14 | 10 | 10 | 0.00 |
| Kick | 37.44 | 46.9 | 30 | -36.03 |

**Note:** Many weapons may have nerfed base multipliers, however given their wider range of possible values - it is likely to generate weapons that will do *more* damage than they would have in the old system.

## Minor Changes

- The **Anti Tank** *Primary* weapon has been changed to the **Type 98 Anti-Tank** *Secondary* weapon. Clip size has been changed to 1, and Rate-of-Fire has been changed to 1-1.

- The **M249 PARA LMG** Primary weapon has been changed to the **M249 SAW**. Base accuracy has been increased from 31 to 41.

**[Attacking](Attack.md)**

- **The Engine:** [The Basics](Attack.md) · [Battle Stats](Battle%20Stats.md) · [Distraction](Distraction.md) · [Weapon Stats](Weapon%20Stat.md) · [Weapon Bonus](Weapon%20Bonus.md) · [Elo](Elo.md)
- **Equipment:** [Weapon](../items/overviews/Weapon.md) · [Armor](../items/overviews/Armor.md) · [Loadout](Loadout.md)
- **Results:** [Leave](Leave.md) · [Mug](Mug.md) · [Hospitalize](Hospitalize.md) · [Arrest](Arrest.md)
