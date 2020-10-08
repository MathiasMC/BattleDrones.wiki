To upgrade you need to add and change some things in config.yml and language.yml

config.yml you need to add 2 sections
```yaml
# Quick spawn/despawn drone with the key you swap items from main hand, off hand
swap:
  # Will require a server restart to take effect
  use: true

  # Cost (vault support) (to disable drone) 0 to disable
  cost: 100

  # Shift + swap key?
  shift: true

  # Default mode on drone spawn (automatic or manual) ( true or false )
  automatic: true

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
    - '&7Range: &6{range}'
    - ''
    - '&7Only works if has active drone'
    - ''
    - '&f-----------------'
  MATERIAL: BLAZE_ROD

  # Default mode on drone spawn (automatic or manual) ( true or false )
  automatic: true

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
```

language.yml you need to add 

```yaml
swap:
  activate:
    - 'battledrones actionbar {player} 0 &6{drone} &aspawned!'
  deactivate:
    - 'battledrones actionbar {player} 0 &6{drone} &aremoved!'
  deactivate-cost:
    - 'battledrones actionbar {player} 0 &6{drone} &aremoved &7(cost &a{cost}&7)'
  enough:
    - 'battledrones actionbar {player} 0 &6{drone} &cNot enough coins to use quick swap!'
controller:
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
    - 'battledrones actionbar {player} 0 &6{drone} &c{target} is now removed as target'
  no-target:
    - 'battledrones actionbar {player} 0 &6{drone} &cYou dont currently have any target'
  manual:
    - 'battledrones actionbar {player} 0 &6{drone} &aMode is now set to manual'
  automatic:
    - 'battledrones actionbar {player} 0 &6{drone} &aMode is now set to automatic'
```

you need to change these sections:
```yaml
give:
  permission:
    - 'battledrones message {player} &7[&dBattleDrones&7] &cYou dont have access to use this command!'
  usage:
    - 'battledrones message {player} &7[&dBattleDrones&7] &cUsage: /battledrones give ammo, controller'
  online:
    - 'battledrones message {player} &7[&dBattleDrones&7] &cThe player is not online!'
  ammo:
    usage:
      - 'battledrones message {player} &7[&dBattleDrones&7] &cUsage: /battledrones give ammo <droneType> <player> <1-64>'
    message:
      - 'battledrones message {player} &7[&dBattleDrones&7] &aAdded &6{amount} {drone} &aammo to &6{target}'
    number:
      - 'battledrones message {player} &7[&dBattleDrones&7] &cNot a number or the amount must only be between 1-64!'
  controller:
    usage:
      - 'battledrones message {player} &7[&dBattleDrones&7] &cUsage: /battledrones give controller <player> <range>'
    message:
      - 'battledrones message {player} &7[&dBattleDrones&7] &aAdded &6controller &ato &6{target}'
    number:
      - 'battledrones message {player} &7[&dBattleDrones&7] &cNot a number or the amount must be over 0!'

console:
  give:
    usage:
      - '&7[&dBattleDrones&7] &cUsage: /battledrones give ammo, controller'
    online:
      - '&7[&dBattleDrones&7] &cThe player is not online!'
    ammo:
      usage:
        - '&7[&dBattleDrones&7] &cUsage: /battledrones give ammo <droneType> <player> <1-64>'
      message:
        - '&7[&dBattleDrones&7] &aAdded &6{amount} {drone} &aammo to &6{target}'
      number:
        - '&7[&dBattleDrones&7] &cNot a number or the amount must only be between 1-64!'
    controller:
      usage:
        - '&7[&dBattleDrones&7] &cUsage: /battledrones give controller <player> <range>'
      message:
        - '&7[&dBattleDrones&7] &aAdded &6controller &ato &6{target}'
      number:
        - '&7[&dBattleDrones&7] &cNot a number or the amount must be over 0!'
```