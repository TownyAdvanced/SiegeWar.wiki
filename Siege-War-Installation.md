Index:
- [Installation Steps for First-Time Users](#installation-steps-for-first-time-users)
- [Installation Steps for Migrating Users](#installation-steps-for-migrating-users) (Towny-with-SiegeWar-built-in)

----
### Installation Steps for First-Time Users
1. It is recommended to first deploy the following plugins to your server:
   - [Dynmap](https://www.spigotmc.org/resources/dynmap.274/)
   - [Towny Cultures](https://github.com/TownyAdvanced/TownyCultures)
2. Read the [SiegeWar User Guide](https://github.com/TownyAdvanced/SiegeWar/wiki/Siege-War-User-Guide) to ensure you know the basics of the war system.
3. Pay careful attention to the short 'Admin' section of that document.
4. Ensure your server is running Towny 0.96.5.15 or newer.
5. Download the SiegeWar plugin jar file from [here](https://github.com/TownyAdvanced/SiegeWar/releases).
6. Open the Towny config.yml file, and make the following changes:
   - Enable "bankruptcy" ... ensures towns don't get deleted or ruined if they are plundered
   - Enable "town_ruins" ... ensures mayors cannot escape occuption via 'delete + refound'
   - Setup some town & claim refunds to avoid bankruptcy exploits.
   - Configure nation tax to a sensible maximum, because recently captured towns have no choice but to pay this.
7. Run `ta reload config` to allow the above 2 settings to take effect
8. Stop your server.
9. Drop the SiegeWar jar into your server plugins folder.
10. Start your server (This will generate the SiegeWar config.yml file).
11. Open the SiegeWar config.yml file, read about what each config setting does, and make any changes you like.
12. Make the following changes to your townyperms.yml file:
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
> It is also recommended to create one or more additional ranks with the `siegewar.nation.siege.points` permission e.g. sergeant, lieutenant, captain, colonel.
> This will help your players better organize their armies.
>
> For your server staff add:
> ```
> siegewar.immune.to.war.nausea 
> siegewar.immune.to.battle.fatigue 
> ```
13. Run `/ta reload config` to reload the modified towny config file
14. Run `/ta reload townyperms` to reload the modified townyperms file
15. Run `/sw reload` to reload the modified siegewar config file
16. And that's it. Note that SiegeWar has no added database, all data is stored in either the existing town/nation files, or town/nation metadata.

### Installation Steps for Migrating Users
1. Use these steps only when migrating from the Legacy bundled version to the Plugin version.
2. Note the following:
   - The SiegeWar.jar version uses metadata instead of the old sieges.txt and sieges folder in the towny database.
   - By switching to the new SiegeWar any existing sieges will vanish.
   - If you wish to preserve existing config settings, then before migrating, make a backup copy of your Towny config.yml file, which you can later use to migrates your siege-related settings over to the config.yml within the new Siegewar plugin folder.
   - Also, if you wish to preserve town peacefulness statuses, then before migrating, use a batch-text-editor to edit the townname.txt files in the towny\data\towns\ folder, changing the `peaceful=` setting to `neutral=`.
3. Now follow the install steps listed in the previous section (Installation Steps for First-Time Users).


