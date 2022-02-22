*******
**Q.** How do I adjust battle sessions so that my players can fight 24/7 ?
<br>**A.**:
- Copy the following text into the configured weekday & weekend scheduled times. This will allow for a simple repeating cycle of sessions starting every hour: `00:10,01:10,02:10,03:10,04:10,05:10,06:10,07:10,08:10,09:10,10:10,11:10,12:10,13:10,14:10,15:10,16:10,17:10,18:10,19:10,20:10,21:10,22:10,23:10`
- **WARNING**: If you setup a 24/7 schedule like this, then make sure that the 'Daily Player Battle Session Limits' feature is enabled, to avoid player-burnout, and to mitigate extensive use of the hated night capping tactic.
***
**Q.** Why doesn't a captured town simply get transferred into the invading nation, rather than this occupation thing ?
<br>**A.** Multiple Reasons:
1. **Allows "Shopkeeper players" to have a good experience:**
   - In servers with public nation spawns, but without public town spawns, a nation capital town often serves as a shop. 
   - A simple-transfer system would cause an invasion of such a town to remove the public spawn, effectively destroying the shop.
2. **Allows "Nation-Community players" to have a good experience:**
   - For many players, a key benefit of nations is the ability to play with your friends, with a nation becoming a community of players
   - Such players enjoy being officially part of the same exclusive group in the gameworld, and sharing a nation chat channel.
   - A simple-transfer system would regularly tear up such communities, much to the upset of these types of players.
3. **Provides more diplomatic options:**
   - Town in its home nation and unoccupied = **Unoccupied**. Residents are generally satisfied to be in the nation
   - Town in its home nation and occupied = **Military occupation**. Residents are reluctant to associated with the nation which invaded, but they have no choice.
   - Town in its occupiers nation and occupied = **Annexed**. Town has agreed to join the nation of its occupier, usually by threats/bribery etc. The town is moving towards being a trusted member of the occupier nation, but some residents still resist. _Send the secret police._
   - All towns in a nation unoccupied, but same colours as a nearby powerful nation = **Vassal/Protectorate**
     - The towns are not under occupation, so this is not a military occupation or annexation.
     - But neither is it an alliance.
     - Rather, the nation has done a deal with a nearby powerful nation.
     - This deal involved changing colour and some other diplomatic arrangements also.
     - In return the nation is now vassal, or protectorate if the more powerful nation.
4. **Players can still extract money from occupied towns:**
   - Some players may be upset that they are not immediately granted a regular flow of tax money after they occupy a town.
   - These players need to understand that taxing an occupied territory is not easy in either RL or SW.
   - Instead they should exploit the benefits of military occupation:
     - The nation now occupies the town indefinitely. 
     - The nation can attack and plunder the town again (suppression siege).
     - If the town revolts and loses, the nation can plunder again.
     - Thus by threats/bribery/negotiation, irregular payments of tribute can be extracted, and/or the town can be persuaded to join the nation voluntarily to provide a more regular (*but probably thinner*) flow of income.
   - Extracting tribute from occupied territories was a fine art in ancient Rome. Lucrative rewards are available for those who put a little effort in.
5. **Not enough developer time to support two very different occupation systems**
   - In theory we would like to support a simple town-transfer system in addition to the occupation system.
   - However this is too much work (in terms of ongoing code maintenance and user support), for the relatively small and working-basically-for-free dev team.

***
**Q.** Why do players not get automatic tax income from occupied towns?
<br>**A.**:
- At present, the Towny tax system only provides options of flat-tax, or wealth-percentage
- For an occupied town
  - A flat tax might either be too low to make any different to larger towns/nations, or too high to allow invaded/subverted towns to enjoy themselves.
  - A wealth percentage tax would be easily avoidable by an unwilling taxpayer (e.g. by storing the money with a 3rd party)
