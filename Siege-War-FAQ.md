***

Q. 
Should I leave the "Keep Inventory with Degrade on Siege Death" feature enabled on my server?

A.
Yes, it is enabled out-of-the-box, and recommended, for 3 reasons:
 1. Server Balance
    - On a Towny server, dropping a God-Set during a war, is not the same as dropping it on a Survival server.
    - This is because that God-Set is taken by a geopolitical enemy, not by some random passer-by.
    - Thus, strong nations can "snowball", while weak ones get left in the dust.
    - This is a well recognized effect on Factions servers, leading to the inevitability of one nation becoming the "winner", 
      and every else "vibing until a reset".
 2. Player Happiness from Siege Costs/Benefits
   - Feature enabled:
     - Strong players/nations are moderately happy. They get regular public victory announcements, plus plunder at the end of attack-sieges.
     - Weak players/nations are moderately happy. They get regularly defeated in battles, but they get to keep their prized God-Sets, allowing them a chance to continue competing in sieges and geopolitics.
   - Feature disabled:
     - Strong players/nations are very happy. They get regular influxes of God-Sets from defeated opponents. snowballing their nations to complete dominance.
     - Weak players/nations are very unhappy. They constantly lose God-Sets to snowballed opposition, ultimately losing all ability to compete in sieges or geopolitics. Be wary of self-serving assertions from dedicated players who may insist that casual players can quickly and easily replace their God-Sets. This is rarely the case. If you are unsure, survey your casual players on the matter.
   - Key Point: **You cannot make one group *very* happy without making the other group *very* unhappy**. It is recommended to strike a balance and keep both groups moderately happy, by using the default settings.
 3. Total Daily Combat Duration
   - If inventory were to be kept with a very low degradation rate, combat might last on and off the whole day.
     - For example, if the degradation rate were 10%, each player could die 9 times before they had to take a break and go find another God Set.
     - Thus the default degradation rate is 20%, allowing each player to die just 4 times before having to take a break.
   - If a server staff finds the total daily combat duration is still too large, it can very effectively resolve the issue by:
     - Adjusting the degrade further upwards to as much as 100%.
     - Reducing the duration or frequency of battle sessions.

***

Q. There is a nation with many soldiers which is weak in PVP skills, which is using 'AFK' tactics to win battles using timed points when the enemy is not at the siege.  What should I do?

A. 
- First:
  - Do not put the death very points high, and the timed points very low. 
  - This will drive casual players away from sieges, wars and your server
    - These players generally have less siege experience, and a poor K/D ratio.
    - Thus whether they attend a siege and die fighting, or attend a siege and try to stay alive but die by mistakes, they will lose more battle points than they can help their team to gain. 
    - Thus with the indicated configuration, these players become a liability at sieges, instead of welcome participants. 
  - Curiously, this configuration can sometimes resolve the problem, but possibly not in the way the server staff intends:
    - It strips siege-zones of many tactical players, thus the remaining combatants will generally prefer simple head-on PVP encounters over any clever ground-occupation tactics.
    - Thus the AFK tactic issue will statistically just not be attempted as much.
- Second:
  - Deploy SiegeWar-0.2.3 or later
  - With this release, the system now comes with an effective "Anti-AFK" feature, called the "Banner Control Reversal Bonus", which allows strong PVP'ers to completely reverse the timed point gains from weaker opponents who attempt the AFK strategy. 
  - The release also provides mechanisms to amplify the mitigation as much as they want, via increasing battle session length, preventing night-time sieges, or enabling the counter attack booster feature.
  - With this release there is no need to set the death points very high and the timed points very low.

***

Q. Should I leave 'Map Sneaking' enabled on my server ?

A. 
- This feature is a core part of all modern (and older) successful online battle games.  Think Counterstrike, Call of Duty, or Battlefield -> you cannot constantly see where the enemy is -> that would completely remove the element of *the unknown/unexpected* from the battlefield.   
- On the other hand, servers may use the dynmap to advertise the number of players online etc, which is important too.
- But consider that map sneaking is not on all the time. Its usage can be restricted as a server wishes. The default settings already exclude players doing building activities.
- Servers can decide for themselves whether the enhanced battle experience is worth the small drop in visual population indicators on the dynmap. 

***

Q. A town is peaceful and does not wish to fight. What can I do ?

A. The mayor should toggle the town to peaceful using "/t toggle peaceful". See the user guide for more details.

***

Q. An entire nation is peaceful and does not wish to fight, but rather wants to use the Towny-Nation feature as something like a 'social club' or 'trading company', and with complete immunity to military conquest. What can I do ?

