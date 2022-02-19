## :information_source: Introduction
* In *SiegeWar*, wars are decided by **Sieges**.
* A siege is a 3-day "King Of The Hill" type of battle, which takes place outside a town.
* Each siege has 2 opposing teams: **Attackers** v.s. **Defenders**. 
* The siege outcome will either be: Attacker-Win, or Defender-Win (*no draws/ties*).
* The siege outcome determines whether the town can be **Plundered** and/or **Invaded**.

## :guard::guard::guard: Assigning Military Ranks
* In *SiegeWar*, before players go into battle, kings/mayors must assign military ranks.
* Nation Ranks:
  * **Soldier** - Can gain battle points, and keeps inventory/levels (*with degrade*) when killed in nation-sieges.
  * **General** - As per soldier, but can assign nation military ranks, start/abandon/surrender sieges, and plunder/invade after victory.
  * **King (existing role)** - Same siege-permissions as General
* Town Ranks:
  * **Guard** - Can gain battle points, and keeps inventory/levels (*with degrade*) when killed in town-defence-sieges.
  * **Sheriff** - As per soldier, but can assign town military ranks.
  * **Mayor (existing role)** - Same siege-permissions as Sheriff, but also can surrender town defences.

## :fire: Starting A Siege
  - As a nation king or general, place a non-white (*& standing*) banner in the wilderness close to a town:
    - This item is called the **Siege Banner**.
    - This action will start a new siege at the town.
    - The **Siege Type** will be 'CONQUEST'. See the 'Invade Town' section below to learn about other Siege Types.
  - The attacking nation automatically deposits $20/plot into a **War Chest**:   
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
  - If enabled, complete the **SiegeCamp Minigame:** Score 50 points over the 10 minute SiegeCamp session, to successfully begin the Siege.

## :crossed_swords: Fighting A Siege
* :timer_clock: Wait for a **Battle Session** to begin:
  - Battle Sessions start every hour, at 10 past the hour (***0.7.4+***), and each one lasts 50 minutes.
  - A Battle Session must be active for players to gain **Battle Points**.
  - Each player can participate in a maximum of 5 Battle Sessions per day on weekend-days, and 2 per day on week-days: (***0.7.4+***)
    - If this limit is exceeded, the player can still enter siege-zones and kill enemy players, <br>but they cannot gain Battle Points.
    - This limit is essential to prevent 'night capping' & 'skipping school to cap'.
* :no_pedestrians: Disappear from *Dynmap*:
  - Once you enter the **Siege-Zone** (*300 block radius around the Siege-Banner*), or the besieged town, you will disappear from the *Dynmap*.
  - This feature called **Map Hiding**. Use it to your advantage, by executing military tactics (*ambushes etc.*) against your opponents.
* :100: Capture Banner: 
    - Any player allied to either team, and with military rank, is considered an **Official Siege Participant**
    - As a Official Siege Participant of military rank, move into the **Banner-Capture-Zone** (a 16 block radius around the Siege-Banner). 
    - A **Banner Capture Session** will start. 
    - You will be revealed on the Dynmap until the Banner Capture Session is finished.
    - If an enemy player enters the Banner-Capture-Zone while you are there, you will both glow.
    - If you remain alive for 7 minutes, you will Capture the Banner for your team, and will be added to the **Banner Control List**.
    - Your team will automatically gets 30 Battle Points every minute for each player on the Banner Control List. 
    - If a team steals battle control from the opposing team, the stealing team get an instant **Banner Control Reversal Bonus**, equal to twice the 
number battle points the enemy earned from capping the banner.
    - Allied nations can fully contribute to each other's banner control.
* :100: Kill Enemy Players:
    - As a player, enter the Siege-Zone and kill an enemy siege participant of military rank (*or cause them to die by any means*). 
    - 150 battle points will be awarded to your team.
    - Siege participants who die, keep their inventory/levels, but weapon/armour/tool durability, and levels, are all reduced by 20%.
    - Players who are not allied to either side, and/or are without military rank, are not considered official-siege-participants, and drop all inventory & levels when they die.
* :1st_place_medal: Win Battle: 
   - Be the team with the highest Battle Points when the current battle session ends. 
   - The winner gets their Battle Points applied to the **Siege Balance** (*added for attacker; subtracted for defender*).
   - The loser's Battle Points are lost.
* :fireworks: Win Siege: 
  - When the siege ends, if the Siege Balance is greater than zero, the attacker wins.
  - When the siege ends, if the Siege Balance is zero or less, the defender wins.
  - After the siege ends, the besieged town receives **Siege Immunity**, for x3 times the duration of the siege:
    - This immunity protects the town from further attacks.
  - After the siege ends, the besieged town also receives **Revolt Immunity** for 75% the duration of the Siege Immunity:
    - This immunity stops the town from revolting.
