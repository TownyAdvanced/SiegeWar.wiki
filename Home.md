* [Siege War Download](https://github.com/TownyAdvanced/SiegeWar/releases)
* [Siege War Installation Guide](https://github.com/TownyAdvanced/SiegeWar/wiki/Siege-War-Installation)
* [Siege War User Guide](https://github.com/TownyAdvanced/SiegeWar/wiki/Siege-War-User-Guide)
* [Siege War FAQ](https://github.com/TownyAdvanced/SiegeWar/wiki/Siege-War-FAQ)

**INTRODUCTION**
--------------
- Siege War is a minimally destructive, war-on-demand system, focusing on geo-politics.
- Siege War facilitates attacks on towns (whether in-nation or not-in-nation) by nations. These attacks are known as 'sieges', and are started on demand by player kings/generals.
- Siege War is (by default) completely non-destructive to towns:
  - If a town is captured after being defeated in a siege, it will be captured in its entirety, leaving the mayor in place, with no changes to plot perms. The victorious nation is cast as an 'occupying power'. 
  - If a town is plundered after being defeated in a siege, it will lose some money, but even if it runs out of money it will not be destroyed, but rather set to a 'bankrupt' state, where the town cannot recruit, claim, or build until the debt is repaid.
  - Optionally, SiegeWar can be configured to be more destructive by:
    - Enabling the native SiegeWar integration with the [Cannons](https://www.spigotmc.org/resources/cannons.56764/) plugin, thus allowing brief (default 3 minute) "Cannon Sessions", in which exchanges of high calibre and explosive gun fire between siege opponents can occur.
    - Disabling the bankruptcy feature, thus causing bankrupted towns to fall into a ruined state where town structures can be destroyed and items stolen from chests.
- Siege War also provides a 'Peacefulness' mechanic for towns which want to live in peace. This feature allows a town to become immune to sieges and taxes, in return for giving up some control over its national destiny, and causing its residents to experience 'war allergy' if they approach a siege zone.
- Siege War facilitates on-demand attacks, but also gives defending players enough time to respond effectively (particularly 'casual' and 'cross-timezone' players). Thus, unless the defender surrenders or the attacker abandons, sieges last a moderate duration (typically 3 days).

**MECHANICS**

- The core mechanics of SiegeWar are quite straightforward:
  - Start a Siege:   Place a coloured banner next to an enemy town.
  - Score Siege Points - Banner Control:   As an attacker or defender, occupy the wilderness area close to the siege-banner for 10 minutes, thus gaining 'banner control', which provides small but constant point increases every few seconds.
  - Score Siege Points - Kill:  As an attacker or defender, score high siege points by killing enemy players in a wide radius around the the siege banner.
  - Win Siege:   When the siege-victory-timer hits 0, the side with the best siege-points total wins.
  - Plunder Town:   If the attacker has won, they may place a chest outside the the town. This will 'plunder' the town of X gold, and transfer the loot to the victorious nation.
  - Capture Town:   If the attacker has won, they may place a second coloured banner outside  the town. This will capture the town, and forcibly add it to the victorious nation (which it cannot leave for a few days).

**EXAMPLE OF A SIEGE**
> | For ages, the nation of the Stone Dwarves has eyed with greed the fertile lands of the Elven Woodland realm, across the river.
> <br> | A new king, Skullsplitter101, has recently ascended to the Granite throne, and now in the great hall he steels his troops for war.
> <br> | With banners ready, and diamond swords sharp, 10 dwarves emerge from their capital and march across the river, stopping at the cut stone walls of the town of Woodlandia.
> <br> 00:00:00 | With one swift action, the dwarvish king takes out a banner, and plants it outside the walls. A global message goes out - A siege has begun!.
> <br> 00:00:05 | BATTLE!!! After just 5 minutes preparation time, the brave citizens of Woodlandia  rush into action. 3 online players in the town charge out to attack the dwarves. They fight bravely but are cut down.
> <br> The elves fall back and regroup.
> <br> 00:00:30 | The dwarves, having gained banner control and with many soldiers now on the banner control list, feel that this will be a walkover. They appoint one player as a sentry, who occasionally checks the siege zone for danger, while the other dwarves go back to mining, building, and trading.
> <br> 00:02:00 | The elves have finally organized a group of 5 players to repel the dwarves, and march to the siege zone. They find it unoccupied and secure the area.
> <br> 00:03:00 | The dvarvish sentry returns, discovers the enemy, and raises the alarm. 6 dwarves march to the siege zone.
> <br> 00:04:00 | CLOSE BATTLE!!!. A furious battle results in many casualties, and the elves are driven off. Both sides retire for the day.
> <br> 00:05:00 to 00:23:00 | Some casual players come and go, with many minor skirmishes at the siegezone. Generally the dwarves hold.
> <br> 01:00:00 |  This is a day for diplomacy, with elvish envoys sent far and wide for reinforcements.
> <br> Eventually the Kingdom of Necromancers answer the call and agrees to come.
> <br> 02:03:00 | EASY BATTLE!!! Finally the elves are ready to strike back. The elves and necromancers group up and at the command from the elvish king, 8 players charge into the siege zone. 3 dwarves are butchered like hogs and the alliance secures the area.
> <br> 02:21:00 | DECISIVE BATTLE!!! The dwarvish counterrattack comes in force, but it is too late. The elves and necromancers have overcome the previous points difference, hold firm, and are victorious!.
> <br> 03:00:00 |  As secretly agreed previously, the elves then accept a handful of rings from the necromancers...but that's a different story....
