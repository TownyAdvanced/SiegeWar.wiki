## Installation Steps
1. Ensure your server has: 
  - *Towny 0.98.0.0* or newer if you are installing the release version.
  - *Towny 0.98.3.4* or newer if you are installing the pre-release.
2. Download the *SiegeWar* plugin jar file from [here](https://github.com/TownyAdvanced/SiegeWar/releases), and drop it into your server plugins folder.
3. Restart your server.
4. Run `/swa install`. 
   - This command will setup *Towny* with the required/recommended configs & perms. 
5. Visit each world you want Sieges to be allowed in, and use the `/tw toggle warallowed on` command. 
   - In worlds where you want sieging disabled, run `/two toggle warallowed off`.
6. Run `/ta reload all`.
7. Run `/swa reload all`.
8. Make ***optional*** permission changes:
   - Using permissions plugin, add these for server staff:
   ```
   - siegewar.immune.to.war.nausea
   - towny.admin.spawn
   ```
9. Install ***optional*** supporting plugins
   - [*Dynmap*](https://www.spigotmc.org/resources/dynmap.274/)
     - Proves a map of the gameworld.
     - Little :fire: icons appear on the map, at the position of each Siege Banner. 
     - Whenever a battle is active, the respective fire icon gets replaced with a little :crossed_swords: icon.
   - [*Dynmap-Towny*](https://github.com/TownyAdvanced/Dynmap-Towny/releases)
     - Shows towns on the dynmap
   - [*TownyCultures*](https://github.com/TownyAdvanced/TownyCultures/releases)
     - Allows towns to maintain their chosen cultural affiliation, even after being captured. 
   - [*TownyResources*](https://github.com/TownyAdvanced/TownyResources)
     - Generates resources from each town
     - When a town is owned by a nation, whether voluntarily or by capture, that nation gets a cut of the resources.
   - [*TownyCombat*](https://github.com/TownyAdvanced/TownyCombat)
     - Adds some nice combat features, especially anti-block-glitching and horse-combat-improvements.