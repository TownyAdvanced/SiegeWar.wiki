Index:
- [Installation Steps for First-Time Users](#installation-steps-for-first-time-users)
- [Installation Steps for Migrating Users](#installation-steps-for-migrating-users) (going from Towny-with-SiegeWar-built-in to Plugin)
- [Other Plugin Integrations](#other-plugin-integrations)

----
### Installation Steps for First-Time Users
1. Ensure your server is running Towny 0.96.7.0 or newer.
2. Open the Towny config.yml file, and make the following changes:
   - Enable "bankruptcy" ... ensures towns don't get deleted or ruined if they are plundered.
   - Enable "do_bankrupt_towns_pay_nation_tax" ... ensures town's can't escape occupation simply by going bankrupt  
   - Enable "town_ruins" ... ensures mayors cannot escape occuption via 'delete + refound'.
   - Configure nation tax to a sensible maximum, because recently captured towns have no choice but to pay this.
   - Setup some town & claim refunds to discourage bankruptcy exploits.
3. Stop your server.
4. Download the SiegeWar plugin jar file from [here](https://github.com/TownyAdvanced/SiegeWar/releases), and drop into your server plugins folder.
5. Start your server (This will generate the SiegeWar config.yml file).
6. Open the SiegeWar config.yml file, and do the following:
   - Ensure the "worlds" list matches the worlds on your server where you want the system to be active.
7. Make the following changes to your townyperms.yml file:

> To the nomad group add `- siegewar.command.siegewar.hud`
>
> To the town mayor and town assistant rank add: `- siegewar.town.siege.*`
> 
> To the town sheriff rank add:
>``` 
>             - siegewar.town.siege.points (0.2.2 or before)
>             - siegewar.town.siege.battle.points (0.2.3 or after)
>             - towny.command.town.rank.guard
>```
>
> Create the following town rank:
> ```
>         guard:
>             - siegewar.town.siege.points (0.2.2 or before)
>             - siegewar.town.siege.battle.points (0.2.3 or after)
> ```
> 
> To the nation king and nation assistant rank add: `- siegewar.nation.siege.*` and `siegewar.command.siegewar.nation.*`
> 
> Create the following nation ranks:
> ```
>        private:
>            - siegewar.town.siege.points (0.2.2 or before)
>            - siegewar.town.siege.battle.points (0.2.3 or after)
>            - towny.nation.siege.pay.grade.100
>        sergeant:
>            - siegewar.town.siege.points (0.2.2 or before)
>            - siegewar.town.siege.battle.points (0.2.3 or after)
>            - towny.nation.siege.pay.grade.150
>        lieutenant:
>            - siegewar.town.siege.points (0.2.2 or before)
>            - siegewar.town.siege.battle.points (0.2.3 or after)
>            - towny.nation.siege.pay.grade.200
>        captain:
>            - siegewar.town.siege.points (0.2.2 or before)
>            - siegewar.town.siege.battle.points (0.2.3 or after)
>            - towny.nation.siege.pay.grade.250
>        major:
>            - siegewar.town.siege.points (0.2.2 or before)
>            - siegewar.town.siege.battle.points (0.2.3 or after)
>            - towny.nation.siege.pay.grade.300
>        colonel:
>            - siegewar.town.siege.points (0.2.2 or before)
>            - siegewar.town.siege.battle.points (0.2.3 or after)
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
10. That's it. F.Y.I. SiegeWar has no added database, all data is stored in the existing Towny town/nation files.

### Installation Steps for Migrating Users
1. Use the following steps only when migrating from the Legacy bundled version to the Plugin version.
2. Note the following:
   - Some game mechanics have changed. In particular, the counterattack booster is now a recommended feature, as detailed in the [User Guide](https://github.com/TownyAdvanced/SiegeWar/wiki/Siege-War-User-Guide) & [FAQ](https://github.com/TownyAdvanced/SiegeWar/wiki/Siege-War-FAQ), and is enabled by default.
   - There are new features such as a HUD to monitor sieges, and new Admin commands.
   - The SiegeWar.jar version uses metadata instead of the old sieges.txt and sieges folder in the towny database.
   - By switching to the new SiegeWar any existing sieges will vanish.
   - To preserve any existing config settings, then before migrating, make a backup copy of your Towny config.yml file, which you can later use to migrate some of your old siege-related settings over to the config.yml within the new Siegewar plugin folder.
   - To preserve town peacefulness statuses, then before migrating, use a batch-text-editor to edit the townname.txt files in the towny\data\towns\ folder, changing the `peaceful=` setting to `neutral=`.
3. Now follow the install steps listed in [Installation Steps for First-Time Users](#installation-steps-for-first-time-users).

### Other Plugin Integrations
- [Dynmap](https://www.spigotmc.org/resources/dynmap.274/) 
   - If you have the Dynmap plugin deployed on your server, SiegeWar will automatically integrate with it, by showing little "fire" icons on the map, at the position of each siege banner. If the user hovers over, or clicks, one of the icons, informative siege information will be displayed.
   - If any players are contesting a siege (via banner control or kills), the usual siege map icon turns into a "crossed swords" icon indicating that a battle is taking place.
- [TownyCultures](https://github.com/TownyAdvanced/TownyCultures) 
  - It is recommended to deploy the TownyCultures plugin on your server. 
  - This plugin will allow mayors to display their town culture on the Town screen, and will add a new chat channel to allow town residents to communicate with others of the same culture. 
  - These features add a natural and interesting new flavour to geopolitics, and are also important to mitigate the otherwise potentially isolating event of a town capture. 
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
  - **WARNING**: The latest official Cannons jar (from Oct 2020) should not generally be used with Towny, due to an issue with explosions & block protections. However the problem is fixed in the master Cannons code, and we are awaiting a Cannons plugin release. In the meantime Towny admins wishing to use Cannons should view [This Cannons PR](https://github.com/DerPavlov/Cannons/pull/37), which describes the changes required for admins to get Cannons working with Towny.
- Knockback Nerfing 
  - To prevent extensive trap-warfare, add nerfing of knockback effects, so players cannot be easily knocked into traps.
- Respawn protection 
  - To prevent players being 'spawn killed' during sieges, add some respawn protection (e.g. temporary damage immunity after respawn).
- TNT & TNT Minecart Nerfing 
  - TNT & TNT Minecarts can unbalance sieges by allowing either side to drop bombs onto the enemy from a great height. 
  - TNT usage can be disabled via the siegezone restricted blocks config, but another plugin must be used to restrict TNT-Minecarts (which could otherwise be constructed within the town and rolled out onto attackers).