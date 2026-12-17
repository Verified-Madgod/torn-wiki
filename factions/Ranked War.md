---
title: "Ranked War"
url: "https://wiki.torn.com/wiki/Ranked_War"
last_edited: "7 December 2026, at 20:11"
saved: "2026-12-16"
---

# Ranked War

Ranked warring is a warring mode in which [Factions](Faction.md) fight one another in a 1v1 setting in order to progress through ranked tiers, and earn rewards.

## Enlisting

The leader, co-leader of a faction, or anyone with the "War Management" permission can enlist their faction into the ranked warring pool via the "Ranked" tab on the faction page.

In order to enlist your faction, you must have at least 10 full members ([Recruits](https://wiki.torn.com/wiki/Recruit) included) [^1] that have been active in the last 24 hours.

**Note:**

- Any recruits may still be hit during the war for your opponents to build their own score, similar to a [Raid](https://wiki.torn.com/wiki/Raid).
- Factions will not be able to participate in Ranked Warring if the strength of their membership roster substantially reduces since the last war they participated in, if their rank is also higher than it's expected to be. [^2]
- Faction members in [Federal Jail](../city/Federal%20Jail.md) are included in the matchmaking size criteria. Faction is kicked out of the matchmaking, if more that 10% of the faction consists of fedded members.[^3]
- Faction members that are Fallen are NOT counted towards your member total.
- Check to lock/unlock your ability to enlist happen once every hour.[^4]

Provided the faction meets the member requirement, it may enlist (and indeed withdraw from) the warring pool at any time.

## Ranked War Templates

*This section is still work in progress.*

Ranked War Templates were [announced in 03/11/26](https://www.torn.com/forums.php#/p=threads&f=1&t=16617641&b=0&a=0). In general, each week (or less frequently) and for that week only, some aspect of that week's Ranked War is adjusted, and for all factions enlisting that week.

The Enlistment Panel will show the Ranked War Template for the coming week once enlistment is finished for the previous week.

### Mechanics

A Template is the rule-set for a given week's Ranked Wars: one War Mode plus any number of Conditions. A War Mode defines what you're chasing (e.g.: the respect target) and how the war ends, so swapping it replaces the whole what-are-you-chasing / how-does-it-end package. A Condition amends the game inside whatever War Mode is running: what a hit is worth, what's allowed, and possibly anything else we think would be exciting. A Condition changes its one thing and everything else behaves exactly as it does today. To start with, every Template will make exactly one change: it'll either swap the War Mode, or apply a single Condition.

### Templates

*This section is still work in progress.*

Current known templates. This section is only updated when new template is known.

- 50% Reduced score requirement
- Day War - If no faction reaches the target within 24 hours, the highest scoring faction wins.
- Frying Pans only - All damage in attacks must be dealt with [Frying Pans](../items/weapons/melee/Frying%20Pan.md) and score requirement is reduced by 50%. Only “qualifying” attacks add to the war score. A qualifying attack is one where the attacker who wins the fight has:
  - Caused at least some damage in that attack; and
  - Made all of their own damaging hits in that attack with a frying pan

[DOT effects](../combat/Damage%20over%20time.md) count as part of the hit that caused them. Non-pan weapons still cause damage. Your normal respect target will be halved. Anything unmentioned is unchanged, but note the above implies that a non-qualifying hit in a chain won’t get the war bonus. Defends continue not to add to the war score.[^5]

## Faction Rating

Every faction has a hidden Faction Rating made of two parts:

- **Stat strength:** Derived from members' battle stats, using a formula similar to the older Hidden Rank number.
- **Performance:** A measure of how a faction actually fights, updated after every ranked war using a system derived from Elo.

## Matchmaking

Once enlisted, a matchmaking algorithm will begin to look for an opponent faction based on a number of parameters:

- Faction Rating (hidden), made up of stat strength and performance
- Faction Size (*Factions will be matched with other factions that are within the following range...*)
  - *Maximum range: round(({members} + 5) \* 1.25)*
  - *Minimum range: round(({members} / 1.25) - 5)*
- Recently Fought (There has to be at least 6 wars since the previous war together.)

All matchmaking will now happen at 12:00 pm TCT on Tuesdays. All ranked wars are now generated at that single point of time each week. Effectively all enlisted factions are put into a single pool together, after which the system will try to pair all of them.

An option has now been added to pick between weekday or weekend wars. Some factions may prefer Weekday wars (Thursday or Friday), while other factions may prefer Weekend wars (Saturday).

This has no effect on matchmaking, but if both paired factions have the same preference, then it would be picked - otherwise, the decision will be made at random.

Once the system knows whether it’s a Weekday or Weekend war, it will then select the specific day at random; Thursday or Friday for Weekday, and Saturday for Weekend. To decide the start time, it then chooses the most active period on average between the members of both paired factions on that particular day in the past.

- **Sacrifice matches**
  - A small number of factions are so much stronger than everyone else in their size bracket that fair matches for them barely exist. Rather than leave them without wars, the system will occasionally give them an opponent they outclass. This is called a sacrifice. - Sacrifices are designed to be rare for any given faction. The stated aim is that a faction is on the receiving end of one less than 5% of the time. - After being sacrificed, a faction gets a long protection period before it can happen again. - There is a cap on how far down the rankings the system will reach to find a sacrifice. So being matched against a much stronger or much weaker faction than expected is not necessarily a bug.
- **Unmatched weeks**
  - Sometimes there is no valid opponent for a faction in a given week. This is a designed outcome, not an error. Unmatched weeks are intended to be rare, and a faction that goes unmatched is placed at the front of the queue in the weeks that follow.

When a war is confirmed all participants will receive an event with details on the start time and opponents. This details will also be available on the Ranked faction tab.

**Notes**:

- Members with extremely high stats have capped 'scores' when considered in match-making. [^6]

- Once an opponent faction has been found, there is no official forfeiting - the war must be completed. Additionally players will be prevented from leaving, joining or being kicked until its completion.

- Recruits are included in the matchmaking process and will be accounted for when the system decides to match two opponents.

## Ranks

Factions now have two seperate ranks which affect matchmaking: a hidden rank and an actual rank.

### Ranks and Divisions

This is the rank which is shown publicly on your faction page.

There are five ranks that a faction can progress through by winning ranked wars. Each rank contains a number of sub-divisions within it. Rank and division are determined by your faction rating position: factions are arranged highest-rated to lowest, and your position in that list decides where you sit.

Division sizes are grouped around a fixed share of the ranked population: roughly 10% Diamond, 15% Platinum, 20% Gold, and 25% Silver, and 30% Bronze. Each rank is split into four divisions.

After every war, the system checks where your new rating places you in the ranks and divisions.

**Ranks**

| Rank |
|---|
| Bronze<br>*4 Divisions* |
| Silver<br>*4 Divisions* |
| Gold<br>*4 Divisions* |
| Platinum<br>*4 Divisions* |
| Diamond<br>*4 Divisions* |

### Entry Requirements

- To reach Diamond rank a faction must have at least 75 members.

### Diamond Ranking

- Any factions in the diamond rank have an additional positioning system, along with the divisions. This position is signified by the number on top of your rank.

|  |
|---|
| [Image: Diamond.png](https://wiki-images.torn.com/e/ea/Diamond.png) |

- This positing is determined by your ability to beat factions with a higher position then yours. When one faction beats another holding a better position, they will steal the loser's position, and the loser's position will then drop by one.

### Rank Decay

If a faction does not compete in a ranked war for around six weeks, they will be unranked outright, with a warning a week beforehand. Re-enlisting will cause the faction to be re-assigned a rank at matchmaking time.

A warning is provided a week before a faction is unranked.

**Note:**

- Your faction will not decay in rank if it remains enlisted in the pool.[^7]

## The War

Ranked wars are a "Tug of War" style fight, where each team attacks the members of their opponent to gain "score", with the ultimate goal of crossing a target *net* score first.

[Image: Wik rw upldtoTor.png](https://wiki-images.torn.com/b/bb/Wik_rw_upldtoTor.png)

**Note:**

- Any active chain will be forced into cooldown 5 seconds before the start of a ranked war. [^8]
- [Early Discharge](https://wiki.torn.com/wiki/Early_Discharge) will be immediately available at the start of Ranked Wars for all incoming outside hits. [^9]
- During a war, members of either faction will have 60-seconds of protection from outside hitters from the moment the faction member leaves the hospital or jail.

### Gaining Score

Score is gained by attacking members of the opponent faction - it is equal to the respect earned with each hit. This means that mugging will provide 75% of the score that leaving or hospitalizing would, and [chain bonus](Chain.md#how-to-chain) hits will generate large amounts of score.

### Target Score

The net target score to achieve will be based on the rank and member counts of the factions competing. [^10]

If this target is not met within 24 hours, it will decrease by 1% of the original value per hour (such that it decreases by the same value every hour). The maximum theoretical duration of a ranked war will be 123 hours. [^11]

### Forfeit

There is typically no way to forfeit a ranked war.

Under normal circumstances, a ranked war only ends when:

- The target score is met by one faction

or

- One of the participating factions is destroyed

If a faction loses 20% or more of their membership to federal jailings, the opposing faction may submit a bug report. The admins will resolve the issue manually by causing the faction to forfeit the war.

## Rewards

Participants in a ranked war will receive bonus respect and [Caches](../items/overviews/Cache.md) containing special weapons and armor. Several factors can increase the rewards that are bestowed:

### Rank and Division

Each faction's current rank and division will affect rewards, with higher ranks providing greater rewards, and each divisional promotion within a rank enhancing them further.[^12]

### War Outcome

Winning the war will apply a 2x factor to rewards, while losing the war will apply a x1 factor instead.[^13]

### Member Count

The number of full members across each faction will affect rewards further, with every additional member beyond the minimum 10 required for ranked war enlistment increasing rewards by 1%.[^13]

The reward factor can be defined by the following equation:

```text
F = 1 + ((M - 10) / 100)
```

Where M is the number of active faction members and F is the factor applied to rewards.

### Participation

Greater participation, win or lose, will provide greater rewards on a scale of 0x-3x. [^12]

### Random Variance

Rewards will be further increased or decreased by a random variance factor ranging from +10% to -10%.[^13]

## Historical Notes

Previous to a March 2024 update, factions had two additional reward boosting factors:

- An underdog win (i.e. the faction favored to lose) will boost the rewards generated.
- A win after a loss streak will provide greater rewards.

Additionally significant lack of participation used to incur the penalty of an additional division loss for the losing faction.

Diamond rank used to have 7 divisions, but was reduced to 4 in March 2024

For a short period of time factions would automatically reenlist upon completion of ranked war, however due to player pushback this feature was removed.[^14]

Prior to the August 2026 Ranked Warring update, all enlisted factions were assigned a Hidden Rank that, if higher, overrode their Actual Rank. Hidden Ranks were solely based on a faction's average stat-score value of the top 80% of its members. An algorithm determined a faction's Hidden Rank based on their member's average statscore: the very top factions with a stat score of over 200,000 received the highest possible Hidden Rank of Platinum III. Factions were then bracketed below this in increments of 1.3x, meaning that factions with a stat score of between 153,846 and 200,000 were assigned to Platinum II, 118,343 to 153,846 were assigned to Platinum I, and so on and so forth.

Released in **Patch list #221**

**[Patch list #386 : 20/05/2025](https://www.torn.com/forums.php#/p=threads&t=16471967)**

- Removed point rewards from ranked wars and increased caches after announcement in last week's patch notes

**[Patch list #346 : 09/07/2024](https://www.torn.com/forums.php#/p=threads&t=16409326)**

- Disabled auto enlistment after finishing a ranked war

**[Patch list #332 : 02/04/2024](https://www.torn.com/forums.php#/p=threads&t=16391504)**

- Released previously announced Ranked Warring meta shakeup '24 updates & changes

**[Patch list #281 : 21/03/23](https://www.torn.com/forums.php#/p=threads&t=16324003)**

- Changed ranked wars to not reward any points to factions that don't have the Point Storage upgrade

**[Patch list #275 : 07/02/23](https://www.torn.com/forums.php#/p=threads&t=16317758)**

- Changed Ranked War boxes to link to the war report after completion instead of opening up the dropdown

**[Patch list #274 : 31/01/23](https://www.torn.com/forums.php#/p=threads&t=16316723)**

- Changed Ranked War enlistment criteria to exclude factions that have 20% or more members in federal jail

**[Patch list #273 : 24/01/23](https://www.torn.com/forums.php#/p=threads&t=16315679)**

- Changed Ranked Warring rank decay to happen every two weeks after the ten week period without enlistment
  - Was originally a decay after every 10 weeks.

**[Patch list #272 : 17/01/23](https://www.torn.com/forums.php#/p=threads&t=16314698)**

- Factions who've stopped participating in ranked warring will soon start losing a division every 2 weeks after an initial resting period of 10 weeks, instead of simply one division every 10 weeks. Remaining enlisted in matchmaking prevents this decay, and warnings are continuously provided a week before any division is lost.
- Changed historical Ranked War reports to be migrated to long-term storage after one-month

**[Patch list #257 : 20/09/22](https://www.torn.com/forums.php#/p=threads&t=16296666)**

- Added persistent roster strength matchmaking requirement for Ranked Warring to begin from 27th September
  - After listening to feedback from the community, we've implemented a system to prevent factions from continuing their participation in Ranked Warring if the strength of their membership roster substantially reduces since the last war they participated in, if their rank is also higher than it's expected to be. This rule will come into effect on wars finished during or after the matchmaking cycle starting September 27th, and shouldn't ever have any effect on established factions.

**[Patch list #255 : 06/09/22](https://www.torn.com/forums.php#/p=threads&t=16294354)**

- Added Ranked Warring enlistment restrictions to factions who have too many members inactive while abroad

**[Patch list #252 : 16/08/22](https://www.torn.com/forums.php#/p=threads&t=16290962)**

- Fixed Ranked Warring rank decay timer to reset upon matchmaking participation even if no war is scheduled

**[Matchmaking revisions for Ranked Warring](https://www.torn.com/forums.php#/p=threads&t=16271970)**

**[Patch list #227 : 01/02/22](https://www.torn.com/forums.php#/p=threads&t=16261502)**

- Added Roster Locking during Ranked Wars to prevent members from joining, leaving or being kicked

**[Patch list #221 : 07/12/21](https://www.torn.com/forums.php#/p=threads&t=16253273)**

- Released Ranked Warring
- Released Advanced Weapons & Armor

## References

[^1]: Chedburn, [Patch list #264](https://www.torn.com/forums.php#/p=threads&t=16304699) (08/11/22)

[^2]: Chedburn, [Patch list #257](https://www.torn.com/forums.php#/p=threads&t=16296666) (20/09/22)

[^3]: Cloudjumper: [Matchmaking size](https://www.torn.com/forums.php#/p=threads&t=16548947&to=27137916) (23/03/26)

[^4]: Cloudjimper: [Ability to enlist](https://www.torn.com/forums.php#/p=threads&t=16543689&to=27069969) (05/03/26)

[^5]: TestPedroDev 07/12/26 {{f|16626631|Frying Pan template details|28290052}}

[^6]: Chedburn, [Ranked Warring Request; Open Letter to Ched](https://www.torn.com/forums.php#/p=threads&t=16259528&to=22118960&start=560) (20/01/22)

[^7]: bogie, [No match found - Rank decay?](https://www.torn.com/forums.php#/p=threads&t=16288742&to=22675309) (02/08/22)

[^8]: bogie, [War hit not counting as war hit in Ranked War Logs](https://www.torn.com/forums.php#/p=threads&t=16258444&to=22099521) (13/01/22)

[^9]: Chedburn, [Ranked Warring meta shakeup '24](https://www.torn.com/forums.php#/p=threads&t=16390024) (26/03/24)

[^10]: Chedburn, [\[Ranked Warring Beta\] NS2 vs DA](https://www.torn.com/forums.php#/p=threads&t=16248634&to=21919347) (03/11/21)

[^11]: Chedburn, [Ranked warring beta - Phases #3, #4, #5 and #6](https://www.torn.com/forums.php#/p=threads&t=16250469&to=21947051) (15/11/21)

[^12]: Chedburn, [Ranked Warring meta shakeup '24](https://www.torn.com/forums.php#/p=threads&t=16390024) (26/03/24)

[^13]: Chedburn, [RW payouts](https://www.torn.com/forums.php#/p=threads&t=16393423&to=24656234) (17/04/24 )

[^14]: Chedburn, [Change default RW status to Enlist](https://www.torn.com/forums.php#/p=threads&t=16385049&to=24907258) (03/07/24)

Part of a series on [Factions](Faction.md)

|  |  |
|---|---|
| **Respect** | [Chaining](Chain.md) · [Organized Crimes](../crimes/Organized%20Crime.md) |
| **Warring** | [Territory](Territory.md) · [Rackets](Racket.md) · [Raiding](https://wiki.torn.com/wiki/Raid) · Ranked Warring · [Outside Hits](../combat/Outside%20Hit.md) |
| **Management** | [Upgrades](Faction.md) · [Recruit Status](../player/Recruit%20Status.md) |
