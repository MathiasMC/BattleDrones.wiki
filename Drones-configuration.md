The configuration for each drone is in a separate file. The files are located in separate folders corresponding to the type of drone weapons:<br>
`/BattleDrones/drones`

## General configuration:

| Variable | Datatype | Description |
|---------------|----------|-------------|
| model&#x2011;data | Integer | Defines the drone custom 3D model and texture.<br>You must first create it. *Remove if do not use it*. |
| model&#x2011;data&#x2011;gui | Integer | Defines the drone custom 2D model and texture (for drone menu).<br>You must first create it. *Remove if do not use it*. |
| find-target   | Integer  | Defines the interval between area scans in ticks. |
| head          | String   | Defines the drone texture. Must match any variable under `heads` in the `config.yml`. |
| position:<br>&nbsp; &nbsp;x: 1.575<br>&nbsp; &nbsp;y: 2<br>&nbsp; &nbsp;z: 1.575 | &nbsp;<br>Double | Defines the drone position in the x y z.<br>x z if the same value it is a circle around player<br>but you can create some awesome shapes around player if you have the values a little bit off like x: 1.875 z: 1.575 |
| follow:<br>&nbsp; &nbsp;close: <br>&nbsp; &nbsp; &nbsp;range: 5<br>&nbsp; &nbsp;middle: <br>&nbsp; &nbsp; &nbsp;range: 5<br>&nbsp; &nbsp;far: <br>&nbsp; &nbsp; &nbsp;range: 6<br>&nbsp; &nbsp; &nbsp;speed: 0.14 | &nbsp;<br>Double | Follow speed and range if in follow target mode |
| block-check:<br>&nbsp; &nbsp;- WATER<br>&nbsp; &nbsp;- LAVA<br>&nbsp; &nbsp;- VINE   | List  | List of blocks the drone cannot shoot thru |
| worldguard:<br>&nbsp; &nbsp;damage: [] <br>&nbsp; &nbsp;players: [] <br>&nbsp; &nbsp;animals: [] <br>&nbsp; &nbsp;monsters: [] | List | Disable attack & drone damage in regions |
| min           | Integer  | Minimum damage/heal of one shot/explode/ability. |
| max           | Integer  | Maximum damage/heal of one shot/explode/ability. |
| range         | Integer  | Attack range in blocks. Also defines at what distance the drone will detect entities. |
| cooldown      | Integer  | Delay between shots/ability use in ticks. 1 tick = 0.05 sec, 1 sec = 20 ticks. |
| angle         | Double   | Custom Euler angle of the drone along X-axis ("face tilt") during shooting. Currently relevant only for mortar drone, but can be used for any type of drone by adding in the drone config. |
| cost          | Integer  | Upgrade cost.<br>**Note:** *Not needed for level 1.* |
| max&#x2011;ammo&#x2011;slots | Integer | Defines the maximum number of available slots in the ammo menu. |
| health        | Integer  | Drone health. Players deals 1 damage per hit. |
| healing:<br>&nbsp; &nbsp;health<br>&nbsp; &nbsp;delay<br>&nbsp;| &nbsp;<br>Integer<br>Integer<br>&nbsp; | Drone health regeneration.<br>Amount of HP for regeneration.<br>Delay between regeneration in seconds.<br>**Note:** *Regeneration only works when the drone is active.* |
| hit-commands  | String   | List of commands to be executed when the drone is attacked. |
| wear-and-tear | Integer  | Defines how many shots the drone should fire to reduce its health by 1 HP. |
| park          | Integer  | Park cost. Delete this to disable. |
| run           | String   | List of commands to be executed when the drone attacks/heals/use ability, depending on the target type.
| killed           | String   | List of commands to be executed when the drone has killed the target.
| commands      | String   | List of commands to be executed when clicked upgrade item. |
| name, text      | String   | The text above drone you can disable it by using example searching: '' (cannnot be removed). |

## Extra configuration

