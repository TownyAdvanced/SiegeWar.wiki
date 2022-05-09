## :information_source: Overview
* :earth_africa: In *SiegeWar*, the general purpose of wars is geopolitical domination.
  * The top 7 nations receive awards of money and Artefacts.
* :crossed_swords: Wars are decided by **Sieges**:
  * A siege is a 3-day "King Of The Hill" battle, which takes place outside a town.
* :men_wrestling: Each siege has 2 opposing teams:
  * **Attackers**: Usually an attacking nation + its allies
  * **Defenders**: Usually a defending town + its nation + its allies.
* :game_die: Depending on which team wins the siege, **Plunder** and/or **Invasion** of the town may be possible.

## :earth_africa: Plan for a Global Domination Award ***(0.7.15+)***
* :muscle: Rise through the nation ranks:
  - As a king, if you conquer and invade a town via a Siege, that town is counted as part of your nation for the purposes of these awards.
* :crown: Become one of the top 7 nations on the server:
  - If your nation achieves this objective (*use `/n list` to check*), it will be due for a **Global Domination Award**.
* :medal_sports: Collect a Global Domination Award:
  - These awards are granted every Saturday, on Towny-New-Day.
  - Each award comes with money, and a few overpowered, non-repairable, magical items known as **Artefacts**.
    - The money goes into your nation bank.
    - The Artefacts are deposited into chests at your capital homeblock.
    - Chests marked with "Artefacts" or "Artifacts" will be preferred.
  - Higher placed nations receive more money and more+better Artefacts.

## :shield: Assign Military Ranks
* :point_right: Before players go to war, kings/mayors must assign military ranks.
* :guard: Nation Ranks:
  * **Private, Sergeant, Lieutenant, Captain, Major, Colonel,  (*new roles*)** - Can gain Battle Points.
  * **General (*new role*)** - Can do everything the above ranks can, plus can assign nation military ranks, start/abandon/surrender sieges, and plunder/invade after victory.
  * **King** - Same permissions as General
* :guard: Town Ranks:
  * **Guard (*new role*)** - Can gain battle points.
  * **Sheriff** - As above, plus can assign town military ranks.
  * **Mayor** - As above, plus can start revolts, and surrender town defences.

## :fire: Start a Siege
  - :triangular_flag_on_post: As a nation king or general, place a non-white banner (the **Siege Banner**) in the wilderness close to a town:
    - This action will start a new siege at the town.
    - The **Siege Type** will be 'CONQUEST'. See the 'Invade Town' section below to learn about other Siege Types.
    - Each nation can have a maximum of 3 offensive sieges at any one time.
  - :moneybag: The nation deposits $20/plot into a **War Chest**:   
    - This money will be automatically recovered later, by the eventual winner of the siege.
  - :person_fencing: PVP is force-enabled in a 300 block radius around the Siege Banner (the **Siege Zone**) (***0.7.9+***). 
  - :tent: If enabled, complete the **SiegeAssembly Minigame:** Score 50 points over 10 minutes, to successfully begin the Siege.

## :crossed_swords: Fight a Siege
* :timer_clock: Wait for a **Battle Session** to begin:
  - A Battle Session must be active for players to gain **Battle Points**.
  - Battle Sessions start every hour, at 10 past the hour (***0.7.4+***), and each one lasts 50 minutes.
* :100: Capture Banner: 
    - As a **Official Siege Participant** (*a military-ranked member of one of the teams*), walk into the **Banner Capture Zone** (a 16 block radius around the Siege-Banner). A **Banner Capture Session** will start. 
    - Remain alive for 7 minutes, then you will Capture the Banner for your team, and will be added to the **Banner Control List**.
    - Your team will automatically get 30 Battle Points each minute for each player on the Banner Control List. 
    - If a team steals battle control from the enemy team, this is called a **Banner Control Reversal**, and the reversing team has their base timed-point-generation rate multiplied 3. (***0.7.10***)
    - Each player is limited in how many Battle Sessions they can cap-at each day: 3 on Weekdays, 6 on Weekend-days. (***0.7.12***)
