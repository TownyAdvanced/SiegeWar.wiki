## Installation Steps
1. Ensure your server has *Towny 0.99.3.0* or newer.
2. Download the *SiegeWar* plugin jar file from [here](https://github.com/TownyAdvanced/SiegeWar/releases), and drop it into your server plugins folder.
3. Restart your server.
4. Run `/swa install`. 
   - This command will setup *Towny* with the required/recommended configs & perms. 
5. Visit each world you want Sieges to be allowed in, and use the `/tw toggle warallowed on` command. 
   - In worlds where you want sieging disabled, run `/two toggle warallowed off`.
6. Make ***optional*** configuration changes
   - ### :point_right: IMPORTANT TIP: 
     - _**Configure SiegeWar to be "Low Cost / Low Reward"**
       - Background:
         - 99% of leading battlefield games have "Low Cost / Low Reward" configurations. 
         - Example: In *Call of Duty* there is no major cost/reward for competing. A new player can jump into a battle immediately, and when a battle is won, the main reward is just the experience of victory.
         - Other Examples: *Battlefield*, *Counterstrike*, *Fortnite*, *Dota 2*, ***Chess!***.
         - The "Low Cost / Low Reward" configuration is successful, because non-professional players can have fun with a minimum amount of stress.
         - Conversely, whenever SiegeWar is configured to be "High Cost / High Reward", experience has shown that:
           - Wars often become reserved for Elite, professional-level, PVP'ers. 
           - Wars often stop altogether, because the players, who have become friends, try harder to avoid conflict, because they know that the server configuration could result in someone's server-life being effectively destroyed on defeat.
       - Settings:
         - Keep plunder to 15% or less of the expected town bank (_SiegeWar will automatically warn you if you have set it higher_).
         - Keep warchest to 7.5% or less of the expected town bank (_SiegeWar will automatically warn you if you have set it higher_).
         - Keep occupation-tax to 0.375% or less of the expected town bank (_SiegeWar will automatically warn you if you have set it higher_).
         - Keep total siege duration at about 7 hours (_much more, and the time-cost required to win becomes too high for many players_).
         - Keep keep-inventory-on-death enabled (_losing god sets is a massive defeat-cost_).
         - Keep nation-refund to about 80%.
         - Keep battle expenses low by deploying [*TownyCombat*](https://github.com/TownyAdvanced/TownyCombat), and enabling the features: "Battlefield Roles", and "Potion Transmuter".<br><br>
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
     - Shows towns on the Dynmap, with colors indicating which nation owns which town.
   - [*TownyCombat*](https://github.com/TownyAdvanced/TownyCombat)
     - Adds some nice combat features, especially Battlefield Roles (_Heavy Infantry, Medium Cavalry, Light Cavalry etc_).
   - [*TownyCultures*](https://github.com/TownyAdvanced/TownyCultures/releases)
     - Allows towns to maintain their chosen cultural affiliation, even after being captured. 
   - [*TownyResources*](https://github.com/TownyAdvanced/TownyResources)
     - Generates resources from each town
     - When a town is owned by a nation, whether voluntarily or by capture, that nation gets a cut of the resources.
