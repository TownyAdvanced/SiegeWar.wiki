* [Siege War Download](https://github.com/TownyAdvanced/SiegeWar/releases)
* [Siege War Installation Guide](https://github.com/TownyAdvanced/SiegeWar/wiki/Siege-War-Installation)
* [Siege War User Guide](https://github.com/TownyAdvanced/SiegeWar/wiki/Siege-War-User-Guide)
* [Siege War FAQ](https://github.com/TownyAdvanced/SiegeWar/wiki/Siege-War-FAQ)

**INTRODUCTION**
--------------
- Siege War is a minimally destructive, war-on-demand system, focusing on geo-politics.
- Siege War allows attacks known as "Sieges"
  - There are 4 siege types:
    - Conquest - _Nation attacks unoccupied town._
    - Liberation - _Nation attacks occupied town, to free town from occupation._
    - Revolt - _Town revolts against its occupier, to free town from occupation._
    - Suppression - _Nation attacks a town it occupies, to suppress rebel activity in the town._
- Siege War is completely non-destructive to towns & nations (unless the server deliberately changes settings):
  - Towny perm protections do not change (with the exception of PVP being forced on during a siege).
  - Towns do not get destroyed.
  - Nations do not get destroyed.
- Siege War can, optionally, be configured to be more destructive by:
  - Enabling the native Siege War integration with the [Cannons](https://www.spigotmc.org/resources/cannons.56764/) plugin. This integration enables fun exchanges of high-calibre gunfire between siege opponents, while ensuring that town residents still remain fully in control of when in-town explosions are allowed.
  - Disabling the Bankruptcy feature. This will cause towns which cannot afford their plunder costs to fall into a Ruined state, where town structures can be destroyed and items stolen from chests.
- Siege War also comes with a 'Peacefulness' mechanic for towns and nations which want to live in peace. This feature allows towns (even all towns in a nation) to become immune to siege attacks. In return, such towns will be automatically peacefully occupied in some scenarios, and town residents will experience "war sickness" if they approach siege zones.
- Siege War facilitates on-demand attacks, but also gives defending players enough time to respond effectively (particularly casual and cross-timezone players). Thus, unless the defender surrenders or the attacker abandons, sieges last a moderate duration, typically 3 days.

***CORE MECHANICS***
- Wait for a new Battle Session to start: A new battle sessions starts a few times each day (server decides the exact times). Each one lasts 50 minutes.
- Start a Siege: Place a coloured banner next to an enemy town. This is called the Siege Banner.
- Start a Battle: Move close to the Siege Banner. A Battle will start.
- Get Banner Control: Stand in the wilderness area close to the Siege Banner for 7 minutes. This will give you Banner Control, which provides a small number of Battle Points every few seconds.
- Kill Enemy: Kill enemy players in a wide radius around the the Siege Banner. Each kill will give you a large number of Battle Points.
- Win Battle: When the current Battle Session ends, the team with the most Battle Points wins the Battle. The winner's Battle Points are then applied to the Siege Balance (added for attacker wins; subtracted for defender wins).
- Win Siege: When the Siege Victory Timer hits 0, if the Siege Balance is positive, the attacker wins the siege; if the Siege Balance is zero or negative, the defender wins the siege.
- Plunder Town: This action is possible after victory in some siege types. As a king/general, place a chest outside the the defeated town. This will plunder the town of X gold, and distribute the loot among the victorious attackers.
- Invade Town: This action is possible after victory in some siege types. As a king/general, place a second coloured banner outside the defeated town. This will invade the town, and set the nation as its occupier.