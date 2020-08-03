# Command permissions.

**Main plugin command:** `/battledrones`, `/bd`.

> `battledrones.command`<br>
> Description: Main command permission node.<br>
> **Note:** Without this node, there will be no access to any command.

## Player commands

> `/battledrones help`<br>
> `battledrones.command.help`<br>
> Description: Opens help page.

> `/battledrones shop`<br>
> `battledrones.command.shop`<br>
> Description: Opens the drone shop.

> `/battledrones menu`<br>
> `battledrones.command.menu`<br>
> Description: Opens the drone menu.

> `/battledrones drone`<br>
> `battledrones.command.drone`<br>
> Description: Opens menu of the currently active drone.

> `/battledrones activate <drone>`<br>
> `battledrones.command.activate`<br>
> Description: Activates the drone.<br>
> **Note.** Drone must be unlocked.

> `/battledrones deactivate`<br>
> `battledrones.command.deactivate`<br>
> Description: Deactivates current active drone.

> `/battledrones park`<br>
> `battledrones.command.park`<br>
> Description: Park/unpark the drone in current position.

## Admin commands
> `/battledrones reload all/config/drones/gui/heads/language/particles`<br>
> `battledrones.command.reload`<br>
> Description: Reload plugin configuration.

> `/battledrones shop <player>`<br>
> `console only`<br>
> Description: Opens the drone shop for specific player.

> `/battledrones menu <player>`<br>
> `console only`<br>
> Description: Opens the drone menu for specific player.

> `/battledrones save`<br>
> `battledrones.command.save`<br>
> Description: Saves cached data to the database.

> `/battledrones unlock <droneType> <player>`<br>
> `battledrones.command.unlock`<br>
> Description: Adds a drone to a player's drone menu.

> `/battledrones lock <droneType> <player>`<br>
> `battledrones.command.lock`<br>
> Description: Removes a drone from a player's drone menu.

> `/battledrones activate <drone> <player>`<br>
> `console only`<br>
> Description: Activates the drone.<br>
> **Note.** Drone must be unlocked.

> `/battledrones deactivate all/drone/player <waitTime>`<br>
> `battledrones.command.deactivate.other`<br>
> Description: Deactivates drone(s).<br>
> `all` - all drones on the whole server.<br>
> `drone` - specific drone type on the whole server.<br>
> `player` - drone of specific player.<br>
> `waitTime` - during this time, player(s) will not be able to activate any other drone, seconds.

> `/battledrones park <player>`<br>
> `console only`<br>
> Description: Park/unpark the drone in current position of specific player.

> `/battledrones group set <player> <groupName>`<br>
> `battledrones.command.group`<br>
> Description: Assigns a group to a player.<br>
> **Note:** The group must be preconfigured in each drone config. By default, in the configs is only one group `default`.

> `/battledrones group reset <player>`<br>
> `battledrones.command.group`<br>
> Description: Reset a player's group to default.<br>

> `/battledrones message <player> <message>`<br>
> `battledrones.command.message`<br>
> Description: Sends a message to a player.

> `/battledrones actionbar <player> <time> <text>`<br>
> `battledrones.command.actionbar`<br>
> Description: Sends a actionbar message to a player.<br>
> `time` - defines display time in seconds.

> `battledrones broadcast null/<permission> <message>`<br>
> `battledrones.command.broadcast`<br>
> Description: Sends a broadcast message.<br>
> `null` - for all players.<br>
> `permission` - only players with a specific permission node will see the message.

> `/battledrones coins set/add/remove <player> <amount>`<br>
> `battledrones.command.coins`<br>
> Description: Sets/adds/removes coins to a player.<br>
> **Note:** This command is relevant only if `vault` is disabled in the config.yml.

> `/battledrones give ammo <droneType> <player> <amount>`<br>
> `battledrones.command.give`<br>
> Description: Gives a player ammo.<br>
> **Note:** `amount` must be 1-64.

> `/battledrones sound <soundName> <world> <x> <y> <z> <volume> <pitch> (player)`<br>
> `battledrones.command.sound`<br>
> Description: Plays sound.

# Additional permission nodes.

> `battledrones.shop.laser`<br>
> Description: Access to purchase the laser drone.

> `battledrones.player.laser`<br>
> Description: Access to activate the laser drone.

> `battledrones.shop.rocket`<br>
> Description: Access to purchase the rocket drone.

> `battledrones.player.rocket`<br>
> Description: Access to activate the rocket drone.

> `battledrones.shop.faf.missile`<br>
> Description: Access to purchase the f&f missile drone.

> `battledrones.player.faf.missile`<br>
> Description: Access to activate the f&f missile drone.

> `battledrones.player.mortar`<br>
> Description: Access to purchase the mortar drone.

> `battledrones.shop.mortar`<br>
> Description: Access to activate the mortar drone.

> `battledrones.shop.machine.gun`<br>
> Description: Access to purchase the machine gun drone.

> `battledrones.player.machine.gun`<br>
> Description: Access to activate the machine gun drone.

> `battledrones.shop.shield.generator`<br>
> Description: Access to purchase the shield generator drone.

> `battledrones.player.shield.generator`<br>
> Description: Access to activate the shield generator drone.

> `battledrones.shop.healing`<br>
> Description: Access to purchase the healing drone.

> `battledrones.player.healing`<br>
> Description: Access to activate the healing drone.

> `battledrones.shop.flamethrower`<br>
> Description: Access to purchase the flamethrower drone.

> `battledrones.player.flamethrower`<br>
> Description: Access to activate the flamethrower drone.

# Bypass permissions.

> `battledrones.bypass.drone-amount`<br>
> Description: Bypass the drone limit on the server.

> `battledrones.bypass.activate`<br>
> Description: Bypass waiting time for drone activation.