- If a tax suitable for occupation were added to Towny in future (e.g. maybe a tax per townblock), then this could be added to SW in future.
- In the meantime, Nations who wish to extract money from occupied Towns should get creative e.g. threat of suppression sieges / enticements to voluntarily join the nation as full members / annexation.
***
**Q.** Why do players disappear from the dynmap when they are in the wilderness or besieged-towns ?
<br>**A.** This effect is caused by the `map_hiding` config setting, for these reasons:
2. Without Map-Hiding, a wide variety of normal stealth tactics are impossible, such as secret marches, unexpected reinforcements, and large-scale ambushes.
3. Without Map-Hiding, the fear and tension natural to war are reduced, as when a players sees the dynmap is clear, they can be confident that no large enemy force is nearby.
4. Without Map-Hiding, server immersion is reduced, with player attention drawn from the visual experience of the gameworld, and focused instead on the dynmap website.
5. Map-hiding does makes navigation slightly more difficult, because of course the player cannot see their own position on the dynmap at all times. However this problem is heavily mitigated, because the player can still navigate effectively using multiple methods:
   - Always see position on dynmap while in any non-besieged town.
   - Press F3, get the XYZ information, and compare it to the dynmap.
   - Observe nearby visible landmarks, and compare them to the dynmap.
   - Use native minecraft maps, where the player position is visually marked.
   - Use a client minimap (if allowed).
***
**Q.** Why do players in sieges keep equipment when they die ?
<br>**A.** This effect is caused by the `keep_inventory_on_siege_death` config setting, for these reasons:
1. **Allows "Casual Players" To have A good experience:** 
   - Combat-equipment is a critical asset on most Minecraft-War servers (*especially Netherite/Diamond God-Sets*).
   - Casual players find it difficult to acquire essential equipment (*e.g. God-Sets + many potions*).
   - Casual players die quickly in PVP combat.
   - Therefore, in servers without the keep-inventory-with-degrade feature:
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
**Q.** How do I allow players on my server to have a **complete opt-out** from the war system ?
<br>**A.** 
  - Edit your config.yml file, and change `towny_influence_radius` to 0
  - Now when towns go peaceful, they can no longer be subverted
- **WARNING**
  - This configuration may "split" your server community into two (fighters vs non-fighers) by limiting their interactions.
  - Also it will make world domination effectively impossible, denying that opportunity for would be conquerors.
***
**Q.** Non-official siege participants are trolling in the siege zone. What do I do ?
<br>**A.** Options:
1. Ensure the `keep_inventory_on_siege_death` setting is set to true
   - This setting strongly discourages non-ranked players in the siege zone, because unlike soldiers, such participants take a huge hit on death by losing their inventory
2. Consider setting the `punish_non_siege_participants_in_siege_zone` to true.
   - WARNING: Be aware that severe restrictions on non-official participants will punish certain legitimate types of siege participants, such as nomads who want to help one side, non-nation town members, mercenaries, secret allies, battlefield reporters, and explorers/traders/builders who just happen to be passing through the area
***
**Q**. A handful of large nations are starting to dominate my server. What can I do ?
<br>**A.** Options (combine for best effect):
1. Ensure `keep_inventory_on_siege_death` is true (otherwise large nations usually snowball).
2. Ensure `map_hiding` is enabled and set to `AUTOMATIC` (enables stealth for all, which benefits smaller nations more).
3. If the larger nations are dominating by force of numbers, rather than skill:
   - Ensure the `banner_control_reversal_bonus` is enabled
   - Increase the modifier for that feature
   - Consider increasing battle session durations.
   - Consider enabling the counterrattack booster
4. Educate smaller nations on basic military tactics
   - If an opponent is stronger in overall numbers and skill, then it is not smart to take them on in a 1:1 direct battle.
   - Instead, a smaller nation should:
     - Bring in reinforcements
     - Use tactics and stealth to outmaneuvre and ambush the enemy.
     - Pursue a diplomatic solution (including possibly surrender)
     - Take the town/nation peaceful in order to regroup
***
**Q.** Players are griefing the siegezone. What can I do ?
<br>**A.** Options: 
1. Ensure that the following configs are enabled. These configs will automatically prevent obsidian and cobble monsters:
       war.siege.zone_block_placement_restrictions.enabled
       war.siege.zone_bucket_usage_restrictions.enabled
2. Apply moderation, and create a rule(s) for siegezone changes e.g.
       "No major terraforming is allowed at the siegezone." 
       "Only small forts, ramps and barriers are allowed."
***
**Q.** Some large towns believe that war costs (like plunder) are meaningless for them because they are so rich. What can I do ?
<br>**A.** Enable the following setting: 'extra_money_percentage_per_town_level'
   This setting increases all siege moneys by a configured percentage for each town level.
   Thus large towns will pay proportionally more, restoring the relevance of war costs to them.
