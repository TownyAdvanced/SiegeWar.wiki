Index:
- [Installation Steps](#installation-steps)
- [Supporting Plugins](#supporting-plugins)

----
### Installation Steps
1. Ensure your server is running Towny 0.97.0.0 or newer.
2. Make the following changes in your Towny config.yml file:
   - Enable `bankruptcy` ... ensures towns don't get deleted or ruined if they are plundered.
   - Enable `town_ruins` ... ensures mayors cannot escape occupation via 'delete + refound'.
   - Set `town_ruins.min_duration_hours` to 24 hours ... anything very low like 4 hours will not work.
   - If you want sieges to be restricted by distance-from-nation, set a value for `nation_requires_proximity`
3. Make the following changes in your Towny townyperms.yml file:

    - [ ] Create the following town rank:
        <details><summary>Click to expand</summary>

        ```
        guard:
            - siegewar.town.siege.battle.points
        ```
        </details>

    - [ ] Create the following nation rank:
        <details><summary>Click to expand</summary>

        ```
        private:
            - siegewar.nation.siege.battle.points
            - towny.nation.siege.pay.grade.100
        sergeant:
            - siegewar.nation.siege.battle.points
            - towny.nation.siege.pay.grade.150
        lieutenant:
            - siegewar.nation.siege.battle.points
            - towny.nation.siege.pay.grade.200
        captain:
            - siegewar.nation.siege.battle.points
            - towny.nation.siege.pay.grade.250
        major:
            - siegewar.nation.siege.battle.points
            - towny.nation.siege.pay.grade.300
        colonel:
            - siegewar.nation.siege.battle.points
            - towny.nation.siege.pay.grade.400
        general:
            - siegewar.nation.siege.*
            - towny.nation.siege.pay.grade.500
            - towny.command.nation.rank.private
            - towny.command.nation.rank.sergeant
            - towny.command.nation.rank.lieutenant
            - towny.command.nation.rank.captain
            - towny.command.nation.rank.major
            - towny.command.nation.rank.colonel
        ```
        </details>

    - [ ] Add this to the existing town mayor and town assistant ranks:
        <details><summary>Click to expand</summary>

        ```
        - siegewar.town.siege.*
        - siegewar.command.siegewar.town.*
        ```
        </details>

    - [ ] Add these to the existing town sheriff rank:
        <details><summary>Click to expand</summary>

        ```
            - siegewar.town.siege.battle.points
            - towny.command.town.rank.guard
        ```
        </details>

    - [ ] Add these to the existing nation king and nation assistant ranks:
        <details><summary>Click to expand</summary>

        ```
        - siegewar.nation.siege.*
        - siegewar.command.siegewar.nation.*
        ```
        </details>


    - [ ] Add these for your server staff in your permission plugin:
        <details><summary>Click to expand</summary>

        ```
            - siegewar.immune.to.war.nausea
            - towny.admin.spawn
        ```
        </details>

    - [ ] (Optional) If you want sieges to be restricted by distance-from-nation, it is suggested (*to avoid capitol-switching exploits*), to rearrange nation permissions so that no player has the following:
        <details><summary>Click to expand</summary>

        ```
            - towny.command.nation.set.capitol
            - towny.command.nation.set.king
        ```
        </details>
    
    - [ ] (Optional) If you have the [Cannons](https://www.spigotmc.org/resources/cannons.56764/) plugin installed and wish to use the integration, add this to the existing town mayor and sheriff ranks (and possibly to the guard rank): 
        <details><summary>Click to expand</summary>

        ```
            - siegewar.town.siege.startcannonsession
        ```
        </details>

4. If you have the [Dynmap](https://www.spigotmc.org/resources/dynmap.274/) plugin installed, make the following changes in the 'configuration.txt' file as follows, to avoid unnecessarily hiding players in safe areas:
     - `hideifshadow` ... comment this out.
     - `hideifundercover` ... comment this out.
     - `hideifsneaking` ... set this to false.
     - `hide-if-invisibility-potion` ... set this to false.
5. If you have the [Dynmap-Towny](https://github.com/TownyAdvanced/Dynmap-Towny/releases) plugin installed:
     - Ensure you have version 0.85.
     - Add the following text to the 'infowindow' section of your Dynmap-Towny config file, to show Town occupation on the dynmap:
       > `<br/><span style="font-weight:bold;">Occupier&colon; %occupier%</span>`
6. Download the SiegeWar plugin jar file from [here](https://github.com/TownyAdvanced/SiegeWar/releases), and drop it into your server plugins folder.
7. Stop your server.
8. Start your server.
9. Review the newly generated SiegeWar config.yml file, and ensure the `worlds` list matches the server worlds where you want the system to be active.
10. If you changed the `worlds` list in the SiegeWar config.yml, run `swa reload`.

### Supporting Plugins
- [Dynmap](https://www.spigotmc.org/resources/dynmap.274/) 
   - If you have the Dynmap plugin installed, SiegeWar will automatically integrate with it, by:
     - Showing little "fire" icons on the map, at the position of each siege banner. 
     - If the user hovers over, or clicks, one of the icons, informative siege information will be displayed.
     - If any players are contesting a siege (via banner control or kills), the fire icon turns into a "crossed swords" icon indicating that a battle is taking place.
- [Dynmap-Towny](https://github.com/TownyAdvanced/Dynmap-Towny/releases)
   - You must have Dynmap-Towny version 0.85+ for this integration to work.
   - If you have TownyDynmap 0.85+ installed, Siegewar will automatically integrate with it, by:
     - Changing the map-colour of towns to be the occupier's nation map colour.
- [Cannons](https://www.spigotmc.org/resources/cannons.56764/)
  - If you have the Cannons plugin installed, and the Cannons integration set to enabled in the SiegeWar config.yml, the integration works as follows:
    - While a town is not under siege:
      - Normal Towny mechanics apply.
    - While a town is under siege: 
      - Town cannons cannot be fired unless there is a 'Cannon Session' in effect.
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
  - TNT-Minecart usage must be disabled by a different setting or plugin (otherwise they can be constructed within the town and rolled out against attackers).```