* :white_flag: Abandon attack: 
  - As a siege attacker, you can place an all-white banner in the wilderness close to the town to abandon the attack.
* :white_flag: Surrender defence: 
  - As a siege defender you can place an all-white banner in the wilderness close the the town to surrender the defence.

## :gift: Post-Siege Actions
* :moneybag: Plunder Town: 
   - This option is available to victorious nations
   - To execute this action, as king or general, place a chest in the wilderness close to the town.
     - This action will rob the town of $40/plot: 
     - The plunder is divided between the bank of the victorious nation, and the soldiers who contributed to the victory, at a ratio of 3:1.
     - Soldiers contributions are measured by banner control: a soldier receives exactly one share if they gain banner control at least once during a battle.
   - A plundered town cannot fall due to the money loss (it can only go 'bankrupt', preserving the town completely but blocking building/claiming/recruitment).
* :european_castle: Invade Town: 
   - This option is available to victorious attacking nations.
   - To execute this action, as a king/general, place a non-white banner in the wilderness near the town: 
     - This action will invade the town, setting the victorious nation to be its occupier.
   - The occupied town remains a full part of the home nation, with the exception of the following items:
     - On the *Dynmap*, the town colour is that of the occupier.
     - On the /n list rankings, the town is counted as belonging to the occupier.
     - For nation bonus plot calculation, the town is counted as belonging to the occupier.
     - Any Towny Influence the town emits, is for the occupier. (This relates to nearby Peaceful Towns).
     - 50% of Town Resources go to the occupier, if the recommended [Towny Resources](https://github.com/TownyAdvanced/TownyResources) plugin is installed.       
   - Occupation-Related Siege Types:
     - Occupied towns can free themselves from occupation via a :farmer: **Revolt Siege**:
       - As a mayor, must place a non-white banner outside the town. 
       - If the town wins, the occupation will be removed.
       - If the town loses, the occupier can plunder.
     - A nation opposed to the occupier can free the town from occupation via a :statue_of_liberty: **Liberation Siege**. 
       - As a king/general from that nation, place a non-white banner outside the town.
       - If the Liberator wins, the occupation will be removed. The Liberator can (optionally) plunder and/or invade.
       - If the Liberator looses, the occupier can plunder and/or invade.
     - The occupying nation can attempt to stamp out rebellion via a :boot: **Suppression siege**. 
       - As a king/general from the occupying nation, place a non-white banner outside the town.
       - If the occupier wins, they can plunder and/or invade, and the revolt timer is reset.
       - If the occupier loses, the occupation is removed.

## :keyboard: Player Commands
* :information_source: View Information:
  - Guidebook - `/sw guide` - Opens a book which explains how SiegeWar works, with precise values reflecting the server's SiegeWar configuration file.
  - Siege - `/sw hud [town name]` - Toggle a HUD on/off, to monitor the progress of a particular siege.
  - Town - `/t` or `/t here` or `/t [town name]` - View detailed information about the siege on the town (if any).
  - Nation - `/n [nation name]` - View the list of sieges the nation is involved in (if any).
* :information_source: Configure Personal Preferences: 
  - `/sw preference bossbar on|off` - Toggle the bossbars on and off.
  - `/sw preference beacon on|off` - Toggle the beacon beam on and off.
* :shield:  Assign Military Ranks:
  - Town - `/t rank add [player name] [rank]` - As a mayor, assign `guard` & `sheriff` ranks. As a sheriff, assign `guard` ranks. Guards, sheriffs, and mayors can gain Battle Points if the town is sieged. Mayors can also execute siege surrenders.
  - Nation - `/n rank add [player name] [rank]` - As a king, assign any nation military rank e.g. `private`, `sergeant`, `lieutenant`, `captain`, `major`, `colonel`, or `general`. As a general, assign any of these except `general`. The king, or any soldier, can gain Battle Points in nation/ally sieges. Kings and generals can also execute siege attacks/abandons/invasions/plunders.
* :money_with_wings: Pay Soldiers: 
  - `/sw nation paysoldiers <amount>` - As a king, make a military salary payment to your soldiers. Each soldier receives a share of the money, based on their military rank.
* :dollar: Collect Military Income: 
  - `/sw collect` - As a soldier, collect any income due to you from:
    - Plunder
    - Military Salary
* :peace_symbol: Manage Occupation Peacefully:
  - `/sw nation removeoccupation <town>` - As a king, peacefully remove your nation's occupation of a town.
  - `/sw nation transferoccupation <town> <nation>` - As a king, invite another nation to peacefully occupy a town which you currently occupy.
  - `/sw town inviteoccupation <nation>` - As a mayor, invite a nation to peacefully occupy your town.
* :peace_symbol: Make Town Peaceful
  - ***See page history if you wish to find out how this mechanic worked before 0.7.4***
  - `/t toggle peaceful` - As a mayor, declare your town to be peaceful. The peaceful state will be confirmed in 5 days (2 if the town is new).
    - *Advantage*
      - Town becomes immune to siege attack.
    - *Disadvantages*
      - Town cannot move homeblock.
      - Residents cannot receive nation-military ranks. 
      - Residents are afflicted by war sickness if they enter a Siege-Zone. 
      - Town becomes vulnerable to being **Subverted** by nearby nations.
    - *Player Actions*
      - :peace_symbol: Subvert Peaceful Town
        - As a nation king or general, place a non-white banner outside a peaceful town.
        - This action will succeed if the king's nation is the top source of **Towny-Influence** on the town.
        - Peaceful towns are affected by Towny-Influence in a 1500 block radius.
        - Towny-Influence is generated by towns which are:
          - In a nation or occupied (occupied towns generate Towny-Influence for the occupier)
          - Not ruined
          - Not peaceful 
          - Not sieged
        - If the action succeeds, the peaceful towns gets Subverted i.e. instant occupation.
      - :peace_symbol: Peacefully Revolt
        - As a mayor of an occupied peaceful town, place a non-white banner outside the town.
        - This action will succeed if the town occupier has zero Towny-Influence on the town.
        - If the action succeeds, the peaceful towns **Peacefully Revolts** i.e. instant de-occupation.
* :peace_symbol: Make Town Not-Peaceful:
  - `/t toggle peaceful` - As a mayor, declare your town to be not-peaceful. The not-peaceful state will be confirmed in 5 days (2 if the town is new).
  - Effects:
    - Peacefulness & all its effects will be removed.
    - Any occupier the town had, prior to turning peaceful, will be restored.

## :keyboard: Admin Commands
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

## :point_down: Admin Guide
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

## :point_down: Moderator Guide 
1. Mitigate Siege-Zone-Grief
   - With siegewar, a small wilderness area next to each besieged town will become an intense battleground.
   - Be prepared for this, and have rules in place before the system is enabled.
   - Example: "Only moderate-size functional military constructions are allowed in the Siege-Zone (forts, ramps, obstruction etc.). No block changes for other reasons."
2. Mitigate Fall traps
   - Fall Traps are very deep pits, typically where an enemy is lured to their deaths. 
   - These traps can ruin battles, because they take away from face to face (or arrow to face) combat, and can stop attackers escaping if placed in town claims.
   - To mitigate these tactics, do one or both of the following: 
     - Create a moderated rule banning fall traps e.g. "no pits more than 5 blocks deep in the Siege-Zone".
     - Enable the `war.siege.switches.trap_warfare_mitigation_enabled` config setting, in combination with a moderated rule banning trap creation *before* placing the siege banner.
     - Use a 3rd party plugin to nerf knockback (very effective).
3. Prevent Town-Claim-Surrounding
   - A town has complete immunity if it gets completely surrounded by the claims of another town.
   - Have rules in place to prevent this before the system is enabled
   - Example: "If you wish to surround a town with another town, the inner one must be peaceful."
4. Prevent inaccessible sieges
   - The siege attacker might try to place the banner on a high sky-platform, or deep underground.
   - Also, for revolt and liberation sieges, the attacker may may be friends with the town, so they might try to place the siege banner in an unfair location (e.g. in a walled off wilderness area inside the town).
   - Have rules in place to ensure players always place siege banners in fair & accessible locations
5. Consider allowing for siege observers
   - Some players may wish to passively observe sieges (e.g. players with online news organizations).
   - In cases where the native *Minecraft* **Spectate** option is not feasible, *SiegeWar* provides a less-OP option, called **Battlefield Observers** - see config file for more details.
6. Know the basics of the system
   - Be familiar with the basic features, actions, and commands of the system, as detailed in this user-guide.
7. Be aware of common issues
   - If system usability issue are encountered, then before requesting discord support or logging a ticket on the github issues board, consult the [FAQ](https://github.com/TownyAdvanced/SiegeWar/wiki/Siege-War-FAQ).

## :information_source: NOTE ON SPECIFIC VALUES IN THIS GUIDE
- Any specific values on this page (e.g. 30%, 2, 70)  are just defaults - Almost all values can be modified in the SiegeWar config.yml file, to suit individual servers.