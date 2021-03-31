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
- Siege War, out-of-the-box, is completely non-destructive to towns & nations. 
  - Full list of effects:
    - Mid-Siege Restrictions:
      - PVP is enabled in the town.
      - The town cannot recruit or claim.
      - Only residents can spawn into the town.
    - Post-Siege Invasion:
      - Allowed once if a nation has defeated the town.
      - The town will **not** be moved from its home nation. 
      - Invasion puts the town into an occupied state.  
      - Occupation effects:
        - The occupying nation now uses the town to calculate its bonus plots.
        - The `/n list` now counts the town as belonging to the occupying nation.
        - The Towny-Dynmap now displays the town with the occupying nation's colours.
        - If the town is a guardian town, it is counted as belonging to the occupying nation.
    - Post-Siege Plunder:
      - Allowed once if a nation has defeated the town.
      - The plundering nation will steal this money from the town bank. 
      - However, even if the town runs out of money it will not be destroyed, but rather set to a 'bankrupt' state, where the town cannot recruit, claim, or build until the debt is repaid.
- Optionally, Siege War can be configured to be more destructive by:
  - Enabling the native Siege War integration with the [Cannons](https://www.spigotmc.org/resources/cannons.56764/) plugin. This integration enables fun exchanges of high-calibre gunfire between siege opponents, while ensuring that town residents still remain fully in control of when in-town explosions are allowed.
  - Disabling the Bankruptcy feature. This will cause towns which cannot afford their plunder costs to fall into a Ruined state, where town structures can be destroyed and items stolen from chests.
- Siege War also comes with a 'Peacefulness' mechanic for towns which want to live in peace. This feature allows a town to become immune to sieges and taxes, in return for giving up some control over its nation choice, and causing its residents to experience 'War Allergy' if they approach a Siege Zone.
- Siege War facilitates on-demand attacks, but also gives defending players enough time to respond effectively (particularly casual and cross-timezone players). Thus, unless the defender surrenders or the attacker abandons, sieges last a moderate duration, typically 3 days.

***CORE MECHANICS***
- Wait for a Battle Session to start: Battle sessions usually start at the same time every hour, and last 50 minutes.
- Start a Siege: Place a coloured banner next to an enemy town. This is called the Siege Banner.
- Start a Battle: Move close to the Siege Banner. A Battle will start.
- Get Banner Control: Stand in the wilderness area close to the Siege Banner for 7 minutes. This will give you Banner Control, which provides a small number of Battle Points every few seconds.
- Kill Enemy: Kill enemy players in a wide radius around the the Siege Banner. Each kill will give you a large number of Battle Points.
- Win Battle: When the current Battle Session ends, the team with the most Battle Points wins the Battle. The winner's Battle Points are then applied to the Siege Balance (added for attacker wins; subtracted for defender wins).
- Win Siege: When the Siege Victory Timer hits 0, if the Siege Balance is positive, the attacker wins the siege; if the Siege Balance is zero or negative, the defender wins the siege.
- Plunder Town: Victory in some siege types will allow plunder. As a king/general, place a chest outside the the defeated town. This will plunder the town of X gold, and distribute the loot among the victorious attackers.
- Invade Town: Victory in some siege types will allow invasion. As a king/general, place a second coloured banner outside the defeated town. This will invade the town, and set the nation as its occupier.