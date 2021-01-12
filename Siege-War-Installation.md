### This guide is for the new SiegeWar.jar versions of SiegeWar. 

<p align=center>
If you want to test out the SiegeWar.jar beta, visit the <a href="https://github.com/TownyAdvanced/SiegeWar/releases">Releases</a> page.</p>

<table align=center>
<th> If you are upgrading from an older copy of SiegeWar that was bundled with Towny.jar, a note:</th>
<tr><td>
<br>The SiegeWar.jar version uses metadata instead of the old sieges.txt and sieges folder in the towny database.<br><br> By switching to the new SiegeWar any existing sieges and old siege war settings in Towns will vanish.<br><br> It is recommended to use a batch-text-editor to edit the townname.txt files in the towny\data\towns\ folder, changing the `peaceful=` setting to `neutral=`.</td></tr>
</table>

----

#### Required: Towny 0.96.5.12 or newer.

#### Required townyperms.yml edits:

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
> To the king and nation assistant rank add: `- siegewar.nation.siege.*`
> 
> and then create the following nation ranks:
> ```
>         soldier:
>             - siegewar.nation.siege.points
>         captain:
>             - siegewar.nation.siege.points
>             - siegewar.nation.siege.leadership
>         general:
>             - siegewar.nation.siege.*
> ```
> 
> For your server staff add:
> ```
> siege.war.immune.to.war.nausea 
> siege.war.immune.to.battle.fatigue 
> ```

#### That's it, configure the config.yml to your liking while reading the very informative comments.
#### SiegeWar has no added database, everything is stored in Towny's town metadata.