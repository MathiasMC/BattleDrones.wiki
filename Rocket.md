The laser drone is in the category with explode

File: `drones/explode/rocket.yml`

| Variable | Datatype | Description |
|---------------|----------|-------------|
| head          | String   | Defines the drone texture. Must match any variable under `heads` in the `config.yml`. |
| min           | Integer  | Minimum damage of one shot.<br/>*Note. When calculating damage, armor, enchantments, resistance status effect are taken into account.* |
| max           | Integer  | Maximum damage of one shot.<br/>*Note. When calculating damage, armor, enchantments, resistance status effect are taken into account.* |
| range         | Integer  | Attack range in blocks. |
| cooldown      | Integer  | Delay between shots in ticks. 1 tick = 0.05 sec, 1 sec = 20 ticks. |
| rocket-head   | String  | Defines the rocket texture. Must match any variable under `heads` in the `config.yml`. |
| rocket-speed  | Double  | Defines the speed at which it will be traveling at. One decimal can be used: 0.5, 1.8, etc. |
| rocket-time  | Integer  | Time to live for the rocket. seconds |
| rocket-radius  | Integer  | Damage radius in blocks which the rocket will deal damage. |
| rocket-explosion  | Boolean  | Defines if it should create an explosion on rocket hit. |
| rocket-explosion-power  | Integer  | If enabled. power of the explosion. |
| rocket-explosion-fire  | Boolean  | If enabled. create fire on explosion. |
| rocket-explosion-block  | Boolean  | If enabled. damage blocks. |
| cost          | Integer  | Upgrade cost.<br/>*Note. Not needed for level 1* |
| max-ammo-slots | Integer | Defines the maximum number of available slots in the ammo menu. |
| health        | Integer  | Drone health. Players deals 1 damage per hit. |
| regen:<br/>>  health<br/>> delay<br/>--| -<br/>Integer<br/>Integer<br/>- | Drone health regeneration.<br/>Amount of HP for regeneration.<br/>Delay between regeneration in seconds.<br/>*Note. Regeneration only works when the drone is active.* |
| hit-commands  | String | A list of commands to be executed when the drone is attacked. |