Index:
- [Installation Steps for First-Time Users](#installation-steps-for-first-time-users)
- [Installation Steps for Migrating Users](#installation-steps-for-migrating-users) (Towny-with-SiegeWar-built-in)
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
   - Update the "map_sneaking_items" list to the following: "diamond_sword|diamond_sword, diamond_axe|diamond_axe, diamond_shovel|diamond_shovel, bow|bow"
7. Make the following changes to your townyperms.yml file:

> To the nomad group add `- siegewar.command.siegewar.hud`
>
> To the mayor and town assistant rank add: `- siegewar.town.siege.*`
> 
> Create a guard rank with the `siegewar.town.siege.points`. It is also recommended to add that node to the sheriff rank:
> ```
>         sheriff:
>             - towny.command.town.toggle.jail
>             - towny.outlaw.jailer
>             - siegewar.town.siege.points
>         guard:
>             - siegewar.town.siege.points
> ```
> 
> To the king and nation assistant rank add: `siegewar.nation.siege.*`
> 
> Then create the following nation ranks:
> ```
>         soldier:
>             - siegewar.nation.siege.points
>         general:
>             - siegewar.nation.siege.*
> ```
>
> For your server staff add:
> ```
> siegewar.immune.to.war.nausea 
> siegewar.immune.to.battle.fatigue 
> ```
8. Run `/ta reload townyperms` to reload the modified townyperms.
9. Run `/swa reload` to reload the siegewar configurations.
10. If you are using the Dynmap plugin, open the configuration.txt file, and ensure all settings which would hide players on the dynmap are disabled. This includes: crouching, under-a-block, invisible, and the use of '/dynmap hide'. This is important for a good server experience - otherwise players at siege zones will disappear themselves from the map, making it difficult for enemy armies to find each other for exciting PVP battles. **NOTE: Players CAN still disappear from the dynmap whenever they wish outside sieges, using the native SiegeWar "map sneaking" feature.** 
11. If you updated the dynmap config, or changed the "worlds" list in the SiegeWar config file, restart your server.
12. That's it. F.Y.I. SiegeWar has no added database, all data is stored in the existing Towny town/nation files.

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

### Supporting Plugins
- [TownyCultures](https://github.com/TownyAdvanced/TownyCultures) - It is recommended to deploy the TownyCultures plugin on your server. This will allow mayors to display their town culture on the Town screen, and will add a new chat channel to allow town residents to communicate with others of the same culture. These features add a natural and interesting new flavour to geopolitics, and are also important to mitigate the otherwise potentially isolating event of a town capture. 
- [Dynmap](https://www.spigotmc.org/resources/dynmap.274/) - If you have the dynmap plugin deployed on your server, SiegeWar will automatically integrate with it, by showing little "fire" icons on the map, at the position of each siege banner. If the user hovers over, or clicks, one of the icons, informative siege information will be displayed.
- Respawn protection - To prevent players being 'spawn killed' during sieges, add some respawn protection (e.g. temporary damage immunity after respawn).
- Knockback Nerfing - To prevent extensive trap-warfare, add nerfing of knockback effects, so players cannot be easily knocked into traps.
- TNT Minecart Nerfing - TNT minecarts can unbalance sieges by allowing defenders to construct them in the town and roll them out onto the siegezone, dropping them onto attackers from a great height. Consider adding a serverwide restriction on creating these carts.
- Teleport Prevention - If you have any plugins (besides Towny) which might allow players to teleport into a siegezone (e.g. sethome), either disable these plugins, or try to configure them in such a way that they do not heavily impact warfare.
- Online Player Visibility Reduction - Any feature or plugin (besides dynmap) which allows any player to see which other players are online, is somewhat problematic for war, because it reduces the effectiveness of certain military tactics such as ambushes. Disable (or restrict to admins/mods) as many of these features/plugins as possible.
