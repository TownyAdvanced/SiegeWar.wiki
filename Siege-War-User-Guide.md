## PLAYER ACTIONS 
* :world_map: Disappear from *Dynmap*:
  - No sensible war system continually reveals the positions of enemy armies to each other.
    - This is common sense, and critical to even basic military tactics.
    - Examples: *Call of Duty*, *Battlefield*, *The Total War Series*, *The Civilization Series*, *Dota*, *Warcraft* etc.
  - Unfortunately the vanilla *Dynmap* plugin ships with a feature of everyone seeing each other nearly all the time.
    - This might be acceptable on exclusively peaceful servers, but has no place on servers which want to deliver a great war experience.
  - *SiegeWar* patches the issue with **Map-Hiding**:
    - Players disappear from the *Dynmap* whenever they are in the wilderness, a besieged town, or a ruined town.
    - At all other times (e.g. in most towns, whether outside or inside), their positions are always shown on the *Dynmap*.
  - If a server is concerned at potential loss of usability, for players accustomed to navigating exclusively by *Dynmap*, remember that:
    - Minecraft comes with multiple alternative, more immersive, navigational tools, e.g. compasses, paper maps, and simply looking at the terrain, such as towns, coastlines, and mountains.
    - Player's can still quickly establish their exact positions for navigation, by first pressing F3 to get their exact co-ordinates, and then finding those co-ordinates by simply hovering their mouse over the *Dynmap*.
* :fire: Start Siege: 
  - Place a non-white standing banner in the wilderness close to a town. 
    - This item is called the **Siege Banner**.
    - It cannot be destroyed until the siege ends.
    - This action will start a new siege at the town.
  - The type of siege depends on the scenario:
    - King/general outside foreign unoccupied town - **Conquest**.
    - King/General outside foreign town occupied by another nation - **Liberation**.
    - King/General outside foreign town already occupied by the nation - **Suppression**.  
    - Mayor outside their own occupied town - **Revolt**. 
  - In all sieges except Revolt, the attacking nation automatically deposits $20/plot into a **War Chest**:   
    - The War Chest will later be automatically recovered by the eventual winner of the siege.
  - Some restrictions apply to the besieged town:
    - PVP is forced on.
    - Only residents can spawn/teleport into the town.
    - The town cannot recruit new residents.
    - The town cannot claim/unclaim land.
    - The town cannot move its homeblock.
  - Some restrictions apply to the wilderness around the Siege Banner:
    - No obsidian or ice placement.
    - No lava or water bucket usage.
    - TNT & TNT minecarts will not explode.
  - Each nation can have a maximum of 3 attack sieges at any one time.
- :timer_clock: Wait for a **Battle Session** to begin:
  - Only while a battle session is active, can **Battle Points** be gained.
  - Battle Sessions start on weekdays at 19:10 and 21:10 UTC.
  - Battle Sessions start on weekends at 12:10, 14:10, 16:10, 18:10, and 20:10 UTC.
  - Battle Sessions last 50 minutes.
* :crossed_swords: Fight: 
  - Kill Enemy Players:
    - The **Siege Zone** is a 150 block radius around the Siege Banner.
    - Whenever a siege participant of military rank dies in the Siege Zone (regardless of cause), 150 battle points are awarded to the opposing side.
    - Dead players keep their level and inventory, but their weapon/armour/tool durability is degraded by 20%. 
  - Gain **Banner Control**: 
    - The **Timed Point Zone** is a 16 block radius around the Siege Banner.
    - As a siege participant of military rank, move into the timed point zone. A **Banner Control Session** will start
    - You will be revealed on the Dynmap for the duration of the Banner Control Session.
    - If an enemy player enters the Timed Point Zone while you are in a Banner Control Session, you will glow.
    - If you remain alive and still within the Timed Point Zone, for 7 minutes, you will gain **Banner Control** for your side, or be added to the **Banner Control List**.
    - Your team will automatically gets 30 Battle Points every minute for each player on the Banner Control List. 
    - If a team steals battle control from the opposing team, the stealing team get an instant **Banner Control Reversal Bonus**, equal to twice the 
number battle points the enemy earned from capping the banner.
    - Allied nations can fully contribute to each other's banner control.
* :1st_place_medal: Win Battle: 
   - Be the team with the highest Battle Points when the current battle session ends. 
   - The winner gets their Battle Points applied to the **Siege Balance** (added for attacker; subtracted for defender).
   - The loser's Battle Points are lost.
* :fireworks: Win Siege: 
  - Each siege lasts a maximum of 3 days, but this duration can be cut short if the attacker abandons, or the defender surrenders.
  - When the siege ends, if the Siege Balance is greater than zero, the attacker wins.
  - When the siege ends, if the Siege Balance is zero or less, the defender wins.
  - After the siege ends, the besieged town receives **Siege Immunity**, for x3 times the duration of the siege:
    - This immunity protects the town from further attacks.
  - After the siege ends, the besieged town also receives **Revolt Immunity** for 75% the duration of the Siege Immunity:
    - This immunity stops the town from revolting.