* :100: Kill Enemy Players:
    - As a soldier in the Siege-Zone, kill an enemy Official Siege Participant of military rank, for a reward of 150 Battle Points.
* :gorilla: Win Battle: 
   - When the Battle Session ends:
     - The team with the best Battle Points score is declared the battle-winner.
     - Both teams get their battle points applied to the **Siege Balance**.
   - The Siege Balance is capped on either end, at -20,000 and +20,000. (***0.7.8+***)
* :fireworks: Win Siege: 
  - When the siege ends:
    - If the Siege Balance is greater than zero, the attacker is declared the siege-winner, otherwise the defender is declared the siege-winner.
    - The besieged town receives **Siege Immunity**, for x3 times the duration of the siege. Sumiege immunity protects the town from further attacks.
    - The besieged town also receives **Revolt Immunity** for 75% the duration of the Siege Immunity. Revolt Immunity stops the town from revolting.
* :white_flag: Abandon attack: 
  - As a siege attacker, you can place an all-white banner in the wilderness close to the town to abandon the attack.
* :white_flag: Surrender defence: 
  - As a siege defender, you can place an all-white banner in the wilderness close the the town to surrender the defence.

## :gift: Plunder & Invade
* :moneybag: Plunder Town: 
   - As king or general whose nation has won a siege, place a chest in the wilderness close to the town.
   - This action will rob the town of $40/plot, and deposit it in the nation bank.
   - A plundered town cannot fall due to the money loss (it can only go 'bankrupt', preserving the town completely but blocking building/claiming/recruitment).
