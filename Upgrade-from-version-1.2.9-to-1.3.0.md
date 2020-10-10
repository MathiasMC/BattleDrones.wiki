# Changelog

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

# How to update
### config.yml
Replace or add missing paths
```yaml
coming soon
```

### language.yml
`language.yml` Replace or add missing paths
```yaml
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