A. 
- Option 1: Transition that nation to become a 'culture' (using the TownyCultures plugin), comprised of only peaceful towns.
  - This should achieve the primary objectives of most communities of social players:
    - All its towns are seen to be part of the culture (on the Town screen) 
    - The culture gets its own comms channel (`/cc <msg>`)
    - The culture is completely immune to direct military attack
  - This removes the need for the social community to organize itself into the arrangement of a 'Nation' i.e. a the unnatural idea of a country which refuses to back its territorial claims by diplomacy or force of arms.
  - It also brings the territory of the former nation fully into the geopolitical world, making for better server integration, and avoiding otherwise severe annoyance for geopolitical-minded players.
- Option 2: Move the nations of the server into 2 locations, e.g. two continents (one for 'sandbox building', the other for 'geopolitics'), or separate servers (one with SiegeWar enabled, one without).

***

Q. A handful of large nations are starting to dominate my server. What can I do ?
<br><br>
OR
<br><br>
Q. Large, unskilled armies are dominating small PVP-skilled armies in sieges. What can I do ?

A.

**Step 1**
* Identify problem:

  - Is the keep_inventory_on_siege_death' feature turned off ?
    - This will have made the production and accumulation of gods kits a critical part of war. Large nation are generally better at this, allowing them to disproportionately dominate most smaller nations.

  - Is the 'counterattack_booster' feature turned off ?
    - This is a critical feature for evening the siege odds between large & small armies
    - A detailed analysis of the problem/solution is here: https://github.com/TownyAdvanced/SiegeWar/pull/50

  - Is the 'map sneaking' feature turned off ?
    - This will have made battles a numbers game, which generally favours larger armies. Without this, smaller armies cannot use military tactics which would favour them, such as ambushes.

  - Is the 'population_based_point_boosts_enabled' feature turned off ?
    - This feature is off by default, but if enabled will give a boost to smaller nations. This is especially important if a large nation/coalition is trying to win mainly by accumulating timed points while a smaller enemy is offline.

**Step 2**
*  Enable features / adjust values.

***

Q. Many players are trying to win by A.F.K., instead of P.V.P. What can I do ?

A. 

**Step 1**

* Identify Problem:
1. Is the 'points_for_<attacker/defender>_death' setting very high ?
         This will cause the weaker side to be afraid of P.V.P, thus avoiding battle.
2. Is the 'points_for_<attacker/defender>_occupation' setting very low ?
         This will cause the weaker side to be afraid of P.V.P, thus avoiding battle.
3. Is the keep_inventory_on_siege_death' setting turned off ?
         This will have made the production and accumulation/capture of gods kits a critical part of pvp.
         Large nations are very good at this, smaller nations cannot compete.
         Thus smaller nations will avoid pvp.
4. Is the 'map sneaking' setting turned off ?
         This will have made battles a numbers game, which always favours larger nations.
         Without this, smaller nations cannot use military tactics which would favour them, such as ambushes.
         Thus smaller nations will avoid pvp.
5. Is the 'counterattack_booster_enabled' setting turned off ?
         This is off by default, but if enabled will encourage the weaker side to counter-attack and regain banner control.

**Step 2**
* Enable features / adjust values.

***

Q. Non-official siege participants are trolling in the siege zone. What do I do ?

A. 

**Step 1**
* Identify the cause of the problem:
1.    Is the 'keep_inventory_on_siege_death' setting turned off ?
      - This setting is default enabled, and strongly discourages non-ranked players in the siege zone,
      because unlike soldiers, such participants take a huge hit on death by losing their inventory
2.   Is the "punish_non_siege_participants_in_siege_zone" setting turned off ?
      - This setting is off by default. If enabled it will punish non-ranked players in the siegezone
      - However be aware that it will also restrict certain legitimate, but unofficial, types of siege participants,
        such as nomads who want to help one side, non-nation town members, mercenaries, secret allies, battlefield reporters, and explorers/traders/builders who just happen to be passing through the area

**Step 2**

Enable features / adjust values.

***

Q. Players are griefing the siegezone. What can I do ?

A. 
1. Ensure that the following configs are enabled. These configs will automatically prevent obsidian and cobble monsters:
       war.siege.zone_block_placement_restrictions.enabled
       war.siege.zone_bucket_usage_restrictions.enabled
2. In addition to the above configs, you should also apply moderation, and create a rule(s) for siegezone changes e.g.
       "No major terraforming is allowed at the siegezone." 
       "Only small forts, ramps and barriers are allowed."

***

Q. The political situation is getting stale because players refuse to attack their friends. What can I do ?

A.
1. Reduce the costs of war, to shift the system towards being more 'chess-like', in which players can compete against each other without any big losses or bad feelings.
1.1. Enable the keep_inventory_on_siege_death config. (so that a battle death does not mean a god kit transferred to the enemy)
1.2. Keep plunder to 15% or less of the town bank. 


***

Q. Some large towns believe that war costs (like plunder) are meaningless for them because they are so rich. What can I do ?

