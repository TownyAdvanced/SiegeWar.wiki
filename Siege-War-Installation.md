## Installation Steps
1. Ensure your server has *Towny 0.98.6.0* or newer.
2. Download the *SiegeWar* plugin jar file from [here](https://github.com/TownyAdvanced/SiegeWar/releases), and drop it into your server plugins folder.
3. Restart your server.
4. Run `/swa install`. 
   - This command will setup *Towny* with the required/recommended configs & perms. 
5. Visit each world you want Sieges to be allowed in, and use the `/tw toggle warallowed on` command. 
   - In worlds where you want sieging disabled, run `/two toggle warallowed off`.
6. Make ***optional*** configuration changes
   - ### :point_right: IMPORTANT TIP: 
     - _**Configure SiegeWar to be "Low Cost / Few Consequences"**_, like 99% of leading battlefield games _(e.g. Battlefield, Call-of-Duty, Counterstrike, Fortnite, Dota2 etc.)_, to allow players to jump into combat and have fun without unnecessary stress or toxicity:
       - Keep plunder to about 15% of the expected town bank, or defenders will becomes more stressed and toxic as they desperately try not to lose. <br>
         _SiegeWar will automatically warn you if your configured amount is higher._
       - Keep warchest to about 7.5% of the expected town bank, or attackers will become more stressed and toxic as they desperately try not to lose. <br>
         _SiegeWar will automatically warn you if your configured amount is higher._
       - Keep occupation-tax to about 0.375% of the expected town bank, or peaceful and less-successful players will become more stressed and toxic as they grind just to keep their towns. <br>
         _SiegeWar will automatically warn you if your configured amount is higher._
       - Keep nation-refund to its default, about 80% 
       - Keep keep-inventory-on-death enabled, or less successful players and nations will become more stressed as toxic as they see their equipment being stolen-on-death by snowballing super-nations.        
     - This type of configuration should protect the primary needs of all your players:
       - Peaceful and Low-Combat-Skill players will not have their towns, nations, and life on the server, destroyed by rampaging barbarians.
       - Conquest-minded players will be able to conquer and hold territory as always.
       - PVP-minded players will be able to fight as always, and will have more opponents too, as more regular players will fight them.
     - If fighters complain that the expenses of conquest (_potions,sets etc._) outweigh the rewards:
       - Make sure that you haven't scheduled too many hours of fighting per siege.
       - Look into deploying *TownyCombat*, which has various features for reducing battle expenses. <br><br>
7. Make ***optional*** permission changes:
   - Using permissions plugin, add this for server staff:
   ```
   - siegewar.immune.to.war.nausea
   ```
8. Run `/ta reload all`.
9. Run `/swa reload`.
10. Install ***optional*** supporting plugins
   - [*Dynmap*](https://www.spigotmc.org/resources/dynmap.274/)
     - Proves a map of the gameworld.
     - Little :fire: icons appear on the map, at the position of each Siege Banner. 
     - Whenever a battle is active, the respective fire icon gets replaced with a little :crossed_swords: icon.
   - [*Dynmap-Towny*](https://github.com/TownyAdvanced/Dynmap-Towny/releases)
     - Shows towns on the dynmap
   - [*TownyCombat*](https://github.com/TownyAdvanced/TownyCombat)
     - Adds some nice combat features, especially Battlefield Roles (_Heavy Infantry, Medium Cavalry, Light Cavalry etc_).
   - [*TownyCultures*](https://github.com/TownyAdvanced/TownyCultures/releases)
     - Allows towns to maintain their chosen cultural affiliation, even after being captured. 
   - [*TownyResources*](https://github.com/TownyAdvanced/TownyResources)
     - Generates resources from each town
     - When a town is owned by a nation, whether voluntarily or by capture, that nation gets a cut of the resources.
