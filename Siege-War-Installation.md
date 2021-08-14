Index:
- [Installation Steps](#installation-steps)
- [Supporting Plugins](#supporting-plugins)

----
### Installation Steps
#### 1. Ensure your server is running Towny 0.97.1.0 or newer.
#### 2. Make the following changes in your Towny config.yml file:
   - Enable `bankruptcy` ... ensures towns don't get deleted or ruined if they are plundered.
   - Enable `town_ruins` ... ensures mayors cannot escape occupation via the "delete + refound" exploit.
   - Set `town_ruins.min_duration_hours` to 24 hours ... anything very low like 4 hours will not work.
#### 3. Make the following changes in your Towny townyperms.yml file:
   - **Required:**
      -  Use the `/swa installperms` commands to add the required ranks and their permission nodes to your existing Towny townyperms.yml file.
   - ***Optional:***
     - Using your permission plugin, add these for your server staff:
     ```
     - siegewar.immune.to.war.nausea
     - towny.admin.spawn
     ```
     - Using your permission plugin, give this to any player who wishes to be a dedicated battlefield reporter:
     ```
     - siegewar.battlefield.reporter
     ```
     - If you want sieges to be restricted by distance-from-nation, it is suggested (*to avoid capitol-switching exploits*), to rearrange nation permissions so that no player has the following:
     ```
     - towny.command.nation.set.capitol
     - towny.command.nation.set.king
     ```    
     - If you have the [Cannons](https://www.spigotmc.org/resources/cannons.56764/) plugin installed and wish to use the SiegeWar integration, add this to the existing town mayor and sheriff ranks (*and possibly guard rank*): 
     ```
     - siegewar.town.siege.startcannonsession
     ```
#### 4. If you have the [Dynmap](https://www.spigotmc.org/resources/dynmap.274/) plugin installed, make the following changes in the 'configuration.txt' file as follows, to avoid unnecessarily hiding players in safe areas:
     - `hideifshadow` ... comment this out.
     - `hideifundercover` ... comment this out.
     - `hideifsneaking` ... set this to false.
     - `hide-if-invisibility-potion` ... set this to false.
#### 5. If you have the [Dynmap-Towny](https://github.com/TownyAdvanced/Dynmap-Towny/releases) plugin installed:
     - Add the following text to the 'infowindow' section of your Dynmap-Towny config file, to show Town occupation on the dynmap:
       > `<br/><span style="font-weight:bold;">Occupier&colon; %occupier%</span>`
#### 6. Download the SiegeWar plugin jar file from [here](https://github.com/TownyAdvanced/SiegeWar/releases), and drop it into your server plugins folder.
#### 7. Stop your server.
#### 8. Start your server.
#### 9. Review the newly generated SiegeWar config.yml file, and ensure the `worlds` list matches the server worlds where you want the system to be active.
#### 10. If you changed the `worlds` list in the SiegeWar config.yml, run `swa reload`.

### Supporting Plugins
- [Dynmap](https://www.spigotmc.org/resources/dynmap.274/) 
   - If you have the Dynmap plugin installed, SiegeWar will automatically integrate with it, by:
     - Showing little "fire" icons on the map, at the position of each siege banner. 
     - Replacing the fire icons with little "crossed swords" icons, when battles becomes active i.e. when a team starts to get banner control or achieves any kills in the current battle session.
     - If the user hovers over, or clicks, one of the icons, informative siege information will be displayed.
- [Dynmap-Towny](https://github.com/TownyAdvanced/Dynmap-Towny/releases)
   - If you have the TownyDynmap plugin installed (_version 0.85+_), Siegewar will automatically integrate with it, by:
     - Changing the map-colour of towns to be the occupier's nation map colour.
     - Showing the occupier name in the info-window of each town.
- [Cannons](https://www.spigotmc.org/resources/cannons.56764/)
  - If you have the Cannons plugin installed, and the Cannons integration set to enabled in the SiegeWar config.yml, the integration works as follows (`SW 0.4.2+`):
    - Cannons located in a town cannot be fired unless there is a 'Cannon Session' in effect.
    - A Cannon Session starts/refreshes if a town mayor or sheriff (*or other ranks, depending on configuation*) fires a town cannon.
    - While a Cannon Session is in effect, all town cannons can be fired, and all Towny explosion protections for the town are ignored.
    - The cannon session last 3 minutes by default.
- Knockback Nerfing 
  - To prevent extensive trap-warfare, add nerfing of knockback effects, so players cannot be easily knocked into traps.
- Respawn protection 
  - To prevent players being 'spawn killed' during sieges, add some respawn protection (e.g. temporary damage immunity after respawn).
- TNT Nerfing 
  - TNT & TNT Minecarts can unbalance sieges by allowing either side to drop bombs onto the enemy from a great height. 
  - TNT usage can be disabled via the SiegeWar config for siegezone-restricted-blocks.
  - TNT-Minecart usage must be disabled by a different setting or plugin (otherwise they can be constructed within the town and rolled out against attackers).