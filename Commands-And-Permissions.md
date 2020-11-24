# Command permissions.

**Main plugin command:** `/battledrones`, `/bd`.

> `battledrones`<br>
> Description: Main command permission node.<br>
> **Note:** Without this node, there will be no access to any command.

## Player commands

> `battledrones.player.*`<br>
> Description: Access to all player commands.

> `/battledrones help`<br>
> `battledrones.player.help`<br>
> Description: Opens help page.

> `/battledrones shop`<br>
> `battledrones.player.shop`<br>
> Description: Opens the drone shop.

> `/battledrones menu`<br>
> `battledrones.player.menu`<br>
> Description: Opens the drone menu.

> `/battledrones drone`<br>
> `battledrones.player.drone`<br>
> Description: Opens menu of the currently active drone.

> `/battledrones activate <drone>`<br>
> `battledrones.player.activate`<br>
> Description: Activates the drone.<br>
> **Note.** Drone must be unlocked.

> `/battledrones deactivate`<br>
> `battledrones.player.deactivate`<br>
> Description: Deactivates current active drone.

> `/battledrones park`<br>
> `battledrones.player.park`<br>
> Description: Park/unpark the drone in current position.

> `/battledrones move`<br>
> `battledrones.player.move`<br>
> Description: Move the drone to your current location if in stationary mode.

> `battledrones.player.controller`<br>
> Description: Access to use controller

> `battledrones.player.controller.follow`<br>
> Description: Access to use follow target with the controller

## Admin commands

> `/battledrones update`<br>
> `battledrones.admin.update`<br>
> Description: Push new drone to gui files.

> `battledrones.admin.*`<br>
> Description: Access to all admin commands.

> `/battledrones help`<br>
> `battledrones.admin.help`<br>
> Description: Opens help page.

> `/battledrones reload all/config/drones/gui/heads/language/particles`<br>
> `battledrones.admin.reload`<br>
> Description: Reload plugin configuration.

> `/battledrones shop <player>`<br>
> `console only`<br>
> Description: Opens the drone shop for specific player.

> `/battledrones menu <player>`<br>
> `console only`<br>
> Description: Opens the drone menu for specific player.

> `/battledrones save`<br>
> `battledrones.admin.save`<br>
> Description: Saves cached data to the database.

> `/battledrones unlock <droneType> <player>`<br>
> `battledrones.admin.unlock`<br>
> Description: Adds a drone to a player's drone menu.

> `/battledrones lock <droneType> <player>`<br>
> `battledrones.admin.lock`<br>
> Description: Removes a drone from a player's drone menu.

> `/battledrones activate <drone> <player>`<br>
> `console only`<br>
> Description: Activates the drone.<br>
> **Note.** Drone must be unlocked.

> `/battledrones deactivate all/drone/player <waitTime>`<br>
> `battledrones.admin.deactivate`<br>
> Description: Deactivates drone(s).<br>
> `all` - all drones on the whole server.<br>
> `drone` - specific drone type on the whole server.<br>
> `player` - drone of specific player.<br>
> `waitTime` - during this time, player(s) will not be able to activate any other drone, seconds.

> `/battledrones park <player>`<br>
> `console only`<br>
> Description: Park/unpark the drone in current position of specific player.

> `/battledrones group set <player> <groupName>`<br>
> `battledrones.admin.group`<br>
> Description: Assigns a group to a player.<br>
> **Note:** The group must be preconfigured in each drone config. By default, in the configs is only one group `default`.

> `/battledrones group reset <player>`<br>
> `battledrones.admin.group`<br>
> Description: Reset a player's group to default.<br>

> `/battledrones message <player> <message>`<br>
> `battledrones.admin.message`<br>
> Description: Sends a message to a player.

> `/battledrones actionbar <player> <time> <text>`<br>
> `battledrones.admin.actionbar`<br>
> Description: Sends a actionbar message to a player.<br>
> `time` - defines display time in seconds.

> `battledrones broadcast null/<permission> <message>`<br>
> `battledrones.admin.broadcast`<br>
> `bukkit.broadcast.user`<br>
> Description: Sends a broadcast message.<br>
> `null` - for all players.<br>
> `permission` - only players with a specific permission node will see the message.<br>
> **Note:** Both permission nodes above is required.

> `/battledrones coins set/add/remove <player> <amount>`<br>
> `battledrones.admin.coins`<br>
> Description: Sets/adds/removes coins to a player.<br>
> **Note:** This command is relevant only if `vault` is disabled in the config.yml.

> `/battledrones give ammo <droneType> <player> <amount>`<br>
> `battledrones.admin.give`<br>
> Description: Gives a player ammo.<br>
> **Note:** `amount` must be 1-64.

> `/battledrones give controller <player> <range>`<br>
> `battledrones.admin.give`<br>
> Description: Gives a player one drone controller.<br>

> `/battledrones sound <soundName> <world> <x> <y> <z> <volume> <pitch> (player)`<br>
> `battledrones.admin.sound`<br>
> Description: Plays sound.

> `/battledrones cleanup <drones, projectiles, all> <stopDrone - optional (true or false)>`<br>
> `battledrones.admin.cleanup`<br>
> Description: Cleanup stuck drones.
> `stopDrone` - defines if it should stop drone if player has active.<br>
> **Note:** stopDrone if not set or false and it found a drone of a player that already has one active it will not remove it, only when player has stopped the drone.

# GUI permission nodes.

> `battledrones.gui.*`<br>
> Description: Access to all GUIs.

> `battledrones.gui.shop.*`<br>
> Description: Access to purchase all drones.

> `battledrones.gui.shop.<drone>`<br>
> Description: Access to purchase the specific drone.<br>
> **Note:** `<drone>` must match file name of the drone config.

> `battledrones.gui.menu.*`<br>
> Description: Access to activate all drones.

> `battledrones.gui.menu.<drone>`<br>
> Description: Access to activate the specific drone.<br>
> **Note:** `<drone>` must match file name of the drone config.

> `battledrones.gui.toggle.*`<br>
> Description: Access to use all toggles in the drone menu.<br>

> `battledrones.gui.toggle.<type>`<br>
> Description: Access to use toggle for the specific type. (players, animals, monsters)<br>

# Bypass permissions.

> `battledrones.bypass.*`<br>
> Description: Access to all bypasses.

> `battledrones.bypass.drone-amount`<br>
> Description: Bypass the drone limit on the server.

> `battledrones.bypass.activate`<br>
> Description: Bypass waiting time for drone activation.

> `battledrones.bypass.drone-worlds.*`<br>
> Description: Bypass all world limitation for drone activation.

> `battledrones.bypass.drone-worlds.<worldName>`<br>
> Description: Bypass world limitation in specific world for drone activation.

> `battledrones.bypass.controller.durability`<br>
> Description: Bypass controller durability.

> `battledrones.bypass.ammo.*`<br>
> Description: Bypass ammo on all drones (infinite ammo)

> `battledrones.bypass.ammo.<drone>`<br>
> Description: Bypass ammo on specific drone (infinite ammo)