A. Enable the following setting: 'extra_money_percentage_per_town_level'
   This setting increases all siege moneys by a configured percentage for each town level.
   Thus large towns will pay proportionally more, restoring the relevance of war costs to them.

***

Q. The server is getting very toxic, with too much aggression and smack-talk. What can I do ?

A. 
1. Reduce the costs of war, to shift the system towards being more 'chess-like', in which players can compete against each other without any big losses or bad feelings.
   - Enable the keep_inventory_on_siege_death config. (so that a death does not mean a god kit gone)
   - Ensure the equipment degrade-on-death is between 20-30%. (too low and battles drag on too long, too high and each death is too costly)
   - Keep plunder to 15% or less of the town bank. 
   - Deploy TownyCultures, so that captured towns can always communicate with their friends.

2. Reduce the number of daily battles, as follows:
   - Reduce the number of sieges allowed per nation (although 3 is pretty much the minimum feasible value).
   - Increase the siege-immunity-time-modifier.
   - Increase the expired-battle-session duration (giving players longer breaks from PVP).

***

Q. I am concerned the plunder money steal will create toxicity. Will it create a more relaxed server experience if I disable it?.

A. No. If you disable it, it will more likely create a LESS relaxed server experience.
* The true value of plunder is not just an adjustment of bank balances.
* Rather, the feature works as a 'glue' which allows empires to grow and hold together.
* A well known example of this in R.L. was the Mongols. Many towns in their path would quickly throw their doors open and surrender without a fight, simply to avoid the threat of plunder. The Mongols would then (generally) peacefully occupy such towns.
* Without plunder, aggression levels would be predicted to be higher. Because there would virtually no material cost in losing, then there would be less need for negotiation. Thus towns would be predicted to fight to the bitter end of most sieges (rather than negotiate or surrender early), and revolts would happen more frequently for the same reasons, stifling nation growth and stability.

***

Q. What happens if a nation's capital is captured after a siege defeat ?

A. The same thing that happens if a capital leaves a nation for any other reason --> The remaining town with the highest population becomes the capital, AND the king changes to be the mayor of that town.

***

Q. My players are starting to use traps a lot in sieges and it's getting weird. What can I do?

A. Recommendations:
1. disable obsidian in siege zones (for easier trap destruction/escape)
2. disable string in siege zones (for easier trap escape)
3. disable fence gates in siege zones (for easier trap escape)
4. disable knockback 1 and 2 on all swords and possibly on bows too (should be highly effective in reducing the instances of players getting knocked by opponents into traps)
5. Allow enderpearl usage (for easier trap escape) ... consider a cooldown on each usage though
6. Allow spawning out from enemy claims (so that escape from unattended traps is not impossible)

***

Q. Everyone is block-glitching these days. Doesn't this make walls useless?

A. No it doesn't. Walls will obstruct enemy movements and help you control the battlefield, while also giving you an elevated firing position (for bows).

***

Q. How do I use military ranks ?

A. Only give military ranks to players who can be trusted.  Soldiers: Can get banner control, and don't lose items on death. Generals: Same, but they can also use siege management actions: attack/abandon/invade/plunder. 

***

Q. My nation is about to be destroyed, because my last remaining town will be captured. What do I do?

Option 1 - Create  a 'refugee town', and flee there with loyal soldiers. 

Option 2 - Accept defeat, take the 100% (for now) nation setup cost refund, and plan your next geopolitical move (maybe a revolt of some sort...)


***

Q. A very small number of players (e.g. 1-3) are sometimes staying up all night to "drag" big banner control lists through the night, gaining a big points advantage while the enemy cannot respond. This is encouraging even more people to stay up late. What can I do?

A. 
1. First note that this problem applies only to when a server has few cross-timezone players. If the server has many such players, then sieges can just be 'handed over' to be fought in the normal way by the cross-timezone participants (including allies).
2. As an interim measure, add a moderation rule to your server to forbid this tactic. Instruct late night and cross-timezone players to avoid trying to get BC at certain times, and if they have it when the boundary time arrives, to temporarily log off and on again, to wipe it.
3. As a permanent measure, get the following ticket implemented: https://github.com/TownyAdvanced/SiegeWar/issues/38

***

Q. Can I add special protections for nation capitals ?

A.
- Yes there is a feature available (configured off by default), which adds a percentage war chest increase for attacking capitals.
- Note that capitals also get an IMPLICIT defence bonus, as follows:
  - If a capital is attacked, the king himself/herself will be strongly motivated to organize a heavy defence, perhaps rallying the whole nation to the cause, and allies.
  - If the king is liked and respected, the attack might have the exact opposite effect as the attacker intended, bringing the entire nation and its allies together to defend (or later retake) the capital, and giving them a thirst for revenge.
  - If the king is disliked, then few may answer the call to arms, the battle may be lost, and this dynamic drives a pattern of King's generally working to maintain the loyalty of their subjects and allies.

