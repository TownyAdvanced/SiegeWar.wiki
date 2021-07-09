Index:
- [Installation Steps](#installation-steps)
- [Supporting Plugins](#supporting-plugins)

----
### Installation Steps
1. Ensure your server is running Towny 0.96.7.9 or newer.
2. Open the Towny config.yml file, and make the following changes:
   - Enable "bankruptcy" ... ensures towns don't get deleted or ruined if they are plundered.
   - Enable "town_ruins" ... ensures mayors cannot escape occupation via 'delete + refound'.
   - Set "town_ruins.min_duration_hours" to 24 hours ... anything very low like 4 hours will not work.
3. Stop your server.
4. Download the SiegeWar plugin jar file from [here](https://github.com/TownyAdvanced/SiegeWar/releases), and drop into your server plugins folder.
5. Start your server (This will generate the SiegeWar config.yml file).
6. Open the SiegeWar config.yml file, and do the following:
   - Ensure the "worlds" list matches the worlds on your server where you want the system to be active.
7. Make the following changes to your townyperms.yml file:

> To the town mayor and town assistant rank add: `- siegewar.town.siege.*`
> 
> To the town sheriff rank add:
>``` 
>            - siegewar.town.siege.battle.points
>            - towny.command.town.rank.guard
>```
>
> Create the following town rank:
> ```
>        guard:
>            - siegewar.town.siege.battle.points
> ```
> 
> To the nation king and nation assistant rank add: `- siegewar.nation.siege.*` and `siegewar.command.siegewar.nation.*`
> 
> Create the following nation ranks:
> ```
>        private:
>            - siegewar.nation.siege.battle.points
>            - towny.nation.siege.pay.grade.100
>        sergeant:
>            - siegewar.nation.siege.battle.points
>            - towny.nation.siege.pay.grade.150
>        lieutenant:
>            - siegewar.nation.siege.battle.points
>            - towny.nation.siege.pay.grade.200
>        captain:
>            - siegewar.nation.siege.battle.points
>            - towny.nation.siege.pay.grade.250
>        major:
>            - siegewar.nation.siege.battle.points
>            - towny.nation.siege.pay.grade.300
>        colonel:
>            - siegewar.nation.siege.battle.points
>            - towny.nation.siege.pay.grade.400
>        general:
>            - siegewar.nation.siege.*
>            - towny.nation.siege.pay.grade.500
>            - towny.command.nation.rank.private
>            - towny.command.nation.rank.sergeant
>            - towny.command.nation.rank.lieutenant
>            - towny.command.nation.rank.captain
>            - towny.command.nation.rank.major
>            - towny.command.nation.rank.colonel 
>```
>
> For your server staff add: `- siegewar.immune.to.war.nausea` and `- towny.admin.spawn` 
> 
8. Run `/ta reload townyperms` to reload the townyperms.
9. If you changed the "worlds" list in the SiegeWar config file, run `swa reload`.
10. If you have the [Dynmap](https://www.spigotmc.org/resources/dynmap.274/) plugin installed, edit the 'configuration.txt' file as follows, to avoid unnecessarily hiding players in safe areas:
     - `hideifshadow` ... comment this out
     - `hideifundercover` ... comment this out
     - `hideifsneaking` ... set this to false
     - `hide-if-invisibility-potion` ... set this to false
11. If you have the [Dynmap-Towny](https://github.com/TownyAdvanced/Dynmap-Towny/releases) plugin installed, first ensure you have version 0.85, then edit the config.yml file as follows, to display the occupier of each town on the Town popup. 
     - Add the following to the `infowindow` section:`<br/><span style="font-weight:bold;">Occupier&colon; %occupier%</span>`
12. That's the basics. F.Y.I. SiegeWar has no added database, all data is stored in the existing Towny resident/town/nation files.

### Supporting Plugins
- [Dynmap](https://www.spigotmc.org/resources/dynmap.274/) 
   - If you have the Dynmap plugin deployed, SiegeWar will automatically integrate with it, by showing little "fire" icons on the map, at the position of each siege banner. If the user hovers over, or clicks, one of the icons, informative siege information will be displayed.
   - If any players are contesting a siege (via banner control or kills), the fire icon turns into a "crossed swords" icon indicating that a battle is taking place.
- [Dynmap-Towny](https://github.com/TownyAdvanced/Dynmap-Towny/releases)
   - You must have Dynmap-Towny version 0.85+ for this integration to work.
   - If you have TownyDynmap 0.85+ deployed, Siegewar will automatically integrate with it, by:
     - Changing the map-colour of towns to be the occupier's nation map colour.
- [Cannons](https://www.spigotmc.org/resources/cannons.56764/)
  - If you have the Cannons plugin deployed on your server, SiegeWar will automatically integrate with it as follows:
    - While a town is not under siege:
      - Normal Towny mechanics apply.
    - While a town is under siege: 
      - Town cannons cannot be fired unless there is a 'Cannon Session' in effect.
      - A Cannon Session starts/refreshes when a town resident with the `siegewar.town.siege.startcannonsession` fires a town cannon.
      - The mayor has the permission automatically. Typically a server might give it to the sheriff also (plus guards if the server wants to live more dangerously).
      - While a Cannon Session is in effect, town cannons can be fired, and any Towny explosion protections are ignored.
      - The cannon session last 3 minutes by default.
  - This integration is disabled by default, but can be enabled by SiegeWar admins using the SiegeWar config.yml.
- Knockback Nerfing 
  - To prevent extensive trap-warfare, add nerfing of knockback effects, so players cannot be easily knocked into traps.
- Respawn protection 
  - To prevent players being 'spawn killed' during sieges, add some respawn protection (e.g. temporary damage immunity after respawn).
- TNT & TNT Minecart Nerfing 
  - TNT & TNT Minecarts can unbalance sieges by allowing either side to drop bombs onto the enemy from a great height. 
  - TNT usage can be disabled via the siegezone restricted blocks config, but another plugin must be used to restrict TNT-Minecarts (which could otherwise be constructed within the town and rolled out onto attackers).