- Energy
    - [Laser drone](#laser-drone)
- Kinetic
    - [Machine gun drone](#machine-gun-drone)
- Explode
    - [Rocket drone](#rocket-drone)
    - [F&F missile drone](#ff-missile-drone)
    - [Mortar drone](#mortar-drone)
- Protective
    - [Shield generator drone](#shield-generator-drone)
    - [Healing drone](#healing-drone)
- Special
    - [Flamethrower drone](#flamethrower-drone)
    - [Lightning drone](#lightning-drone)
    - [Teleport drone](#teleport-drone)
---
### Laser drone:
| Variable | Datatype | Description |
|---------------|----------|-------------|
| chance        | Double   | The drone deals minimal damage at all times. This variable defines the chance of damage deal from the `min-max` range.<br>Must be between 0.00-1.00 (0.01 = 1 %). |
| knockback     | Double   | Defines the distance at which the target will be thrown in blocks. One decimal can be used: 0.5, 1.8, etc. |

**Note:** When calculating damage for this drone, armor, `protection` enchantment, `resistance` status effect are taken into account.

[Go back](#extra-configuration)

---
### Machine gun drone:
| Variable | Datatype | Description |
|---------------|----------|-------------|
| chance        | Double   | The drone deals minimal damage at all times. This variable defines the chance of damage deal from the `min-max` range.<br>Must be between 0.00-1.00 (0.01 = 1 %). |

**Note:** When calculating damage for this drone, armor, `protection` enchantment, `resistance` status effect are taken into account.

[Go back](#extra-configuration)

---
### Rocket drone:
| Variable | Datatype | Description |
|---------------|----------|-------------|
| rocket-head   | String   | Defines the rocket texture. Must match any variable under `heads` in the `config.yml`. |
| rocket-speed  | Double   | Defines the rocket speed. One decimal can be used: 0.5, 1.8, etc. |
| rocket-time   | Integer  | Time to live for the rocket, seconds. |
| rocket-radius | Integer  | Damage radius in blocks which the rocket will deal damage. |
| rocket-explosion  | Boolean  | Defines if it should create an explosion on rocket hit. |
| rocket-explosion-power  | Integer  | If enabled, power of the explosion. |
| rocket-explosion-fire  | Boolean  | If enabled, create fire on explosion. |
| rocket-explosion-block  | Boolean  | If enabled, damage blocks. |
| explode       | String | List of commands that will be executed when the rocket explodes, depending on the entities type that are damaged. |

**Note:** When calculating damage for this drone, armor, `protection` enchantment, `resistance` status effect are taken into account.

[Go back](#extra-configuration)

---
### F&F missile drone:
| Variable | Datatype | Description |
|---------------|----------|-------------|
| rocket-head   | String   | Defines the rocket texture. Must match any variable under `heads` in the `config.yml`. |
| rocket-speed  | Double   | Defines the rocket speed. One decimal can be used: 0.5, 1.8, etc. |
| rocket-time   | Integer  | Time to live for the rocket, seconds. |
| rocket-radius | Integer  | Damage radius in blocks which the rocket will deal damage. |
| rocket-explosion  | Boolean  | Defines if it should create an explosion on rocket hit. |
| rocket-explosion-power  | Integer  | If enabled, power of the explosion. |
| rocket-explosion-fire  | Boolean  | If enabled, create fire on explosion. |
| rocket-explosion-block  | Boolean  | If enabled, damage blocks. |
| explode       | String | List of commands that will be executed when the rocket explodes, depending on the entities type that are damaged. |

**Note:** When calculating damage for this drone, armor, `protection` enchantment, `resistance` status effect are taken into account.

[Go back](#extra-configuration)

---
### Mortar drone
| Variable | Datatype | Description |
|---------------|----------|-------------|
| chance        | Double   | Chance of executing commands in the section `chance-commands`. Placeholder `{player}` can be used, which returns the target player's name. |
| chance-commands | String | Commands list. |
| rocket-time   | Integer  | Time to live for the rocket, seconds. |
| rocket-height | Double   | Defines the height of the projectile's flight. Calculated as `distance / rocket-height`. Where `distance` is the distance between the drone and the target. |
| rocket-radius | Integer  | Damage radius in blocks which the rocket will deal damage. |
| rocket-explosion  | Boolean  | Defines if it should create an explosion on rocket hit. |
| rocket-explosion-power  | Integer  | If enabled, power of the explosion. |
| rocket-explosion-fire  | Boolean  | If enabled, create fire on explosion. |
| rocket-explosion-block  | Boolean  | If enabled, damage blocks. |
| explode       | String | List of commands that will be executed when the rocket explodes, depending on the entities type that are damaged. |

**Note:** When calculating damage for this drone, armor, `protection` enchantment, `resistance` status effect are taken into account.

[Go back](#extra-configuration)

---
### Shield generator drone:
| Variable | Datatype | Description |
|---------------|----------|-------------|
| particle:<br>&nbsp; &nbsp;1:<br>&nbsp; &nbsp;2: | &nbsp;<br>String<br>String | Must match the effect name in `particles.yml`.<br>Particle effect when the drone's ability is ready.<br>Particle effect when the drone's ability is used. |

[Go back](#extra-configuration)

---
### Healing drone:
| Variable | Datatype | Description |
|---------------|----------|-------------|
| None | None | None. |

[Go back](#extra-configuration)

---
### Flamethrower drone:
| Variable           | Datatype | Description |
|--------------------|----------|-------------|
| projectile-speed   | Integer  | Defines how often the projectile will move in ticks. |
| projectile-space   | Double   | Defines the distance the projectile will move with frequency `projectile-speed`. |
| projectile-radius  | Double   | Defines the distance around the projectile at which the entity can be detected. |
| setfire-chance     | Double   | Defines the chance to set target on fire.<br>Must be between 0.00-1.00 (0.01 = 1 %). |
| burning-time       | Integer  | Defines the target burning time in seconds. Each new ignite updates this timer. |

[Go back](#extra-configuration)

---
### Lightning drone:
| Variable           | Datatype | Description |
|--------------------|----------|-------------|
| target-dead     | Integer   | Check if target is killed after x amount of ticks. |
| setfire-chance     | Double   | Defines the chance to set target on fire.<br>Must be between 0.00-1.00 (0.01 = 1 %). |
| burning-time       | Integer  | Defines the target burning time in seconds. Each new ignite updates this timer. |
| explosion  | Boolean  | Defines if it should create an explosion on lightning hit. |
| explosion-chance     | Double   | 0.00-1.00, Chance to create an explosion. |
| explosion-power  | Integer  | If enabled, power of the explosion. |
| explosion-fire  | Boolean  | If enabled, create fire on explosion. |
| explosion-block  | Boolean  | If enabled, damage blocks. |
| radius  | Double  | Damage radius in blocks which the lightning will deal damage. |

[Go back](#extra-configuration)

---
### Teleport drone:
| Variable           | Datatype | Description |
|--------------------|----------|-------------|
| teleport  | Double  | Distance from target to teleport to drone. |
| ammo      | Integer  | Ammo cost to teleport. |
| ammo, teleport-commands, teleport-cancelled      | List  | List of commands. |

[Go back](#extra-configuration)

---