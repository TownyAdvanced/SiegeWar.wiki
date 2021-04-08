## FEATURES 
* Sieges
  * Siege War allows attacks known as **Sieges**.
  * A siege starts when a player places a coloured banner (the **Siege Banner**) outside a town.
  * Sieges last 3 days (max)
    - This duration is important to allow players enough time to respond to siege attacks, especially casual & cross-timezone players.
  * During a siege:
    - Town structures & stored items remain safe (because the only perm which changes is PVP).
    - The town is subject to some negative affects.
       - No claiming/unclaiming.
       - No recruiting.
       - Only residents can spawn/teleport into the town.
       - PVP forced on.
    - If a nation town is attacked, the nation itself is subject to some negative effects also:
       - Nation: Cannot add new towns
       - Nation Towns:
         - No claiming/unclaiming.
         - No recruiting.
         - TP block (will be removed in 0.3.6)
         - PVP forced on. (will be removed for peaceful towns in 0.3.6)
  * Sieges can be ended early, if the attacker Abandons, or the defender Surrenders. 
* Battles
  * Players win sieges by winning **Battles**.
  * For a Battle to start, a **Battle Session** must be active. Battle sessions start at 10 minutes past the hour, and last 50 minutes.
  * Once players start to contest a siege, a Battle starts.
  * Players gain **Battle Points** by holding the ground within 16 blocks of the Siege Banner (the **Timed Point Zone**), and/or by killing enemy soldiers within 150 blocks of the Siege Banner (the **Siege Zone**).
    - Allied nations can fully contribute to each other's sieges.
    - If a soldier dies in the Siege Zone, their items are kept but weapon/armour/tool durability is degraded by 20%. 
  * When a Battle Session Ends:
    - The team with the highest Battle Points wins the Battle
    - Then their Battle Points are applied to the **Siege Balance** (added for attacker; subtracted for defender).
    - Then Battle Points and Banner Control are wiped, and blocked, for the next 10 minutes (so everybody can take break from fighting).
* Determining the siege winner
   - The siege winner is determined when the siege ends.
   - If the Siege Balance is positive, the attacker wins the siege.
   - If the Siege Balance is zero or negative, the defender wins the siege.
* Invasion & Plunder
   - If a nation wins a siege, it might be possible to Invade and/or Plunder.
   - Invade:
     - This option is available in Conquest and Liberation sieges, if the attacker wins
     - By invading, a nation becomes the occupier of the town.
     - The town remains as a full part of the home nation, with the exception of the following areas, where it is counted as part of the occupying nation:       
       - bonus plots contributions
       - /n list rankings
       - dynmap town colour
       - guardian town effects
   - Plunder:
     - This option is available in Conquest, Liberation, & Suppression sieges, if the attacker wins.
     - This option is available in Revolt siege, if the defender wins.
     - Plunder transfers money from the town to its opponent nation.
     - A plundered town cannot fall due to the money loss (it can only go 'bankrupt', preserving the town completely but blocking building/claiming/recruitment).
* Post-Siege Immunities:
  - The besieged town receives siege immunity, for x3 times the duration of the siege
  - If a nation town was attacked, all home towns of that nation receive siege immunity, equal to 50% of the above. 
  - The besieged town receives revolt immunity for 75% the duration of the siege immunity
* Soldier Income Sources:
  - For each plunder, every soldier in the victorious army will receive a share based on how much they contributed to the siege.
  - If the nation decides to make a military salary payment, every soldier in the nation will receive a share based on their military rank.
* Peacefulness:
  * Peaceful Towns can opt out of war. 
    - By toggling peaceful, a town receives immunity from siege attacks. 
    - In return, the town can get **peacefully occupied**, and its residents suffer from **war sickness** if they approach any siege zone.
  * Peaceful Nations can opt out of war. 
    - By toggling peaceful in all its towns, a nation can go completely peaceful.

