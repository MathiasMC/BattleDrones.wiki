The laser drone is in the category with energy

File: `drones/energy/laser.yml`

| Variable | Datatype | Description |
|---------------|----------|-------------|
| head          | String   | Defines the drone texture. Must match any variable under `heads` in the `config.yml`. |
| min           | Integer  | Minimum damage of one shot.<br/>*Note. When calculating damage, armor, enchantments, resistance status effect are taken into account.* |
| max           | Integer  | Maximum damage of one shot.<br/>*Note. When calculating damage, armor, enchantments, resistance status effect are taken into account.* |
| range         | Integer  | Attack range in blocks. Also defines at what distance the drone will detect entities. |
| cooldown      | Integer  | Delay between shots in ticks. 1 tick = 0.05 sec, 1 sec = 20 ticks. |
| accuracy      | Double   | Chance to hit max damage. Must be between 0.00-1.00 (0.01 = 1 %). |
| cost          | Integer  | Upgrade cost.<br/>*Note. Not needed for level 1* |
| knockback     | Double   | Defines the distance at which the target will be thrown in blocks. One decimal can be used: 0.5, 1.8, etc. |
| max-ammo-slots | Integer | Defines the maximum number of available slots in the ammo menu. |
| health        | Integer  | Drone health. Players deals 1 damage per hit. |
| regen:<br/>>  health<br/>> delay<br/>--| -<br/>Integer<br/>Integer<br/>- | Drone health regeneration.<br/>Amount of HP for regeneration.<br/>Delay between regeneration in seconds.<br/>*Note. Regeneration only works when the drone is active.* |
| hit-commands  | String   | List of commands to be executed when the drone is attacked. |
| particle-line | -        | Laser particle effect. It is not recommended to change anything except RGB colors.
| wear-and-tear | Integer  | Defines how many shots the drone should fire to reduce its health by 1 HP. |
| run           | String   | List of commands to be executed when the drone attacks, depending on the target type.
| commands      | String   | List of commands to be executed when clicked upgrade item. |
| messages      | String   | The text above drone. |

...