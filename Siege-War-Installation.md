Index:
- [Installation Steps for First-Time Users](#installation-steps-for-first-time-users)
- [Installation Steps for Migrating Users](#installation-steps-for-migrating-users) (Towny-with-SiegeWar-built-in)

----
### Installation Steps for First-Time Users
1. Deploy the following plugins to your server (recommended):
   - [Towny Cultures](https://github.com/TownyAdvanced/TownyCultures)
   - [Dynmap](https://www.spigotmc.org/resources/dynmap.274/)
2. Ensure your server is running Towny 0.96.5.15 or newer.
3. Download the SiegeWar plugin jar file from [here](https://github.com/TownyAdvanced/SiegeWar/releases).
4. Open the Towny config.yml file, and make the following changes:
   - Enable "bankruptcy" ... ensures towns don't get deleted or ruined if they are plundered
   - Enable "town_ruins" ... ensures mayors cannot escape occuption via 'delete + refound'
   - Configure nation tax to a sensible maximum, because recently captured towns have no choice but to pay this.
   - Setup some town & claim refunds to avoid bankruptcy exploits.
5. Run `/ta reload config` to allow the above config changes to take effect
6. Stop your server.
7. Drop the SiegeWar jar into your server plugins folder.
8. Start your server (This will generate the SiegeWar config.yml file).
9. Open the SiegeWar config.yml file, and make the following required/recommended changes:
   - Ensure that the "worlds" list matches the worlds on your server where you want the system to be active.
   - If your plugin version is 0.0.6 or below, ensure that the "counterattack_booster_enabled" config is "true" (The feature now defaults to enabled in version 0.0.7).
10. Make any other changes you would like in the SiegeWar config.yml
11. Make the following changes to your townyperms.yml file:
> To the mayor and town assistant rank add: `- siegewar.town.siege.*`
> 
> It is recommended you add the `siegewar.town.siege.points` node to the sheriff while also creating a guard rank:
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
> It is also suggested to consider creating one or more additional ranks with the `siegewar.nation.siege.points` permission e.g. sergeant, lieutenant, captain, colonel.
> This will help your players better organize their armies.
>
> For your server staff add:
> ```
> siegewar.immune.to.war.nausea 
> siegewar.immune.to.battle.fatigue 
> ```
12. Run `/ta reload config` to reload the modified Towny config file
13. Run `/ta reload townyperms` to reload the modified Towny townyperms file
14. Run `/sw reload` to reload the modified SiegeWar config file
15. If you changed the "worlds" setting in the SiegeWar config file, restart your server.
16. That's it. F.Y.I. SiegeWar has no added database, all data is stored in either the existing town/nation files, or town/nation metadata.

### Installation Steps for Migrating Users
1. Use these steps only when migrating from the Legacy bundled version to the Plugin version.
2. Note the following:
   - The SiegeWar.jar version uses metadata instead of the old sieges.txt and sieges folder in the towny database.
   - By switching to the new SiegeWar any existing sieges will vanish.
   - If you wish to preserve existing config settings, then before migrating, make a backup copy of your Towny config.yml file, which you can later use to migrates your siege-related settings over to the config.yml within the new Siegewar plugin folder.
   - Also, if you wish to preserve town peacefulness statuses, then before migrating, use a batch-text-editor to edit the townname.txt files in the towny\data\towns\ folder, changing the `peaceful=` setting to `neutral=`.
3. Now follow the install steps listed in the previous section (Installation Steps for First-Time Users).