***
**Q.** The server is getting very toxic, with too much aggression and smack-talk. What can I do ?
<br>**A.** Options: 
1. Reduce the costs of war. Games with low failure costs (such as chess), tend to be a lot less toxic, compared games where weeks of work can be lost due to a single death or battle loss.
   - Enable the keep_inventory_on_siege_death config. (so that a death does not mean a god kit gone)
   - Ensure the equipment degrade-on-death is around 20%. (too low and battles drag on too long, too high and each death is too costly)
   - Keep plunder to 15% or less of the town bank. 
2. Reduce the amount of fighting people are doing by  
   - Scheduling fewer battle sessions
   - Scheduling longer battle sessions
   - Scheduling longer break times
   - Reducing the daily-player-battle-sessions limits (e.g. set to 1 per weekday, and 3 per weekend)
3. Reduce the number of sieges allowed per nation,
4. Increase the siege-immunity-time-modifier.
***
**Q.** I am concerned the plunder money steal will create toxicity. Will it create a more relaxed server experience if I disable it?.
<br>**A.** No. If you disable it, it will more likely create a LESS relaxed server experience. Reasons:
   - The true value of plunder is not just an adjustment of bank balances.
   - Rather, the feature works as a 'glue' which allows empires to grow and hold together.
   - A well known example of this in R.L. was the Mongols. Many towns in their path would quickly throw their doors open and surrender without a fight, simply to avoid the threat of plunder. The Mongols would then (generally) peacefully occupy such towns.
   - Without plunder, aggression levels could actually get higher. Because with less material cost to losing a siege, there would be less need for negotiation. Thus towns would more often fight to the bitter end (rather than negotiate or surrender early), and revolts would happen more frequently for the same reasons, stifling nation growth and stability.
***
**Q.** My players are starting to use traps a lot in sieges and it's getting weird. What can I do?
<br>**A.** Options:
1. Enable the trap-mitigation feature
2. disable obsidian in siege zones (for easier trap destruction/escape)
3. disable string in siege zones (for easier trap escape)
4. disable fence gates in siege zones (for easier trap escape)
5. disable knockback 1 and 2 on all swords and possibly on bows too (should be highly effective in reducing the instances of players getting knocked by opponents into traps)
6. Allow enderpearl usage (for easier trap escape) ... consider a cooldown on each usage though
7. Allow spawning out from enemy claims (so that escape from unattended traps is not impossible)
***
**Q.** Everyone is block-glitching these days. Doesn't this make walls useless?
<br>**A.** No. Walls will slow enemy movements and help you control the battlefield, while also giving you an elevated firing position (for bows).
***
**Q.** Can I add special protections for nation capitals ?
<br>**A.** Yes.
   - Yes there is a feature available (configured off by default), which adds a percentage war chest increase for attacking capitals.
   - Note that capitals also get an IMPLICIT defence bonus, as follows:
     - If a capital is attacked, the king himself/herself will be strongly motivated to organize a heavy defence, perhaps rallying the whole nation to the cause, and allies.
     - If the king is liked and respected, the attack might have the exact opposite effect as the attacker intended, bringing the entire nation and its allies together to defend (or later retake) the capital, and giving them a thirst for revenge.
     - If the king is disliked, then few may answer the call to arms, the battle may be lost, and this dynamic drives a pattern of King's generally working to maintain the loyalty of their subjects and allies.
***
**Q.** (***0.7.7+***) Why does the Wall Breaching feature gives the town the CHOICE of being at risk of (*some*) destruction ?
<br>**A.** To resolve this issue, ask this question: *Do you want to give towns a choice of being at risk ?*
   - If NO: Then towns can be destroyed while the owner's team is offline. 
     - This doesn't appeal to me.
   - If YES: Then how will the choice operate ?
     - A. In the given feature, the choice is: "Capture the banner and risk destruction, or do not and risk losing the siege".
           - Both choices allow players to keep playing on the server.
     - B. A theoretical alternative is: "Come online and risk destruction, or stay offline and risk lose the siege".
           - This mechanism would require players to stop playing on the server to make one of the choices.
           - This option seems less appealing than A.

