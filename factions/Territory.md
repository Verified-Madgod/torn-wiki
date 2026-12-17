---
title: "Territory"
url: "https://wiki.torn.com/wiki/Territory"
last_edited: "15 August 2023, at 17:34"
saved: "2026-12-16"
---

# Territory

A **Territory** is a part of the Torn city map that may be owned and controlled by [Factions](Faction.md). While territories are owned by a faction they provide a small amount of daily respect in addition to any relevant [Racket](Racket.md) proceeds.

## Claiming Territory

To claim a territory, Factions first must make their presence known in the outskirts of the city (sector 7). From there, Factions can claim and assault adjacent blocks.

When the assaulting faction has no territories to start with, it can start only one assault on any sector 7 block. If a sector 7 faction lost all its territories while participating in multiple wars simultaneously, the other wars (assaulting) can still be continued even when they were over the blocks deeper into the map (sector 6 or so).

### Cooldowns

There are multiple cooldowns in place when it comes to claiming a territory, based on your faction's recent activity.

- If you abandon or lose (via war) your "last" or only territory, you must wait 72 hours before starting again and claiming a territory in Sector 7.

- If you lose a war on a particular territory, you may not initiate another assault on this territory until 72 hours have passed since your defeat.

- If you have warred a particular territory at all in the last 90 days, you are subject to an additional cooldown: you may not war this territory within 72 hours of any other war on this territory -- even wars not involving your faction.

## The City Map

The city map becomes a vital part of the territory update. If you click on the city, it will now show you the territories your faction owns as well as other nearby territories. Territories occupied by a faction are shaded with a random predetermined color, while unclaimed territories appear gray. If you want to see the entire territory map, there is a toggle switch below the map to enable this.

To see further details on a territory, clicking on a territory brings up an interface with the following details:

- **Name** - The ID of the territory
- **Sector** - The zone the territory is in
- **Size** - Overall size of the territory.
- **Density** - What exists inside the territory. (e.g. buildings, empty)
- **Slots** - How many player slots the territory has for territory war.
- **Daily respect** - The amount of respect the territory generates per day if held by a faction.

If the territory is currently being assaulted, the interface will also display basic war information, like how many people are participating and how close it is to victory.

In your faction there is also a new tab called Territory you can click on, this will display a zoomed-in version of the map, with only your faction highlighted and some additional information at the side. Faction news regarding your territories should also be listed there.

## Territory Warfare

When a territory is assaulted, a wall will appear, the size of which depends on the type of territory (between 5 and 30). This wall will automatically populate with the strongest available defenders from the defending faction.

