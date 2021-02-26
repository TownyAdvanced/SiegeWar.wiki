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
  - Wait for a `Battle Session` to start:  Battle sessions usually start at the same time every hour, and last 50 minutes.
  - Start a Siege:   Place a coloured banner next to an enemy town. This is the `Siege Banner`.
  - Start a `Battle`: Travel to a siege and move close to the siege banner, a battle will start. 
  - Score `Battle Points` - `Banner Control`:   As an attacker or defender, occupy the wilderness area close to the siege-banner for 10 minutes, thus gaining banner control, which provides small but constant battle point increases every few seconds.
  - Score `Battle Points` - Kill:  As an attacker or defender, score high battle points by killing enemy players in a wide radius around the the siege banner.
  - Win Battle: Whoever has the highest battle points score at the end of a Battle Session, wins their respective battle. Their battle points are then transformed into "siege points". Battle points then reset to 0.
  - Win Siege:   When the siege-victory-timer hits 0, the side with the best siege-points total wins.
  - Plunder Town:   If the attacker has won, they may place a chest outside the the town. This will plunder the town of X gold, and transfer the loot to the victorious nation.
  - Capture Town:   If the attacker has won, they may place a second coloured banner outside  the town. This will capture the town, and forcibly add it to the victorious nation (which it cannot leave for a few days).
