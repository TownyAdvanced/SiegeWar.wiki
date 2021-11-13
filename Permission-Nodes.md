# SiegeWar Permission Nodes
## Nation related nodes
- `siegewar.nation.siege.battle.points`
- `siegewar.nation.siege.leadership`
- `siegewar.nation.siege.attack` - Allows players to start a new siege.
- `siegewar.nation.siege.abandon` - Allows players to abandon a siege.
- `siegewar.nation.siege.invade` - Allows players to invade a town after a successful siege.
- `siegewar.nation.siege.plunder` - Allows players to plunder money from a town after a successful siege. 
## Town related nodes
- `siegewar.town.siege.battle.points`
- `siegewar.town.siege.surrender`  - Allows mayor to surrender a siege.
- `siegewar.town.siege.startcannonsession`
## Command nodes
- `siegewar.command.siegewar.*` - Gives players permission for all /siegewar commands.
  - `siegewar.command.siegewar.nation.*` - Gives players permission for all /siegewar nation sub-commands.
    - `siegewar.command.siegewar.nation.paysoldiers`
  - `siegewar.command.siegewar.collect`
  - `siegewar.command.siegewar.hud`
  - `siegewar.command.siegewar.guide`
  - `siegewar.command.siegewar.preference`

- `siegewar.command.siegewaradmin.*` - Gives players permission for all /siegewaradmin commands.
  - `siegewar.command.siegewaradmin.immunity`
  - `siegewar.command.siegewaradmin.reload`
  - `siegewar.command.siegewaradmin.siege`
  - `siegewar.command.siegewaradmin.town`
## Miscellaneous nodes
- `siegewar.immune.to.war.nausea` - Players with this node don't get debuffs applied when they normally would.
- `siegewar.battlefield.observer` - Players with this node get some abilities/debuffs to allow them to act as battlefield observers. **Do not give this to your normal players, or they will drop their items when they enter a siegezone.**
  - children:
  - `siegewar.notifications.all`
  - `siegewar.immune.to.war.nausea`
  - `siegewar.siegezone.damage.immunity`
  - `siegewar.siegezone.cannot.hit.players`
  - `siegewar.siegezone.cannot.throw.potions`
  - `siegewar.siegezone.cannot.get.banner.control`
  - `siegewar.siegezone.cannot.carry.items`