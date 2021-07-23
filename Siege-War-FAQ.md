*******
**Q.** Why do players in sieges keep equipment when they die ?
<br>**A.** This effect is caused by the `keep_inventory_on_siege_death` config setting, for these reasons:
1. **Allows "Casual Players" To have A good experience:** 
   - Combat-equipment is a critical military asset on most servers (*especially Netherite/Diamond God-Sets*).
   - Casual players find it difficult to acquire essential equipment (*e.g. God-Sets + many potions*).
   - Casual players die quickly in PVP combat.
   - Therefore, in servers without this feature:
     - Many armies refuse to allow casual players into direct combat for their own team, because:
       - If the player is equipped by the army, that equipment will soon be lost by the team, and gained by the enemy.
       - If the player brings their own equipment, that equipment will soon be gained by the enemy.
       - If the player brings no equipment, that player will die very quickly and incur a siege-point loss.
     - Some armies sometimes allow casual players in indirect roles e.g. carrying potions.
     - Many casual players refuse to enter the war system under these conditions, because their involvement is highly limited, and simply not as much fun as other combat games where they can fight straight away (_e.g. COD_).
2. **Avoids a Quick Server Reset:**
   - The Minecraft playerbase is quite young, and anecdotally, we see that:
     - Nations rarely surrender a siege, even when it would be sensible for their long-term prospects to do so.
     - Rather, nations often keep fighting a siege until they can no longer fight.
   - Therefore, in servers without this feature:
     - The two opposing siege-teams keep fighting until the losing team transfers all its god sets to the winning team (via deaths).
     - The winning team ends up with more equipment than it started with.
     - This extra equipment helps the winning team win its next siege, giving it even more equipment and even better chance to win again. Rinse & Repeat.
     - Therefore, large teams skilled in PVP often "snowball", until they have large stores of god-sets, while opposing teams find themselves with vastly fewer sets, and with no chance at all to resist resist effectively.
     - Therefore, like Factions, a few months after such a server starts, a "winner" nation or coalition often emerges, initiating a period of geopolitical staleness which is unacceptable to the playerbase, and a reset is usually executed to avoid server decline. 
***
**Q.** Why doesn't an invading nation simply transfer a town into itself, rather than this occupation thing ?
<br>**A.** Multiple Reasons:
1. **Allows "Shopkeeper players" to have a good experience:**
   - In servers with public nation spawns, but without public town spawns, a nation capital town often serves as a shop. 
   - A simple-transfer system would cause an invasion of such a town to remove the public spawn, effectively destroying the shop.
2. **Allows "Nation-Community players" to have a good experience:"**
   - For many players, a key benefit of nations is the ability to play with your friends, with a nation becoming a community of players
   - Such players enjoy being officially part of the same exclusive group in the gameworld, and sharing a nation chat channel.
   - A simple-transfer system would regularly tear up such communities, much to the upset of these types of players.
3. **Provides more diplomatic options e.g.:**
   - Town in its home nation and unoccupied = **Unoccupied**. Residents are generally satisfied to be in the nation
   - Town in its home nation and occupied = **Military occupation**. Residents are reluctant to associated with the nation which invaded, but they have no choice.
   - Town in its occupiers nation and occupied = **Annexed**. Town has agreed to join the nation of its occupier, usually by threats/bribery etc. The town is moving towards being a trusted member of the occupier nation, but some residents still resist. _Send the secret police._
   - All towns in a nation unoccupied, but same colours as a nearby powerful nation = **Vassal/Protectorate**
     - The towns are not under occupation, so this is not a military occupation or annexation.
     - But neither is it an alliance.
     - Rather, the nation has done a deal with a nearby powerful nation.
     - This deal involved changing colour and some other diplomatic arrangements also.
     - In return the nation is now vassal, or protectorate if the more powerful nation.
***
**Q.** Why do players disappear from the dynmap when they are in the wilderness or besieged-towns ?
<br>**A.** This effect is caused by the `map_hiding` config setting, for these reasons:
1. Almost no other successful PVP combat game continually reveals the map-positions of opposing players. The Minecraft-Dynmap is an extreme outlier.
2. Without Map-Hiding, gameworld immersion is reduced, with player attention drawn from the visual experience of the gameworld, and focused instead on the dynmap website.
3. Without Map-Hiding, the fear and tension natural to war are reduced, as when the nearby dynmap is clear, players can be confident that no large enemy force is nearby.
4. Without Map-Hiding, a wide variety of normal stealth tactics are impossible, such as secret marches, unexpected reinforcements, and large-scale ambushes.
***
**Q.** A town is peaceful and does not wish to fight. What should they do ?
<br>**A.** The mayor should toggle the town to peaceful using `/t toggle peaceful`. See the user guide for more details.
***
**Q.** An entire nation is peaceful and does not wish to fight. What should they do ?
<br>**A.** Every town in the nation should go peaceful using `/t toggle peaceful`. See the user guide for more details.
***
**Q.** Non-official siege participants are trolling in the siege zone. What do I do ?
<br>**A.** Options:
1. Ensure the `keep_inventory_on_siege_death` setting is set to true
   - This setting strongly discourages non-ranked players in the siege zone, because unlike soldiers, such participants take a huge hit on death by losing their inventory
