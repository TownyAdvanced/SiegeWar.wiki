1. Ensure your server has *Towny* 0.98.0.0 or newer. (***0.7.10+***)
2. Download the *SiegeWar* plugin jar file from [here](https://github.com/TownyAdvanced/SiegeWar/releases), and drop it into your server plugins folder.
3. Restart your server.
4. Run `/swa install` (***0.7.8+***). 
   - This command will setup *Towny* with the required/recommended configs & perms. 
5. Visit each world you want Sieges to be allowed in, and use the `/tw toggle warallowed on` command. 
   - Similarly, in world where you want sieging disabled, run `/two toggle warallowed off`.
6. Make ***optional*** permission changes:
   - Using permissions plugin, add these for server staff:
   ```
   - siegewar.immune.to.war.nausea
   - towny.admin.spawn
   ```
   - To restrict sieges by distance-from-nation, it is suggested (*to avoid capitol-switching exploits*), to rearrange nation permissions so that no player has the following:
   ```
   - towny.command.nation.set.capitol
   - towny.command.nation.set.king
   ```    
7. Run `/ta reload all`.
8. Run `/swa reload all`.
9. Install Supporting Plugins:
   - [*TownyCombat*](https://github.com/TownyAdvanced/TownyCombat)
     - This plugin provides essential low level battle/pvp features which SW needs to work properly. Install it.
   - [*Dynmap*](https://www.spigotmc.org/resources/dynmap.274/)
     - Little :fire: icons appear on the map, at the position of each Siege Banner. 
     - Whenever a battle is active, the respective fire icon gets replaced with a little :crossed_swords: icon.
   - [*Dynmap-Towny*](https://github.com/TownyAdvanced/Dynmap-Towny/releases)
     - The map-colour of towns changes to the colour of the occupying nation.
     - The occupying nation is shown on the town info popup. To enable this feature, add the following text to the 'infowindow' section of your *Dynmap-Towny* config file:
       ```
       <br/><span style="font-weight:bold;">Occupier&colon; %occupier%</span>
       ```
   - [*TownyResources*](https://github.com/TownyAdvanced/TownyResources)
     - Although the main driver of healthy war goals is the Global Domination Awards, *TownyResources* can also help in this regard.
     - It does so by giving every town a set of automatically-generated resources, 50% of which are received by the owner/occupier nation as tax/tribute.
    