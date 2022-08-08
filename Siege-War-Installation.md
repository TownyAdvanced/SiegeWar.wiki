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
6. Make ***optional*** permission changes:
   - Using permissions plugin, add these for server staff:
   ```
   - siegewar.immune.to.war.nausea
   - towny.admin.spawn
   ```
7. Run `/ta reload all`.
8. Run `/swa reload all`.
9. Install Supporting Plugins:
   - [*TownyCombat*](https://github.com/TownyAdvanced/TownyCombat)
     - Essential Supporting Plugin
     - Keep the following features enabled:
       - Keep Inventory with degrade (***Critical to prevent nations snowballing on stolen kits***)
       - Anti-block glitching (***Critical for reliable wall defences***)
       - Horse teleporting (***Critical for cavalry usage***)
   - [*Dynmap*](https://www.spigotmc.org/resources/dynmap.274/)
     - Essential Supporting Plugin
     - Little :fire: icons appear on the map, at the position of each Siege Banner. 
     - Whenever a battle is active, the respective fire icon gets replaced with a little :crossed_swords: icon.
   - [*Dynmap-Towny*](https://github.com/TownyAdvanced/Dynmap-Towny/releases)
     - Essential Supporting Plugin
     - The map-colour of towns changes to the colour of the occupying nation.
     - The occupying nation is shown on the town info popup. To enable this feature, add the following text to the 'infowindow' section of your *Dynmap-Towny* config file:
       ```
       <br/><span style="font-weight:bold;">Occupier&colon; %occupier%</span>
       ```
   - [*TownyResources*](https://github.com/TownyAdvanced/TownyResources)
     - Important Supporting Plugin
     - Although the main driver of healthy war goals is the Global Domination Awards, *TownyResources* can also help in this regard.
     - It does so by giving every town a set of automatically-generated resources, 50% of which are received by the owner/occupier nation as tax/tribute.
    