2. Consider setting the `punish_non_siege_participants_in_siege_zone` to true.
   - WARNING: Be aware that severe restrictions on non-official participants will punish certain legitimate types of siege participants, such as nomads who want to help one side, non-nation town members, mercenaries, secret allies, battlefield reporters, and explorers/traders/builders who just happen to be passing through the area
***



Q. There is a nation with many soldiers which is weak in PVP skills, which is using 'AFK' tactics to win battles using timed points when the enemy is not at the siege. What should I do?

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



Q. A handful of large nations are starting to dominate my server. What can I do ?

A.
1. Ensure "keep-inv w/ degrade" is enabled (with it off, large nations usually snowball).
2. Enable the "population based points booster" feature, to give smaller nations a points boost in battles.
3. In situations where the larger nation is dominating by force of numbers, rather than skill:
   - Ensure the "banner control reversal bonus" is enabled, to allow smaller more PVP-skilled nations to be competitive in battles.
     - If AFK warfare by the larger nation is still a problem after that, consider enabling the counterrattack booster, or increasing battle session 
4. Finally, consider educating smaller nations on basic military tactics
   - In summary, if an opponent is genuinely stronger in terms of overall numbers and skill, then it is not smart to take them on in a 1:1 direct battle.
   - Instead, a smaller nation is advised to:
     - Bring in reinforcements
     - Use map-sneaking to do hit and run attacks
     - Pursue a diplomatic solution (including possibly surrender)
     - Take the town/nation peaceful in order to regroup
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

Q. Some large towns believe that war costs (like plunder) are meaningless for them because they are so rich. What can I do ?
A. Enable the following setting: 'extra_money_percentage_per_town_level'
   This setting increases all siege moneys by a configured percentage for each town level.
   Thus large towns will pay proportionally more, restoring the relevance of war costs to them.

***

Q. The server is getting very toxic, with too much aggression and smack-talk. What can I do ?
A. 
1. Reduce the costs of war. Games with low failure costs (such as chess), tend to be a lot less toxic, compared games where weeks of work can be lost due to a single death or battle loss.
   - Enable the keep_inventory_on_siege_death config. (so that a death does not mean a god kit gone)
   - Ensure the equipment degrade-on-death is around 20%. (too low and battles drag on too long, too high and each death is too costly)
   - Keep plunder to 15% or less of the town bank. 
2. Reduce the daily fight time, by
   - Scheduling fewer battle sessions
   - Scheduling longer battle sessions
   - Scheduling longer break times
3. Reduce the number of sieges allowed per nation,
4. Increase the siege-immunity-time-modifier.

***

Q. I am concerned the plunder money steal will create toxicity. Will it create a more relaxed server experience if I disable it?.

A. 
No. If you disable it, it will more likely create a LESS relaxed server experience.
* The true value of plunder is not just an adjustment of bank balances.
* Rather, the feature works as a 'glue' which allows empires to grow and hold together.
* A well known example of this in R.L. was the Mongols. Many towns in their path would quickly throw their doors open and surrender without a fight, simply to avoid the threat of plunder. The Mongols would then (generally) peacefully occupy such towns.
* Without plunder, aggression levels would be predicted to be higher. Because there would virtually no material cost in losing, then there would be less need for negotiation. Thus towns would be predicted to fight to the bitter end of most sieges (rather than negotiate or surrender early), and revolts would happen more frequently for the same reasons, stifling nation growth and stability.

***

Q. My players are starting to use traps a lot in sieges and it's getting weird. What can I do?

A. Recommendations:
1. Enable the trap-mitigation feature
2. disable obsidian in siege zones (for easier trap destruction/escape)
3. disable string in siege zones (for easier trap escape)
4. disable fence gates in siege zones (for easier trap escape)
5. disable knockback 1 and 2 on all swords and possibly on bows too (should be highly effective in reducing the instances of players getting knocked by opponents into traps)
6. Allow enderpearl usage (for easier trap escape) ... consider a cooldown on each usage though
7. Allow spawning out from enemy claims (so that escape from unattended traps is not impossible)

***

Q. Everyone is block-glitching these days. Doesn't this make walls useless?
A. No it doesn't. Walls will obstruct enemy movements and help you control the battlefield, while also giving you an elevated firing position (for bows).

***

Q. Can I add special protections for nation capitals ?

A.
- Yes there is a feature available (configured off by default), which adds a percentage war chest increase for attacking capitals.
- Note that capitals also get an IMPLICIT defence bonus, as follows:
  - If a capital is attacked, the king himself/herself will be strongly motivated to organize a heavy defence, perhaps rallying the whole nation to the cause, and allies.
  - If the king is liked and respected, the attack might have the exact opposite effect as the attacker intended, bringing the entire nation and its allies together to defend (or later retake) the capital, and giving them a thirst for revenge.
  - If the king is disliked, then few may answer the call to arms, the battle may be lost, and this dynamic drives a pattern of King's generally working to maintain the loyalty of their subjects and allies.

