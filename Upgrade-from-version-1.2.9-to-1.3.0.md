# Changelog

* API (Drone Registry and events) you can create completely custom drones
* BattleDrones own drones is added via the API
* New command /bd update (to push updates to the gui files no need to manually add if i add a new drone)
* Fixed it will load player data and drone data when requesting
* Removed save schedule will be handled in the plugin
* WorldGuard fixed `__global__` region does not work
* Rocket drone projectile will now not explode when hit grass, tall grass
* Improved the main follow task and shooting for better performence
* Fixed you can bypass the max drone amount by using quick swap
* Knockback corrected you will now be thrown the correct way now
* You can now use bow/dispenser with arrows to damage drones
* Drone controller can now take damage/break when you use it configurable
* If you shift + LMB you can make the drone fly after the target
* Added permissions for drone controller and ammo (infinite) see wiki
* Fixed if drone has target and fly into an area where not allowed to target it will remove the current target
* Fixed lightning drone will not return name from language.yml
* Particles on quick swap
* Drone will now spawn on the correct position instead of above head

# How to update
Any previous versions is not compatible re created the internal code to work you can register custom drones with the API and it is quite easy

You need to delete everything but not the database that is still valid