## ACTIONS 
* **Map Sneak** - To disappear from the dynmap, for military stealth tactics or even just resource gathering, 'Dual Yield' any of the following: 2 diamond swords, 2 diamond axes, 2 diamond shovels, or 2 bows. This is particularly useful if your server does not allow invisibility potions, or just as a cheaper option.
* Start Siege - Place a coloured banner in the wilderness close to a town. 
  - This action will start a new siege at the town.
  - The type of siege depends on the scenario:
    - Enemy king outside unoccupied town - **Conquest**.
    - King outside occupied town - **Liberation**.
    - Town mayor outside occupied town - **Revolt**. 
    - King outside a town the nation occupies - **Suppression**.  
  - In all sieges except Revolt, the attacker deposits $20/plot into a **War Chest**, which will be automatically recovered by the siege winner. 
  - Each nation can have a maximum of 3 attack sieges at any one time.
  - New towns, recently besieged towns, and Peaceful Towns cannot be attacked.
  - While under siege, a town has PVP forced-on, cannot recruit new residents, cannot claim/unclaim land, and only residents can spawn there.
* Get Battle Points: 
  - Enemy Deaths 
    - As an attacker or defender, kill enemy players of military rank within the siege zone (150 block radius around the siege-banner). 
    - Each death gives 150 Battle Points.
  - **Banner Control** 
    - As a military-ranked attacked or defender, gain banner control for your side by remaining alive and within the timed point zone (16 block radius around the siege-banner) for 7 minutes. 
    - This is a **Banner Control Session**. 
    - All enemy players must be cleared from the area for the session to succeed. 
    - Multiple players can use the same method to get onto the **Banner Control List**. 
    - Your team will automatically gets 30 Battle Points every minute for each player on the list. 
    - If a team steals battle control from the opposing team, the stealing team get an instant **Banner Control Reversal Bonus**, equal to twice the number battle points the enemy earned from capping the banner.
* Win Battle - Be the team with the highest Battle Points when the current battle session ends. 
   - The winner gets their Battle Points applied to the Siege Balance (added for attacker; subtracted for defender).
   - The loser's Battle Points are lost.
* Win Siege - When the **Siege Victory Timer** hits 0:
  - If the Siege Balance is negative, the defender wins.
  - If the Siege Balance is positive, the attacker wins.
* Plunder town - As a nation king or general, after the siege is won, place a chest in the wilderness close to the town.
  - This action will rob the town of $40/plot. 
  - The plunder is divided between the nation bank, and the soldiers who contributed to the attack, at a ratio of 3:1
  - Soldiers contributions are measured by banner control - a soldier receives exactly one share if they gain banner control at least once during a battle.
* Invade town - As a siege-winning king/general, place a coloured banner in the wilderness close to the town. 
  - This action will invade the town, setting the nation to be its occupier.
* Abandon attack - As a siege attacker (king/general/mayor, depending on siege type), place an all-white banner in the wilderness close to the town.
* Surrender town - As a siege defender (king/general/mayor, depending on siege type), place an all-white banner in the wilderness close the the town.

## PLAYER COMMANDS
* View Information:
  - Siege - `/sw hud [town name]` - Toggle a convenient HUD on/off, to monitor the progress of a particular siege.
  - Town - `/t` or `/t here` or `/t [town name]` - Check if the given town is under siege, and view detailed information about the siege (if any).
  - Nation - `/n [nation name]` - View a list of all sieges the given nation is involved in (if any).
* Assign Military Ranks:
  - Town - `/t rank add [player name] [rank]` - As a mayor, assign `guard` & `sheriff` ranks. As a sheriff, assign `guard` ranks. Guards, sheriffs, and mayors can gain Battle Points if the town is sieged. Mayors can also execute siege surrenders.
  - Nation - `/n rank add [player name] [rank]` - As a king, assign any nation military rank e.g. `private`, `sergeant`, `lieutenant`, `captain`, `major`, `colonel`, or `general`. As a general, assign any of these except `general`. The king, or any soldier, can gain Battle Points in nation/ally sieges. Kings and generals can also execute siege attacks/abandons/invasions/plunders.
