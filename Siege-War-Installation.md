#### 1. Ensure your server is running *Towny* 0.97.5.0 or newer.
#### 2. Make RECOMMENDED changes in your *Towny* config.yml file:
   - Set `price_town_neutrality` to zero (0) ... because in *SiegeWar* the town state of Peaceful/Neutral is already carefully balanced, with costs & benefits, and is designed to work without any monetary cost.
   - Enable `bankruptcy` ... ensures towns don't get deleted or ruined if they are plundered.
   - Enable `town_ruins` ... ensures mayors cannot escape occupation via the "delete + refound" exploit.
   - Set `town_ruins.min_duration_hours` to 24 hours ... anything very low like 4 hours will not work.
#### 3. Make REQUIRED changes in your Towny townyperms.yml file:
Use the /swa installperms commands to add the required ranks and their permission nodes to your existing Towny townyperms.yml file.

#### 4. Make OPTIONAL changes in your *Towny* townyperms.yml file:
   - Using your permission plugin, add these for your server staff:
   ```
   - siegewar.immune.to.war.nausea
   - towny.admin.spawn
   ```
   - Using your permission plugin, give this perm to any players who you think should have the ability to passively observe sieges without interfering (*suitable for battlefield reporters/streamers/researchers etc.*):
   ```
   - siegewar.battlefield.observer
   ```
   - If you want sieges to be restricted by distance-from-nation, it is suggested (*to avoid capitol-switching exploits*), to rearrange nation permissions so that no player has the following:
   ```
   - towny.command.nation.set.capitol
   - towny.command.nation.set.king
   ```    
#### 5. Download the SiegeWar plugin jar file from [here](https://github.com/TownyAdvanced/SiegeWar/releases), and drop it into your server plugins folder.
#### 6. Restart your server.
#### 7. Visit each world you want Sieges to happen in and use the `/tw toggle warallowed on` command. Use the same command with the `off` command argument to disabled sieging if desired.
#### 8. If you made any changes in SiegeWar config.yml, run `swa reload`.
#### 9. Make REQUIRED changes in your *Towny* townyperms.yml file:
   -  Use the `/swa installperms` commands to add the required ranks and their permission nodes to your existing Towny townyperms.yml file.
#### 10. Install RECOMMENDED supporting plugins:
  - [*TownyResources*](https://github.com/TownyAdvanced/TownyResources)
    - *TownyResources* is an essential supporting plugin for *SiegeWar*, because it provides a non-toxic, strategic reason for players to start wars.
    - It does this by giving every town a set of automatically-generated resources, 50% of which are received by the owner/occupier nation as tax/tribute.
  - Knockback Nerfing 
    - To prevent extensive trap-warfare, it is recommended to find a plugin to nerf knockback effects, so players cannot be easily knocked into traps.
  - Respawn protection 
    - To prevent players being 'spawn killed' during sieges, it is recommended to find a plugin which adds some respawn protection (e.g. temporary damage immunity after respawn).
#### 11. Install OPTIONAL supporting plugins:
  - [*Dynmap*](https://www.spigotmc.org/resources/dynmap.274/)
    - Little :fire: icons appear on the map, at the position of each siege banner. 
    - The fire icons get replaced with little :crossed_swords: icons, whenever battles are active i.e. when a team starts to get banner control, or achieves any kills in the current battle session.
  - [*Dynmap-Towny*](https://github.com/TownyAdvanced/Dynmap-Towny/releases)
    - The map-colour of towns changes to the colour of the occupying nation.
    - The occupying nation is shown on the town info popup. To enable this feature, add the following text to the 'infowindow' section of your *Dynmap-Towny* config file:
      ```
      <br/><span style="font-weight:bold;">Occupier&colon; %occupier%</span>
      ```
  - [*Cannons*](https://www.spigotmc.org/resources/cannons.56764/)
    - Integrates with the **Wall Breaching** feature, to allow cannons to be used against Towns.
    