- :moneybag: Plunder town: 
   - This option is available to:
     - Victorious attacking nations, in Conquest, Liberation, & Suppression sieges.
     - Victorious defending nations, in Revolt sieges.
   - To execute this action, as king or general, place a chest in the wilderness close to the town.
     - This action will rob the town of $40/plot: 
     - The plunder is divided between the bank of the victorious nation, and the soldiers who contributed to the victory, at a ratio of 3:1.
     - Soldiers contributions are measured by banner control: a soldier receives exactly one share if they gain banner control at least once during a battle.
   - A plundered town cannot fall due to the money loss (it can only go 'bankrupt', preserving the town completely but blocking building/claiming/recruitment).
* :guard: Invade town: 
   - This option is available to victorious attacking nations, in Conquest and Liberation sieges.
   - To execute this action, as a king/general, place a non-white banner in the wilderness close to the town: 
     - This action will invade the town, setting the victorious nation to be its occupier.
   - The occupied town remains a full part of the home nation, with the exception of the following areas, where it is counted as part of the occupying nation:
     - 50% of Town Resources, if the recommended [Towny Resources](https://github.com/TownyAdvanced/TownyResources) plugin is installed.       
     - Bonus plots contributions.
     - *Dynmap* town colour.
     - Guardian town effects.
     - /n list rankings.
- :white_flag: Abandon attack: 
  - As a siege attacker (king/general/mayor, depending on siege type), place an all-white banner in the wilderness close to the town.
* :white_flag: Surrender town: 
  - As a siege defender (king/general/mayor, depending on siege type), place an all-white banner in the wilderness close the the town.
* :camera_flash: Report on Conflicts:
  - The players who observer conflicts, and often write relevant journalistic pieces, are **Battlefield Reporters**
  - Siege-War gives special protections to Battlefield Reporters:
    - First, server staff decide via some process, which players are to be designated as official Battlefield Reporters.
    - Then, server staff assign to such players the permission of `siegewar.battlefield.reporter`
    - The selected players are now official Battlefield Reporters, and receive the following effects:
      - Benefits:
        - Notifications from all sieges. (e.g. deaths, banner control etc.)
        - In siegezone, immune to damage.
        - In siegezone, immune to war nausea.
      - Restrictions
        - Cannot get banner control.
        - In siegezone, cannot damage other players.
        - In siegezone, thrown splash/lingering potions have no effect.
        - In siegezone, any inventory is dropped & scattered on each SW tick.

## PLAYER COMMANDS
* :information_source: View Information:
  - Guidebook - `/sw guide` - Opens a book which explains how SiegeWar works, with precise values reflecting the server's SiegeWar configuration file.
  - Siege - `/sw hud [town name]` - Toggle a HUD on/off, to monitor the progress of a particular siege.
  - Town - `/t` or `/t here` or `/t [town name]` - View detailed information about the siege on the town (if any).
  - Nation - `/n [nation name]` - View the list of sieges the nation is involved in (if any).
* :shield:  Assign Military Ranks:
  - Town - `/t rank add [player name] [rank]` - As a mayor, assign `guard` & `sheriff` ranks. As a sheriff, assign `guard` ranks. Guards, sheriffs, and mayors can gain Battle Points if the town is sieged. Mayors can also execute siege surrenders.
  - Nation - `/n rank add [player name] [rank]` - As a king, assign any nation military rank e.g. `private`, `sergeant`, `lieutenant`, `captain`, `major`, `colonel`, or `general`. As a general, assign any of these except `general`. The king, or any soldier, can gain Battle Points in nation/ally sieges. Kings and generals can also execute siege attacks/abandons/invasions/plunders.
* :money_with_wings: Pay Soldiers: 
  - `/sw nation paysoldiers <amount>` - As a king, make a military salary payment to your soldiers. Each soldier receives a share of the money, based on their military rank.
* :dollar: Collect Military Income: 
  - `/sw collect` - As a soldier, collect any income due to you from:
    - Plunder
    - Military Salary
* :dollar: Collect Nation Refund: 
  - `/sw collect` - As a king, if your nation gets deleted for any reason, including capture of your last town, you will be refunded(80%) of the initial setup cost. This command collects that refund.
* :peace_symbol: Manage Occupation Peacefully:
  - `/sw nation removeoccupation <town>` - As a king, peacefully remove your nation's occupation of a town.
  - `/sw nation transferoccupation <town> <nation>` - As a king, invite another nation to peacefully occupy a town which you currently occupy.
  - `/sw town inviteoccupation <nation>` - As a mayor, invite a nation to peacefully occupy your town.
* :peace_symbol: Make town peaceful
  - `/t toggle peaceful` - As a mayor, declare your town to be peaceful. This status will give your town complete immunity to siege attack, in exchange for a number of disadvantages.
  - Confirmation Time:
    - The status will be confirmed in 5 days (or 2 if the town is new). 
  - Advantages:
    - The town is immune to sieges
  - Disadvantages:
    - Town cannot move homeblock.
    - Residents cannot receive nation-military ranks. 
    - Residents are afflicted by war sickness if they enter a siege zone. 
    - The town might get **peacefully occupied**, using the following rules:
```
      1. For each peaceful town, every **guardian town** within 75 townblocks exerts a **power-influence** on the peaceful town.
	 - A guardian town is defined as a non-peaceful nation town of size 30 townblocks (configurable) or more.
	 - An occupied guardian town exerts influence for its occupier, not for its home nation.
	 - The strength of influence from any guardian town equals its number of townblocks.
      
      2. If the peaceful town has a nation, the influences of the home nation & foreign enemy nations are greatly amplified, 
         such that they will always be stronger than the influences of foreign non-enemy nations.
      
      3. Possible Outcomes:
	 A. If there are zero power-influences on the peaceful town, the town will become unoccupied.
	 B. If the strongest power-influence belongs to the peaceful town's home nation, the town will become unoccupied.
	 C. If the strongest power-influence belongs to a foreign nation, the town will become peacefully occupied by that nation.
```
* :peace_symbol: Make Town Not-Peaceful:
  - `/t toggle peaceful` - As a mayor, declare your town to be not-peaceful. 
  - Confirmation Time:
    - The status will be confirmed in 5 days (or 2 if the town is new). 
  - Effects:
    - Peacefulness & all its effects will be removed.
    - Occupation will NOT be removed.
    - Any occupier the town had, prior to turning peaceful, will be restored.
* :peace_symbol: Manage Nation Peacefulness
  - If all towns in a nation are Peaceful, the nation is considered to be Peaceful.

## ADMIN COMMANDS
* Reload the SiegeWar config & language files - `/swa reload`.
* Set siege immunities - `/swa siegeimmuity [alltowns/nation/town] ...`
* Set revolt immunities - `/swa revoltimmuity [alltowns/nation/town] ...`
* End a siege (Siege ends, and winner is decided by current Siege Balance) - `/swa siege [town name] end`.
* Remove a siege (Siege is removed with no winner) - `/swa siege [town_name] remove`
* Set Siege Balance - `/swa siege [town name] setbalance [balance]`.
* Set the siege plundered flag - `/swa siege[town name] setplundered [true/false]`.
* Set the siege captured flag - `/swa town [town name] setcaptured [true/false]`.
* Set a town occupier - `/swa town [town name] setoccupier [nation name]`.
* Remove a town occupier - `/swa town [town name] removeoccupier`.

## ADMIN GUIDE
1. Follow the Installation Guide
   - Follow the [Installation Guide](https://github.com/TownyAdvanced/SiegeWar/wiki/Siege-War-Installation) carefully.
2. Manage Rollout 
   - Give players a few days to prepare before enabling the system fully.
   - This could be done by dropping in the plugin, then using the admin command to set the siege-immunity-times of all towns to a few days, allowing players to setup military ranks or toggle peaceful etc.
3. Try to schedule the start of server downtimes for when there is no battle session in effect. 
4. Know the basics of the system
   - Be familiar with the basic features, actions, and commands of the system, as detailed in the this user-guide.
5. Be aware of common issues
   - If system usability issue are encountered, then before requesting discord support or logging a ticket on the github issues board, consult the [FAQ](https://github.com/TownyAdvanced/SiegeWar/wiki/Siege-War-FAQ).

## MODERATOR GUIDE 
1. Mitigate Siege-Zone-Grief
   - With siegewar, a small wilderness area next to each besieged town will become an intense battleground.
   - Be prepared for this, and have rules in place before the system is enabled.
   - Example: "Only moderate-size functional military constructions are allowed in the siegezone (forts, ramps, obstruction etc.). No block changes for other reasons."
2. Mitigate Fall traps
   - Fall Traps are very deep pits, typically where an enemy is lured to their deaths. 
   - These traps can ruin battles, because they take away from face to face (or arrow to face) combat, and can stop attackers escaping if placed in town claims.
   - To mitigate these tactics, do one or both of the following: 
     - Create a moderated rule banning fall traps e.g. "no pits more than 5 blocks deep in the siegezone".
     - Enable the `war.siege.switches.trap_warfare_mitigation_enabled` config setting, in combination with a moderated rule banning trap creation *before* placing the siege banner.
3. Prevent Town-Claim-Surrounding
   - A town has complete immunity if it gets completely surrounded by the claims of another town.
   - Have rules in place to prevent this before the system is enabled
   - Example: "If you wish to surround a town with another town, the inner one must be peaceful."
4. Prevent inaccessible attack sieges
   - For both revolt and liberation sieges, the attacker may be either the town itself, or a friend of the town.
   - Thus the attacker can technically choose a very inaccessible siege location (e.g. in the middle of a walled town).
   - Have rules in place to prevent this.
5. Know the basics of the system
   - Be familiar with the basic features, actions, and commands of the system, as detailed in this user-guide.
6. Be aware of common issues
   - If system usability issue are encountered, then before requesting discord support or logging a ticket on the github issues board, consult the [FAQ](https://github.com/TownyAdvanced/SiegeWar/wiki/Siege-War-FAQ).

### NOTE ON SPECIFIC VALUES IN THIS GUIDE
- Any specific values on this page (e.g. 30%, 2, 70)  are just defaults - Almost all values can be modified in the SiegeWar config.yml file, to suit individual servers.