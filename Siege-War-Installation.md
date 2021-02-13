Index:
- [Installation Steps for First-Time Users](#installation-steps-for-first-time-users)
- [Installation Steps for Migrating Users](#installation-steps-for-migrating-users) (going from Towny-with-SiegeWar-built-in to Plugin)
- [Upgrade Guide](#upgrade-guide)
- [Supporting Plugins](#supporting-plugins)

----
### Installation Steps for First-Time Users
1. Ensure your server is running Towny 0.96.7.0 or newer.
2. Open the Towny config.yml file, and make the following changes:
   - Enable "bankruptcy" ... ensures towns don't get deleted or ruined if they are plundered.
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
> To the town sheriff rank add: `siegewar.town.siege.points` and `towny.command.town.rank.guard`
>
> Create the following town rank:
> ```
>         guard:
>             - siegewar.town.siege.points
> ```
> 
> To the nation king and nation assistant rank add: `siegewar.nation.siege.*`
> 
> Create the following nation ranks:
> ```
>     - private
>        - towny.nation.siege.points
>        - towny.nation.siege.pay.grade.100
>     - sergeant
>        - towny.nation.siege.points
>        - towny.nation.siege.pay.grade.150
>     - lieutenant
>        - towny.nation.siege.points
>        - towny.nation.siege.pay.grade.200
>     - captain
>        - towny.nation.siege.points
>        - towny.nation.siege.pay.grade.250
>     - major
>        - towny.nation.siege.points
>        - towny.nation.siege.pay.grade.300
>     - colonel
>        - towny.nation.siege.points
>        - towny.nation.siege.pay.grade.400
>     - brigadier
>        - towny.nation.siege.points
>        - towny.nation.siege.pay.grade.500
>     - general
>        - towny.nation.siege.*
>        - towny.nation.siege.pay.grade.600
>        - towny.command.nation.rank.private
>        - towny.command.nation.rank.sergeant
>        - towny.command.nation.rank.lieutenant
>        - towny.command.nation.rank.captain
>        - towny.command.nation.rank.major
>        - towny.command.nation.rank.colonel
>        - towny.command.nation.rank.brigadier
> ```
>
> For your server staff add:
> ```
> siegewar.immune.to.war.nausea 
> siegewar.immune.to.battle.fatigue 
> ```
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

### Upgrade Guide
1. Stop your server.
2. Delete the old version of the SiegeWar plugin jar from your server plugins folder.
3. Download the newer version of the SiegeWar plugin jar file from [here](https://github.com/TownyAdvanced/SiegeWar/releases), and drop into your server plugins folder.
4. Start your server.

### Supporting Plugins
- [Dynmap](https://www.spigotmc.org/resources/dynmap.274/) 
   - If you have the dynmap plugin deployed on your server, SiegeWar will automatically integrate with it, by showing little "fire" icons on the map, at the position of each siege banner. If the user hovers over, or clicks, one of the icons, informative siege information will be displayed.
   - If any players are contesting a siegezone, either in a banner control session, or on the BC list, the usual siege map icon turns into a "crossed swords" icon indicating that a battle is(or might be) taking place.
- [TownyCultures](https://github.com/TownyAdvanced/TownyCultures) - It is recommended to deploy the TownyCultures plugin on your server. This will allow mayors to display their town culture on the Town screen, and will add a new chat channel to allow town residents to communicate with others of the same culture. These features add a natural and interesting new flavour to geopolitics, and are also important to mitigate the otherwise potentially isolating event of a town capture. 
- Respawn protection - To prevent players being 'spawn killed' during sieges, add some respawn protection (e.g. temporary damage immunity after respawn).
- Knockback Nerfing - To prevent extensive trap-warfare, add nerfing of knockback effects, so players cannot be easily knocked into traps.
- TNT & TNT Minecart Nerfing - TNT & TNT Minecarts can unbalance sieges by allowing either side to drop bombs onto the enemy from a great height. TNT usage can be disabled via the siegezone restricted blocks config, but another plugin must be used to restrict TNT-Minecarts (which could otherwise be constructed within the town and rolled out onto attackers).
- Teleport Prevention - If you have any plugins (besides Towny) which might allow players to teleport into a siegezone (e.g. sethome), either disable these plugins, or try to configure them in such a way that they do not heavily impact warfare.
- Online Player Visibility Reduction - Any feature or plugin (besides dynmap) which allows any player to see which other players are online, is somewhat problematic for war, because it reduces the effectiveness of certain military tactics such as ambushes. Disable (or restrict to admins/mods) as many of these features/plugins as possible.