To knock people off of the wall, you must remove them by forcing them from the 'Okay' status (i.e. hospital or jail). If you are not initially on the wall when you knock someone off via combat, you automatically replace the opponent. If you are on the wall when you knock someone off via combat, you reserve the spot for your faction members for 60 seconds (the opposing faction can't jump back onto the spot). Anyone can see a faction's wall, but outside interference leaves emptied slots reserved to the victim faction for 60 seconds.

If a spot is empty you can also join that at a cost of 5 energy.

Every second a user spends on the wall provides a score of 1 for their faction - for the assaulting faction, this will go towards a goal of 50,000 \* wall slots (between 250,000 and 1,500,000), for defenders this will reduce the overall score back towards 0. If the score goal is not obtained by the assaulting team within 72 hours the territory assault will fail.[^1]

To forcibly end an assault, peace treaties can be used to settle the assault as a truce, this is done through a trade conducted between members of each faction with territory permissions.

You must have at least 10 members to assault or claim territory, and room in your faction upgrades to do so. Multiple different territories can be under your assault.

After losing or abandoning your final territory, a cooldown of 72 hours is imposed before claiming a new territory again.[^2]

## Control

Factions can control a certain amount of territories based on their faction upgrades (up to 17). While the territory is under a faction's control, they gain a small amount of daily respect, depending on the territory stats.

If the territory is a Territory Racket, it also supplies a daily resource to the faction (with its daily respect). Rackets spawn at Level 1 and will occasionally level up or down between Level 1 and Level 5 (maximum). If a Racket de-levels below Level 1 it will despawn from the map.

*Main article: [Racket](Racket.md)*

## Trivia

- Territory wars have a max duration of three days
- The fastest time you can claim victory on a territory is 14 hours.

## Patch History

Released in **Patch list #2**

**[Patch list #183 : 09/03/21](https://www.torn.com/forums.php#/p=threads&t=16215427)**

- Added clear red warning when a faction is about to abandon its final territory.
- Added 72 hour cooldown to claim or war territory again after abandoning or losing final one.

**[Patch list #177 : 26/01/21](https://www.torn.com/forums.php#/p=threads&t=16208226)**

- Added display of territory wall slot timer for the faction able to take it.
- Changed 'Full Territory View' on the City Map to default to off instead of on.

**[Patch list #151 : 21/07/20](https://www.torn.com/forums.php#/p=threads&t=16175570)**

- Added 5 energy usage for joining an empty slot on a territory wall.

**[Patch list #143 : 26/05/20](https://www.torn.com/forums.php#/p=threads&t=16164559)**

- Added Faction & Territory search tool to the City Map.

**[Patch list #138 : 21/04/20](https://www.torn.com/forums.php#/p=threads&t=16156228)**

- Changed contested territories so they will not split the territorial integrity of a faction.

**[Patch list #137 : 14/04/20](https://www.torn.com/forums.php#/p=threads&t=16154628)**

- Implemented new territory connections algorithm for better quality automated links.

**[Patch list #135 : 31/03/20](https://www.torn.com/forums.php#/p=threads&t=16151681)**

- Added visible territory connections when blocks are selected on the City Map.

**[Patch list #131 : 03/03/20](https://www.torn.com/forums.php#/p=threads&t=16147123)**

- Changed visibility of rackets on the city map to only show if the territory is also shown / loaded.

**[Patch list #122 : 17/12/19](https://www.torn.com/forums.php#/p=threads&t=16134350)**

- Added territory cooldown data to the territory tooltip on the City Map

**[Patch list #121 : 10/12/19](https://www.torn.com/forums.php#/p=threads&t=16133108)**

- Removed an old territory war cooldown (7 days) when claiming an available territory

**[Patch list #119 : 26/11/19](https://www.torn.com/forums.php#/p=threads&t=16130693)**

- Added system to prevent members from joining a territory wall if they joined the faction after the war started
- [API] Added raid and territory war information to 'faction' > 'basic' selection

**[Patch list #111 : 17/09/19](https://www.torn.com/forums.php#/p=threads&t=16118773)**

- Added exceptions to the bounty block for new players - if they are in a raid / on a territory war wall

**[Patch list #110 : 10/09/19](https://www.torn.com/forums.php#/p=threads&t=16117393)**

- Added territories count & link to see them on the map to faction profiles
- Changed full map mode to become enabled when attempting to use the territory tools on the city map

**[Patch list #109 : 03/09/19](https://www.torn.com/forums.php#/p=threads&t=16115783)**

- Released [Territory Rackets](Racket.md)

**[Patch list #84 : 05/03/19](https://www.torn.com/forums.php#/p=threads&t=16086852)**

- Changed territory wall removal to be upon receiving hospital time rather than defeat before selection option

**[Patch list #78 : 22/01/19](https://www.torn.com/forums.php#/p=threads&t=16079070)**

- Changed territory war cooldown system to prevent 'deadlocks' [new system](https://i.gyazo.com/b2d43d0f71b15c33043e79e165cdccd8.png)

**[Patch list #71 : 27/11/18](https://www.torn.com/forums.php#/p=threads&t=16070666)**

- [API] Added territorynews, chainnews and crimenews selections to faction category

**[Patch list #48 : 19/06/18](https://www.torn.com/forums.php#/p=threads&t=16049187)**

- Added territory war 'assaulting / defending' icon

**[Patch list #39 : 03/04/18](https://www.torn.com/forums.php#/p=threads&t=16039327)**

- Added ability to join territorial war from faction profile page

**[Attacking respect & Chaining 2.0 released](https://www.torn.com/forums.php#/p=threads&t=16024259)**

- War attacks: Any war-related attack (such as removing a target during a territorial war) will yield a x2 bonus.

**[Patch list #3 : 04/07/17](https://www.torn.com/forums.php#/p=threads&t=16011770)**

- Added territorial war arrow animation to the wall

**[Patch list #2 : 27/06/17](https://www.torn.com/forums.php#/p=threads&t=16011154)**

- Released changes to territory warring system:
  - No more energy cost simply for joining a wall.
  - The two individual faction walls have been merged into a single one, fought over by both factions.
  - All slots on the single wall are open to either faction involved.
  - Successful attacks on opponents that are on the wall result in you replacing them.
  - Removing opponents from the wall while you're on it will reserve that slot for your faction for 60 seconds.
  - Outsider attacks result in a short slot cooldown of 60s, during which it can be reclaimed by faction.
  - Territory wall view is now available to outside spectators again.
  - The amount of available wall slots varies depending on territory size, between 5 and 30.
  - Score requirement for winning depends on the number of slots (50,000 per slot).
  - At the beginning of a war, the strongest available defenders will be auto-joined.
  - Users on the wall now have their points gained during that session displayed.
  - Users on the wall now have their icons displayed (on desktop).
  - Slots now have a set order which doesn't change.

**[Territories Beta - War mechanic changes](https://www.torn.com/forums.php#/p=threads&t=15985935)**

- 'tug of war' style

**[Territories Beta - Challenge](https://www.torn.com/forums.php#/p=threads&t=15981005)**

- Conceding was disabled during the beta, due to an easy form of abuse, so once you're in a fight for territory there is no way to back out!

**[Territorial Warfare & Upgrade trees - Details](https://www.torn.com/forums.php#/p=threads&t=15967555)**

- Details of the territory war to come

**[Territory - Open beta](https://www.torn.com/forums.php#/p=threads&t=15960675)**

- Limited mechanics, primarily testing the map itself and the activity levels to follow

## References

[^1]: Chedburn, [Territory warfare changes](https://www.torn.com/forums.php#/p=threads&t=16011156) (27/06/17).

[^2]: Chedburn, [Patch list #183](https://www.torn.com/forums.php#/p=threads&t=16215427) (09/03/21).

Part of a series on [Factions](Faction.md)

|  |  |
|---|---|
| **Respect** | [Chaining](Chain.md) · [Organized Crimes](../crimes/Organized%20Crime.md) |
| **Warring** | Territory · [Rackets](Racket.md) · [Raiding](https://wiki.torn.com/wiki/Raid) · [Ranked Warring](Ranked%20War.md) · [Outside Hits](../combat/Outside%20Hit.md) |
| **Management** | [Upgrades](Faction.md) · [Recruit Status](../player/Recruit%20Status.md) |
