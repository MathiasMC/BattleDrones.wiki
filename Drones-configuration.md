The configuration for each drone is in a separate file. The files are located in separate folders corresponding to the type of drone weapons:<br>
`/BattleDrones/drones`

## General configuration:

| Variable | Datatype | Description |
|---------------|----------|-------------|
| head          | String   | Defines the drone texture. Must match any variable under `heads` in the `config.yml`. |
| min           | Integer  | Minimum damage of one shot.<br>**Note:** *When calculating damage, armor, enchantments, resistance status effect are taken into account.* |
| max           | Integer  | Maximum damage of one shot.<br>**Note:** *When calculating damage, armor, enchantments, resistance status effect are taken into account.* |
| range         | Integer  | Attack range in blocks. Also defines at what distance the drone will detect entities. |
| cooldown      | Integer  | Delay between shots in ticks. 1 tick = 0.05 sec, 1 sec = 20 ticks. |
| cost          | Integer  | Upgrade cost.<br>**Note:** *Not needed for level 1.* |
| max-ammo-slots | Integer | Defines the maximum number of available slots in the ammo menu. |
| health        | Integer  | Drone health. Players deals 1 damage per hit. |
| regen:<br>&nbsp; &nbsp;health<br>&nbsp; &nbsp;delay<br>&nbsp;| &nbsp;<br>Integer<br>Integer<br>&nbsp; | Drone health regeneration.<br>Amount of HP for regeneration.<br>Delay between regeneration in seconds.<br>**Note:** *Regeneration only works when the drone is active.* |
| hit-commands  | String   | List of commands to be executed when the drone is attacked. |
| wear-and-tear | Integer  | Defines how many shots the drone should fire to reduce its health by 1 HP. |
| run           | String   | List of commands to be executed when the drone attacks, depending on the target type.
| commands      | String   | List of commands to be executed when clicked upgrade item. |
| messages      | String   | The text above drone. |

## Extra configuration:

- Energy
    - Laser drone
- Kinetic
    - Machine gun drone
- Explode
    - Rocket drone
- Protective
    - Shield generator drone
    - Healing drone
- Special
    - Flamethrower drone

### Laser drone
[Go back](#extra-configuration)

### Machine gun drone
[Go back](#extra-configuration)

### Rocket drone
[Go back](#extra-configuration)

### Shield generator drone
[Go back](#extra-configuration)

### Healing drone
[Go back](#extra-configuration)

### Flamethrower drone
[Go back](#extra-configuration)