* :triangular_flag_on_post: Invade Town: 
   - As king or general whose nation has won a siege, place a non-white banner in the wilderness near the town: 
     - This action will invade the town, setting the victorious nation to be its occupier.
   - The occupied town remains a full part of the home nation, with the exception of the following items:
     - On the *Dynmap*, the town colour is that of the occupier.
     - On the /n list rankings, the town is counted as belonging to the occupier.
     - For nation bonus plot calculation, the town is counted as belonging to the occupier.
     - Any Towny Influence the town emits, is for the occupier. (This relates to nearby Peaceful Towns).
     - 50% of Town Resources go to the occupier, if [Towny Resources](https://github.com/TownyAdvanced/TownyResources) is installed.       

## :statue_of_liberty: Escape Occupation
   - :point_right: As the mayor of a town which has been defeated in a siege and invaded, you have a few options.
   - :farmer: Free yourself via a **Revolt Siege**:
       - Place a non-white banner outside the town. 
       - If the town wins, the occupation will be removed.
       - If the town loses, the occupier can plunder.
   - :united_nations: Get a friendly nation to free the town using a **Liberation Siege**. 
       - The king/general from the friendly nation starts this siege by placing a non-white banner outside the town.
       - If the Liberator wins, the occupation will be removed. 
       - The Liberator can (optionally) plunder and/or invade.
       - If the Liberator loses, the occupier can plunder and/or invade.
   - :boot: Fight off a **Suppression siege** by the occupier. 
       - The king/general from the occupying nation starts this siege by placing a non-white banner outside the town.
       - If the occupier wins, they can plunder and/or invade, and the revolt timer is reset.
       - If the occupier loses, the occupation is removed.
   - :peace_symbol: Go **Neutral**
       - As described in the **Player Commands** section below, you can take the town Neutral.
       - In this way, it may escape occupation.
       - *WARNING*: If the town ever switches back to non-neutral, it will get automatically reoccupied by the original occupier.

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
  - `/sw collect` - As a soldier, collect any income due to you from Military Salary.
* :peace_symbol: Manage Occupation Peacefully:
  - `/sw nation removeoccupation <town>` - As a king, peacefully remove your nation's occupation of a town.
  - `/sw nation transferoccupation <town> <nation>` - As a king, invite another nation to peacefully occupy a town which you currently occupy.
  - `/sw town inviteoccupation <nation>` - As a mayor, invite a nation to peacefully occupy your town.
* :peace_symbol: Make Town Neutral (***0.7.9+***):
  - `/t toggle neutral` - As a mayor, declare your town to be neutral. The neutral state will be confirmed in 5 days (2 if the town is new).
    - *Advantage*
      - Town becomes immune to siege attack.
    - *Disadvantages*
      - Town cannot move homeblock.
      - Residents cannot receive nation-military ranks. 
      - Residents are afflicted by war sickness if they enter a Siege-Zone. 
      - Town becomes vulnerable to being **Subverted** by nearby nations.
* :peace_symbol: Make Town Not-Neutral (***0.7.9+***):
  - `/t toggle neutral` - As a mayor, declare your town to be not-neutral. The not-neutral state will be confirmed in 5 days (2 if the town is new).
  - Effects:
    - Neutrality & all its effects will be removed.
    - Any occupier the town had, prior to turning neutral, will be restored.
* :peace_symbol: Neutrality Related Actions (***0.7.9+***):
  - Subvert neutral Town.
    - As a nation king or general, become the nation with the highest **Towny-Influence** in a 1500 radius of the target Neutral town.
    - Place a non-white banner outside the target Neutral town, which will instantly get Subverted and occupied by your nation.
    - Note: Towny influence is generated at a rate of 1 point for every townblock you own:
      - Your Neutral towns do not contribute.
      - Your sieged towns do not contribute.
      - Your towns which are under foreign occupation, do not contribute.
      - Foreign towns which are under your occupation, do contribute.
   - Peacefully Revolt
     - As a mayor of an occupied neutral town, place a non-white banner outside the town.
     - This action will succeed if the town occupier has zero Towny-Influence on the town.
     - If the action succeeds, the neutral town **Peacefully Revolts** i.e. instant de-occupation.

## :keyboard: Admin Commands
* Reload the SiegeWar config & language files - `/swa reload`.
* Set siege immunities - `/swa siegeimmunity [alltowns/nation/town] ...`
* Set revolt immunities - `/swa revoltimmunity [alltowns/nation/town] ...`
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
   - Give players a few days to prepare before enabling the system.
3. Know the basics of the system
   - Be familiar with the basic features, actions, and commands of the system, as detailed in the this user-guide.
4. Be aware of common issues
   - If system usability issues are encountered, then before requesting discord support or logging a ticket on the github issues board, consult the [FAQ](https://github.com/TownyAdvanced/SiegeWar/wiki/Siege-War-FAQ).

## :point_down: Moderator Guide 
1. If traps/pits become a problem at the SiegeZone:
   - Ensure the `war.siege.switches.trap_warfare_mitigation_enabled` config is enabled.
   - Nerf the effects of knockback using [TownyCombat](https://github.com/TownyAdvanced/TownyCombat).
2. Add the following rules for players:
  - :scroll: No extensive griefing of the siege zone. Only moderate-size functional military constructions are allowed in the Siege-Zone (towers, ladders, ramps, traps tunnels etc.)
  - :scroll: No surrounding of towns with other towns.
  - :scroll: Always put the siege banner at the general height of the town, and where the enemy can, absent your army, reach it without difficulty.
3. Know the basics of the system
   - Be familiar with the basic features, actions, and commands of the system, as detailed in this user-guide.
4. Be aware of common issues
   - If system usability issue are encountered, then before requesting discord support or logging a ticket on the github issues board, consult the [FAQ](https://github.com/TownyAdvanced/SiegeWar/wiki/Siege-War-FAQ).

## :information_source: NOTE ON SPECIFIC VALUES IN THIS GUIDE
- Any specific values on this page (e.g. 30%, 2, 70)  are just defaults - Almost all values can be modified in the SiegeWar config.yml file, to suit individual servers.