* Release a Town from Occupation - `\sw nation release <townname>` - As a king, release a foreign town from occupation.
* Pay Soldiers - `/sw nation paysoldiers <amount>` - As a king, make a military salary payment to your soldiers. Each soldier receives a share of the money, based on their military rank.
* Collect Military Income - `/sw collect` - As a soldier, collect any income due to you from:
  - Plunder
  - Military Salary
* Ruin a Town - `/t delete` - As a mayor, deny your town to an invader. Your town will enter a ruined state for 3 days, after which full deletion occurs. In this state, all perm protections are disabled.
  - Reclaim Town - `/t reclaim` - As a resident, if your town falls into ruin, then after 24 hrs. have passed, reclaim it and become mayor.
* Collect Nation Refund - `/sw collect` - As a king, if your nation gets deleted for any reason, including capture of your last town, you will be refunded(80%) of the initial setup cost. This command collects that refund.
* Make a Town Peaceful - `/t toggle peaceful` - As a mayor, declare your town to be peaceful. The status will be confirmed in 5 days (or 2 if the town is new). 
  - Advantages:
    - The town is immune to sieges
  - Disadvantages:
    - Residents are afflicted by war sickness if they enter a siege zone. 
    - Residents cannot receive nation-military ranks. 
    - The town may get peacefully occupied, using the following rules:
      - Multiple towns in the game-world can serve as **Guardian Towns**. 
      - A town qualifies as a Guardian Town if it:
        - Is not peaceful.
        - Is not sieged.
        - Has a home nation OR occupier nation.
        - Is within 75 townblocks of the peaceful town.
        - Has 30 plots or more. 
      - At any gameworld location, the nation of the largest guardian town with an influence is known as the **prevailing nation**. 
      - If there is no prevailing nation - the town will not be occupied.
      - If the town is nationless - the town will be peacefully occupied by the prevailing nation.
      - If the prevailing nation is the town's home nation - the town will not be occupied.
      - If the prevailing nation is an enemy of the town's home nation - the town will be peacefully occupied.
* Make a Town Not-Peaceful - `/t toggle peaceful` - As a mayor, declare your town to be not-peaceful. The status will be confirmed in 5 days (or 2 if the town is new). 
  - This command will remove peacefulness & all its effects
  - Note 1 - Changing to non-peaceful will not remove any current occupation
  - Note 2 - When a town changes to non-peaceful, any occupier it had prior to the peacefulness is restored.
    Thus the feature cannot be used to 'wash away' occupation without a fight (i.e. by toggling peaceful then non-peaceful).

## ADMIN COMMANDS
* Reload the SiegeWar config & language files - `/swa reload`.
* Set siege immunities - `/swa immuity [alltowns/nation/town] ...`
* End a siege (Siege ends, and winner is decided by current Siege Balance) - `/swa siege [town name] end`.
* Remove a siege (Siege is removed with no winner) - `/swa siege [town_name] remove`
* Set Siege Balance - `/swa siege [town name] setbalance [balance]`.
* Set the siege plundered flag - `/swa siege[town name] setplundered [true/false]`.
* Set the siege captured flag - `/swa town [town name] setcaptured [true/false]`.
* Set a town occupier - `swa town [town name] setoccupier [nation name]`.
* Remove a town occupier - `swa town [town name] removeoccupier`.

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
   - For both revolt and liberation sieges, the attacker may be either the town itself, or friendly to the town.
   - Thus the attacker can technically choose a very inaccessible siege location (e.g. in the middle of a walled town).
   - Have rules in place to prevent this.
5. Know the basics of the system
   - Be familiar with the basic features, actions, and commands of the system, as detailed in this user-guide.
6. Be aware of common issues
   - If system usability issue are encountered, then before requesting discord support or logging a ticket on the github issues board, consult the [FAQ](https://github.com/TownyAdvanced/SiegeWar/wiki/Siege-War-FAQ).

### NOTE ON VALUES SHOWN IN THIS GUIDE
- Any specific values shown on this page (e.g. 30%, 2, 70)  are just defaults - Almost all values can be modified in the config.yml file, to suit individual servers.