## FEATURES 
* Sieges are between nations - who attack, and towns - who defend.
* A nation can start a siege against a town at any time (except when a town is new/recently-sieged/peaceful).
  - A siege starts when the nation king (or a general) places a coloured banner (known as the "siege banner") just outside the target town.
* Players win sieges by holding the ground within 16 blocks of the siege banner (the "timed point zone"), and/or by killing enemy soldiers within 150 blocks of the siege banner (the "siege zone").
  - Allied nations can fully contribute to each other's sieges.
  - If a soldier dies in the siege zone, their items are kept but weapon/armour/tool durability is degraded by 10%. 
<br>**IMPORTANT**: This feature is essential for a good server experience. The benefits are discussed in detail [here](https://github.com/TownyAdvanced/SiegeWar/wiki/Siege-War-FAQ).
  - Bonus kill points are awarded if the enemy side has banner control.
<br>**IMPORTANT**: This feature is essential for a good server experience. The benefits are discussed in detail [here](https://github.com/TownyAdvanced/SiegeWar/pull/50)
  - Fighting is organised into 1-hour 'battle sessions' for each player. After each session, each player gets a 10 min. enforced break from combat (moderating fatigue).
<br>**IMPORTANT**: This is not a 'fun' feature, and can be unpopular. Its purpose is to help servers look after the mental health of their players.
 * Max siege duration is 3 days (this is important to allow players enough time to respond to siege attacks, especially casual & cross-timezone players)
   - Town structures & stored items remain safe during this time (because town perm protections are unaffected.
   - At the end of the max siege duration, the side with the best points is declared the winner.
   - Sieges can also be ended early, if the attacker abandons, or the defender surrenders. 
* Towns can be captured after being defeated in a siege (adding the town to the victorious nation, with no change of mayor).
  - An occupied town can revolt after 10 days, freeing themselves from the occupying nation.
* Towns can be plundered after being defeated in a siege (transferring money from the town to the victorious nation).
  - A plundered town cannot fall due to the money loss (it can only go 'bankrupt', preserving the town completely but blocking building/claiming/recruitment).
* Peaceful towns can opt out of war (by toggling peaceful, a town receives immunity from siege attacks & taxes. In return, its nation choice is more restricted, and its residents suffer from 'war allergy' if they approach a siege zone).

## ACTIONS 
* Attack town - As a king or general, place a coloured banner in the wilderness close to a town. This action will initiate a new siege on the town. $20/plot will be deposited into a 'war-chest', which will be automatically recovered by the siege winner. While under siege, the town has PVP forced-on, cannot recruit new residents, cannot claim/unclaim land, and only residents can spawn there.
* "Map Sneak" - As a player, equip a specific combination of items in your hands to disappear from the dynmap (useful for stealth tactics):
  - compass + diamond sword, or
  - compass + bow
* Gain Siege Points: 
  - Banner Control - As a military-ranked attacked or defender, gain banner control for your side, by remaining alive and within 16 blocks of the siege-banner for 10 minutes. Once your side has banner control, 30 siege-points will be awarded automatically every minute for each player on the banner control list. Banner is control is lost once all players on the list log off.
  - Kill Enemy - As an attacker or defender, kill enemy players of military rank, within 150 blocks of the siege-banner. The side without banner control gets a +10% kill point bonus for each enemy player on the banner control list. 
    - The base siege point gain is 150 per enemy death.
    - The bonus means that individual battles are not straight-up kill & control contests. The advancing army (i.e. the side without banner control) will be rewarded for "kill all enemy soldiers" tactics, while the holding army (i.e. the side with banner control), will be rewarded for "hold the ground and try not to die" tactics. The larger the BC list, the more chance the holding army will find itself incurring too many casualties, and will be forced to withdraw and regroup.
* Win Siege - Be the side with the best score when the siege-victory-timer hits zero. The attacker requires positive points to win. The defender requires negative points to win.
* Plunder town - As an attacking king or general, after the siege is won, place a chest in the wilderness close to the town. This action will rob the town of $40/plot, transferring it to the plundering nation. 
* Capture town - As an attacking king or general, after the siege is won, place a coloured banner in the wilderness close to the town. This action will temporarily capture the town, forcibly adding it to the nation for 10 days. The town will be in an 'occupied' state, in which it cannot surrender, and residents cannot affect siege points. It can escape this state later (see the 'revolt' command below).
* Abandon attack - As an attacking king or general, place an all-white banner in the wilderness close to the town.
* Surrender town - As the defending mayor, place an all-white banner anywhere in the town.

## COMMANDS

(Player)
* View Information:
  - Siege - `/sw hud [town name]` - Toggle a convenient HUD on/off, to monitor the progress of a particular siege.
  - Town - `/t` or `/t here` or `/t [town name]` - Check if the given town is under siege, and view detailed information about the siege (if any).
  - Nation - `/n [nation name]` - View a list of all sieges the given nation is involved in (if any).
* Assign Military Ranks:
  - Town - `/t rank add [player name] [rank]` - As a mayor, assign ranks: guard, sheriff. Both can gain banner control in defence of the town, but only the mayor can execute a siege surrender.
  - Nation - `/n rank add [player name] [rank]` - As a king, assign ranks: soldier, general. Both can gain banner control in sieges. Kings and generals can also execute siege attack/abandon/invade/plunder.
* Revolt - `/n leave` - As a mayor, immediately leave your current nation. This action is considered a 'revolt' (regardless of whether you are occupied or not), and requires that your town does not have an active 'revolt cooldown'. This action will send a global message to let the server know you have revolted against the nation!. If you wish to leave quietly, you must convince the king to remove your town using the relevant nation command.
* Ruin Town - `/t delete` - As a mayor, deny your town to an invader. Your town will enter a ruined state for 3 days, after which full deletion occurs. In this state, all perm protections are disabled.
  - Reclaim Town - `/t reclaim` - As a resident, if your town falls into ruin, then after 24 hrs. have passed, reclaim it and become mayor.
* Claim Nation Refund - `/sw nation refund` (if using SiegeWar.jar) or `/n refund` (if using Towny-with-SiegeWar.jar) - As a king, if your nation gets deleted for any reason, including capture of your last town, you will be refunded(80%) of the initial setup cost. This command claims that refund.
* Toggle Town Peacefulness - `/t toggle peaceful` - As a mayor, declare your town to be peaceful. The status will be confirmed in 5 days (2 days if the town is new). Once confirmed, the town becomes immune to sieges, taxes, & nationality-spawn-restrictions. It gets a public /t spawn (if it didn't have one already). Nation choice is more restricted, the town can only choose a nation which has a 'guardian town' with 75 chunks. A town qualifies as a guardian town if it has 30 plots or more, not-peaceful, not sieged, not recently-sieged, and the nation is open. Peaceful Town residents cannot receive nation-military ranks, and are afflicted by 'war allergy' if they enter a siege zone.

(Admin)
* Reload the SiegeWar config & language files - `/swa reload`.
* Set siege immunities - `/swa immuity [alltowns/nation/town] ...` (if using SiegeWar.jar) or `/ta set siegeimmunities ...` (if using Towny-with-SiegeWar.jar).
* Remove a siege (No winner) - `/swa siege [town_name] remove`
* End a siege (Best points wins) - `/swa siege [town name] end`.
* Set siege points - `/swa siege [town name] setpoints [points]`.
* Set the siege plundered flag - `/swa siege[town name] setplundered [true/false]`.
* Set the siege captured flag - `/swa town [town name] setcaptured [true/false]`.

## ADMIN GUIDE
1. Follow the Installation Guide
   - Follow the [Installation Guide](https://github.com/TownyAdvanced/SiegeWar/wiki/Siege-War-Installation) carefully.
2. Manage Rollout 
   - Give players a few days to prepare before enabling the system fully.
   - This could be done by dropping in the plugin, then using the admin command to set the siege-immunity-times of all towns to a few days, allowing players to setup military ranks or toggle peaceful etc.
3. Know the basics of the system
   - Be familiar with the basic features, actions, and commands of the system, as detailed in the the [User Guide](https://github.com/TownyAdvanced/SiegeWar/wiki/Siege-War-User-Guide)
4. Be aware of common issues
   - If system usability issue are encountered, then before requesting discord support or logging a ticket on the github issues board, consult the [FAQ](https://github.com/TownyAdvanced/SiegeWar/wiki/Siege-War-FAQ).

## MODERATOR GUIDE 
1. Prevent/Rollback Siege-Zone-Grief
   - With siegewar, a small wilderness area next to each besieged town will become an intense battleground.
   - Be prepared for this, and have rules in place before the system is enabled.
   - Example: "Only moderate-size functional military constructions are allowed in the siegezone (forts, ramps, traps etc.). No block changes for other reasons."
2. Prevent Town-Claim-Surrounding
   - With siegewar, a town has complete immunity if it gets completely surrounded by the claims of another town.
   - Have rules in place to prevent this before the system is enabled
   - Example: "If you wish to surround a town with another town, the inner one must be peaceful."
3. Know the basics of the system
   - Be familiar with the basic features, actions, and commands of the system, as detailed in the the [User Guide](https://github.com/TownyAdvanced/SiegeWar/wiki/Siege-War-User-Guide)
4. Be aware of common issues
   - If system usability issue are encountered, then before requesting discord support or logging a ticket on the github issues board, consult the [FAQ](https://github.com/TownyAdvanced/SiegeWar/wiki/Siege-War-FAQ).

## SUPPORTING PLUGINS
- TownyCultures - It is recommended to deploy the TownyCultures plugin on your server. This will allow mayors to display their town culture on the Town screen, and will add a new chat channel to allow town residents to communicate with others of the same culture. These features add a natural and interesting new flavour to geopolitics, and are also important to mitigate the otherwise potentially isolating event of a town capture. 
- Dynmap - If you have the dynmap plugin deployed on your server, SiegeWar will automatically integrate with it, by showing little "fire" icons on the map, at the position of each siege banner. If the user hovers over, or clicks, one of the icons, informative siege information will be displayed.
- Respawn protection - To prevent players being 'spawn killed' during sieges, add some respawn protection (e.g. temporary damage immunity after respawn).
- Knockback Nerfing - To prevent extensive trap-warfare, add nerfing of knockback effects, so players cannot be easily knocked into traps.
- TNT Minecart Nerfing - TNT minecarts can unbalance sieges by allowing defenders to construct them in the town and roll them out onto the siegezone, dropping them onto attackers from a great height. Consider adding a serverwide restriction on creating these carts.
- Teleport Prevention - If you have any plugins (besides Towny) which might allow players to teleport into a siegezone (e.g. sethome), either disable these plugins, or try to configure them in such a way that they do not heavily impact warfare.
- Online Player Visibility Reduction - Any feature or plugin (besides dynmap) which allows any player to see which other players are online, is somewhat problematic for war, because it reduces the effectiveness of certain military tactics such as ambushes. Disable (or restrict to admins/mods) as many of these features/plugins as possible.

### NOTE ON SPECIFIC VALUES SHOWN ON THIS PAGE
- Any specific values shown on this page (e.g. 30%, 2, 500)  are just defaults - Almost all values can be modified in the config.yml file, to suit individual servers.