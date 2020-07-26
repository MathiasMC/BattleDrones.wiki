**Command permissions.**

`battledrones.command`<br/>
Description: Main command permission node. Without this node, there will be no access to any command.

`/battledrones reload`<br/>
`battledrones.command.reload`<br/>
Description: Reload plugin configuration.

`/battledrones shop`<br/>
`battledrones.command.shop`<br/>
Description: Opens the drone shop.

`/battledrones menu`<br/>
`battledrones.command.menu`<br/>
Description: Opens the drone menu.

`/battledrones save`<br/>
`battledrones.command.save`<br/>
Description: Saves to the database.

`/battledrones unlock <droneType> <player>`<br/>
`battledrones.command.unlock`<br/>
Description: Adds a drone to a player's drone menu.

`/battledrones lock <droneType> <player>`<br/>
`battledrones.command.lock`<br/>
Description: Removes a drone from a player's drone menu.

`/battledrones group set <player> <groupName>`<br/>
`battledrones.command.group`<br/>
Description: Assigns a group to a player.<br/>
**Note:** The group must be preconfigured in each drone config. By default, in the configs is only one group `default`.

`/battledrones group reset <player>`<br/>
`battledrones.command.group`<br/>
Description: Reset a player's group to default.<br/>
```

/battledrones message <player> <text>
/battledrones coins set/add/remove <player> <amount>
/battledrones give ammo <droneType> <player> <amount>
/battledrones sound <soundName> <world> <x> <y> <z> <volume> <pitch> <player - optional>

Permissions:
battledrones.command.help
battledrones.command.reload
battledrones.command.message
battledrones.command.save
battledrones.command.coins

battledrones.command.sound

battledrones.command.give

battledrones.bypass.drone-amount

Drones:
battledrones.shop.laser
battledrones.shop.rocket
battledrones.shop.machine.gun
battledrones.shop.shield.generator
battledrones.shop.healing

battledrones.player.laser
battledrones.player.rocket
battledrones.player.machine.gun
battledrones.player.shield.generator
battledrones.player.healing
```