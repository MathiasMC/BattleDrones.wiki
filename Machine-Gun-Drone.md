The machine gun drone is in the category with kinetic

File: `drones/kinetic/machine_gun.yml`

| Variable | Datatype | Description |
|---------------|----------|-------------|
| head          | String   | Defines the drone texture. Must match any variable under `heads` in the `config.yml`. |
| min           | Integer  | Minimum damage of one shot.<br/>*Note. When calculating damage, armor, enchantments, resistance status effect are taken into account.* |
| max           | Integer  | Maximum damage of one shot.<br/>*Note. When calculating damage, armor, enchantments, resistance status effect are taken into account.* |
| range         | Integer  | Attack range in blocks. |
| cooldown      | Integer  | Delay between shots in ticks. 1 tick = 0.05 sec, 1 sec = 20 ticks. |
| accuracy      | Double   | Chance to hit max damage. Must be between 0.00-1.00 (0.01 = 1 %). |
| cost          | Integer  | Upgrade cost.<br/>*Note. Not needed for level 1* |
| knockback     | Double  | Defines the distance at which the target will be thrown in blocks. One decimal can be used: 0.5, 1.8, etc. |
| max-ammo-slots | Integer | Defines the maximum number of available slots in the ammo menu. |
| health        | Integer  | Drone health. Players deals 1 damage per hit. |
| regen:<br/>>  health<br/>> delay<br/>--| -<br/>Integer<br/>Integer<br/>- | Drone health regeneration.<br/>Amount of HP for regeneration.<br/>Delay between regeneration in seconds.<br/>*Note. Regeneration only works when the drone is active.* |
| hit-commands  | String | A list of commands to be executed when the drone is attacked. |

`particle-line` is the line of particles it creates

`wear-and-tear` amount of ammo used to -1 hp

`run` this section is run every time an drone shoots

`commands` is the upgrade commands

`messages` the text above drone