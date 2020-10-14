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
### config.yml
Replace or add missing paths
```yaml
# Quick spawn/despawn drone with the key you swap items from main hand, off hand
swap:
  # Will require a server restart to take effect
  use: true

  # Cost (vault support) (to disable drone) 0 to disable
  cost: 100

  # Shift + swap key?
  shift: true

  particle:

    activate:
      use: true

      # List of particles to display on drone spawn
      list:
        - activate
        - activate-1
        - activate-2
        - activate-3

    deactivate:
      use: true

      # List of particles to display on drone spawn
      list:
        - deactivate
        - deactivate-1
        - deactivate-2
        - deactivate-3

# Drone controller (you can get the controller by using /bd give controller <player> <range>)
controller:

  use: true

  NAME: '&dDrone controller'
  LORE:
    - '&f-----------------'
    - ''
    - '&7LMB to select target'
    - ''
    - '&7RMB to remove target'
    - ''
    - '&7Shift + RMB to switch mode'
    - ''
    - '&7Shift + LMB to follow target'
    - ''
    - '&7Range: &6{range}'
    - ''
    - '&7Only works if has active drone'
    - ''
    - '&f-----------------'
  MATERIAL: GOLDEN_AXE

  follow:
    # Cost (vault support) (to use follow) 0 to disable
    cost: 50

  # Damage item 0 to disable
  damage:
    select: 2
    remove: 1
    follow: 5
    automatic: 1
    manual: 1

  # Exclude entity´s (Example silverfish) (entity´s in this list cannot be selected as target)
  exclude:
    - villager
    - vindicator
    - iron_golem
    - silverfish
    # armor_stand is not recommended to remove (you can select your own drone and will cause errors)
    - armor_stand

  # Line of particles when selecting a target
  particle:
    use: true
    r: 255
    g: 255
    b: 255
    size: 1
    amount: 1
    space: 1.8

# Follow path
follow:

  close:
    # Range it will apply new speed (drone distance to target is lower than range)
    range: 5
    # Speed the drone will fly (0.value is recommend or it will be too fast)
    speed: 0.25

  middle:
    speed: 0.2

  far:
    # Range it will apply new speed (drone distance to target is higher than range)
    range: 6
    speed: 0.14

  # You can add as many as you want this is an big circle and small circle with locations around target
  # Example high point and low point in the y axis
  locations:
    1:
      # Distance is the amount of points in the circle (only integers)
      distance: 10
      # Radius and y-offset can be values of 0.0 example)
      radius: 4
      y-offset: 1.2
    2:
      # Distance is the amount of points in the circle (only integers)
      distance: 16
      # Radius and y-offset can be values of 0.0 example)
      radius: 8
      y-offset: 2.9
    3:
      # Distance is the amount of points in the circle (only integers)
      distance: 20
      # Radius and y-offset can be values of 0.0 example)
      radius: 12
      y-offset: 4.8
```

### language.yml
`language.yml` Replace or add missing paths
```yaml
update:
  permission:
    - 'battledrones message {player} &7[&dBattleDrones&7] &cYou dont have access to use this command!'
controller:
  permission:
    - 'battledrones actionbar {player} 0 &6{drone} &cYou dont have access to use the drone controller'
  select:
    - 'battledrones actionbar {player} 0 &6{drone} &aselected &d{target}'
  found:
    - 'battledrones actionbar {player} 0 &6{drone} &aNo target found, try again'
  cannot:
    - 'battledrones actionbar {player} 0 &6{drone} &c{target} cannot be selected'
  far:
    - 'battledrones actionbar {player} 0 &6{drone} &c{target} cannot be selected you are too far away'
  location:
    - 'battledrones actionbar {player} 0 &6{drone} &c{target} cannot be selected at this location'
  plugin:
    - 'battledrones actionbar {player} 0 &6{drone} &c{target} cannot be selected you are an ally'
  remove:
    - 'battledrones actionbar {player} 0 &6{drone} &d{target} &ais now removed as target'
  no-target:
    - 'battledrones actionbar {player} 0 &6{drone} &cYou dont currently have any target'
  manual:
    - 'battledrones actionbar {player} 0 &6{drone} &aMode is now set to manual'
  automatic:
    - 'battledrones actionbar {player} 0 &6{drone} &aMode is now set to automatic'
  follow-permission:
    - 'battledrones actionbar {player} 0 &6{drone} &cYou dont have access to use follow'
  follow-no-target:
    - 'battledrones actionbar {player} 0 &6{drone} &cYou dont currently have any target'
  follow-select:
    - 'battledrones actionbar {player} 0 &6{drone} &awill now follow &d{target}'
  follow-select-cost:
    - 'battledrones actionbar {player} 0 &6{drone} &awill now follow &d{target} &7(cost &a{cost}&7)'
  follow-select-enough:
    - 'battledrones actionbar {player} 0 &6{drone} &cNot enough coins to use follow target!'
  follow-remove:
    - 'battledrones actionbar {player} 0 &6{drone} &d{target} &ais now removed as follow target'
drone-name:
  laser: 'Laser'
  rocket: 'Rocket'
  faf_missile: 'F&&fF Missile'
  mortar: 'Mortar'
  machine_gun: 'Machine Gun'
  shield_generator: 'Shield Generator'
  healing: 'Healing'
  flamethrower: 'Flamethrower'
  lightning: 'Lightning'
```

