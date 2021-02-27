* [Siege War Download](https://github.com/TownyAdvanced/SiegeWar/releases)
* [Siege War Installation Guide](https://github.com/TownyAdvanced/SiegeWar/wiki/Siege-War-Installation)
* [Siege War User Guide](https://github.com/TownyAdvanced/SiegeWar/wiki/Siege-War-User-Guide)
* [Siege War FAQ](https://github.com/TownyAdvanced/SiegeWar/wiki/Siege-War-FAQ)

**INTRODUCTION**
--------------
- Siege War is a minimally destructive, war-on-demand system, focusing on geo-politics.
- Siege War facilitates attacks on towns (whether in-nation or not-in-nation) by nations. These attacks are known as 'Sieges', and are started on demand by player kings/generals.
- Siege War is (by default) completely non-destructive to towns:
  - If a town is captured after being defeated in a siege, it will be captured in its entirety, leaving the mayor in place, with no changes to plot perms. The victorious nation is cast as an 'occupying power'. 
  - If a town is plundered after being defeated in a siege, it will lose some money, but even if it runs out of money it will not be destroyed, but rather set to a 'bankrupt' state, where the town cannot recruit, claim, or build until the debt is repaid.
  - Optionally, Siege War can be configured to be more destructive by:
    - Enabling the native Siege War integration with the [Cannons](https://www.spigotmc.org/resources/cannons.56764/) plugin, thus allowing brief (default 3 minute) Cannon Sessions, in which exchanges of high calibre and explosive gun fire between siege opponents can occur.
    - Disabling the Bankruptcy feature, thus causing Bankrupted towns to fall into a Ruined state where town structures can be destroyed and items stolen from chests.
- Siege War also provides a 'Peacefulness' mechanic for towns which want to live in peace. This feature allows a town to become immune to sieges and taxes, in return for giving up some control over its national destiny, and causing its residents to experience War Allergy if they approach a Siege Zone.
- Siege War facilitates on-demand attacks, but also gives defending players enough time to respond effectively (particularly 'casual' and 'cross-timezone' players). Thus, unless the defender surrenders or the attacker abandons, sieges last a moderate duration (typically 3 days).

***CORE MECHANICS***
- Wait for a Battle Session to start: Battle sessions usually start at the same time every hour, and last 50 minutes.
- Start a Siege: Place a coloured standing banner next to an enemy town. This is called the Siege Banner.
- Start a Battle: Move close to the Siege Banner. A Battle will start.
- Gain Battle Points - Get Banner Control: As an attacker or defender, occupy the wilderness area close to the Siege Banner for 10 minutes. This will give you Banner Control, which provides small but constant Battle Point gains every few seconds.
- Gain Battle Points - Kill Enemy: As an attacker or defender, kill enemy players in a wide radius around the the Siege Banner. Each kill will give you a large battle point gain.
- Win Battle: When the current Battle Session ends, the team with the most Battle Points wins the Battle. Their Battle Points are then applied to the Siege Balance (Added for attacker wins, deducted for defender wins).
- Win Siege: When the Siege Victory Timer hits 0, if the Siege Balance is positive, the attacker wins the siege; if the Siege Balance is negative, the defender wins the siege.
- Plunder Town: If the attacker has won the siege, they may place a chest outside the the town. This will plunder the town of X gold, and transfer the loot to the victorious attacking team (both nation bank and soldiers receive some of the plunder).
- Capture Town: If the attacker has won the siege, they may place a second coloured banner outside the town. This will capture the town, and forcibly add it to the victorious nation (which it cannot leave for a few days).