### particles.yml
`particles.yml` add missing paths
```yaml
activate:
  type: circle
  particle: REDSTONE
  distance: 12
  radius: 0.8
  amount: 6
  size: 1
  rgb:
    r: 34
    g: 188
    b: 60
  y-offset: 0.4
activate-1:
  type: circle
  particle: REDSTONE
  distance: 12
  radius: 1.1
  amount: 6
  size: 1
  rgb:
    r: 30
    g: 159
    b: 52
  y-offset: 0.8
activate-2:
  type: circle
  particle: REDSTONE
  distance: 12
  radius: 1.3
  amount: 6
  size: 1
  rgb:
    r: 25
    g: 132
    b: 43
  y-offset: 1.2
activate-3:
  type: circle
  particle: REDSTONE
  distance: 12
  radius: 1.3
  amount: 6
  size: 1
  rgb:
    r: 19
    g: 105
    b: 34
  y-offset: 1.6
deactivate:
  type: circle
  particle: REDSTONE
  distance: 12
  radius: 0.8
  amount: 6
  size: 1
  rgb:
    r: 215
    g: 31
    b: 31
  y-offset: 0.4
deactivate-1:
  type: circle
  particle: REDSTONE
  distance: 12
  radius: 1.1
  amount: 6
  size: 1
  rgb:
    r: 179
    g: 32
    b: 32
  y-offset: 0.8
deactivate-2:
  type: circle
  particle: REDSTONE
  distance: 12
  radius: 1.3
  amount: 6
  size: 1
  rgb:
    r: 145
    g: 27
    b: 27
  y-offset: 1.2
deactivate-3:
  type: circle
  particle: REDSTONE
  distance: 12
  radius: 1.3
  amount: 6
  size: 1
  rgb:
    r: 108
    g: 21
    b: 21
  y-offset: 1.6
```

# Drone files
You need to add this to every drone file in the drones folder (same section as AMMO path like this)
```yaml
  # Ammo used by this drone and it must match (/bd give ammo)
  AMMO:
    NAME: '&6Laser Ammo'
    LORES:
      - '&fThis is your drone ammo'
    MATERIAL: REDSTONE
    OPTIONS:
      - GLOW

  # Whitelist player item used by this drone
  # You can replace head with example MATERIAL: REDSTONE
  WHITELIST:
    NAME: '&6{player}'
    LORES:
      - '&cRight Click to remove this player'
      - '&cfrom the whitelist'
    HEAD: whitelist
```



# GUI Files (gui/shop)
# You can skip this step if you run /bd update confirm (it will override current configurations in the gui)

```yaml
You need to add to every file gui/shop but not shop.yml

under the shop drone item remove OPTIONS and replace it with the correct droneName!
example

21:
  NAME: '&6Lightning drone'
  LORES:
    - '&f-----------------'
    - '&fDrones armed with'
    - '&flightning weapons.'
    - ' '
    - '&7Cost: 100 coin(s)'
  HEAD: lightning-1
  AMOUNT: 1
  # Here type of drone
  DRONE: lightning
  SHOP-COMMANDS:
    BOUGHT:
      - 'battledrones message {player} &7[&dBattleDrones&7] &aYou have bought the &6Lightning Drone&a!'
    COINS:
      - 'battledrones message {player} &7[&dBattleDrones&7] &cYou dont have enough coins to buy the drone!'
    HAVE:
      - 'battledrones message {player} &7[&dBattleDrones&7] &cYou already have bought the drone!'
    PERMISSION:
      - 'battledrones message {player} &7[&dBattleDrones&7] &cYou dont have access to buy this lightning drone.'
  COST: 100
```

 ```yaml
and for the shop.yml you need for every category remove OPTIONS and replace it wit the correct category name

23:
  NAME: '&6Protective'
  LORES:
    - '&f-----------------'
    - '&fDrones armed with'
    - '&fprotective systems.'
    - ' '
    - '&7Click to open category'
  MATERIAL: SHIELD
  AMOUNT: 1
  CATEGORY: protective
```


# GUI File (gui/player/player.yml)
# You can skip this step if you run /bd update confirm (it will override current configurations in the gui)
```yaml
you need for every category remove OPTIONS and replace it wit the correct category name

23:
  NAME: '&6Protective'
  LORES:
    - '&f-----------------'
    - '&fDrones armed with'
    - '&fprotective systems.'
    - ' '
    - '&7Click to open category'
  MATERIAL: SHIELD
  AMOUNT: 1
  CATEGORY: protective
```