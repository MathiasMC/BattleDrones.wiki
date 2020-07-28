**This file contains preconfigured particle effects that can be used in drone configuration.**

Depending on the type of effect, each effect config contains a different set of variables. Also in each set of variables there are constant variables that cannot be removed, as well as extra variables that must be added depending on the drone to which the particle effect will be applied. If you added a custom effect, then the changes will take effect after the server is restarted.<br/>
**Note.** *Not all particles can be used. Only for particle `REDSTONE` can a custom color and size be applied.*

# Sphere
Creates a sphere of particles.

General config:
```yaml
sphere_effect:
  type: sphere
  particle: REDSTONE
  radius: 3.8
  distance: 10
  amount: 1
  size: 1
  rgb:
    r: 255
    g: 125
    b: 0
  y-offset: 0.4
```
| Variable      | Datatype | Description |
|---------------|----------|-------------|
| type          | String   | Effect type. Must be `sphere`. |
| particle      | String   | Particle type. List of all particles can be found at the [link](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Particle.html). |
| radius        | Double   | Sphere radius in blocks. |
| distance      | Integer  | Defines the rotation angle for calculating the next particle's coordinate as `π / distance`. The larger this value, the more particles will form the sphere.<br>**Important.** *This affects performance. For example, if the value is `10`, 1100 particles will be displayed and, accordingly, 1100 calculations will be performed for each particle coordinate. If this value is `20`, then 8400 particles will be displayed and, accordingly, 8400 calculations will be performed for each particle coordinate.* |
| amount        | Integer  | Number of particles in each coordinate. |
| size          | Integer  | Particle size. |
| rgb           | Integer  | Defines the particle color in RGB format. |
| y-offset      | Double   | Defines the shift of sphere center along the y-axis. |
---
### Extra variables

Shield-generator drone:
| Variable      | Datatype | Description |
|---------------|----------|-------------|
| delay         | Integer  | Defines the delay in ticks between the sphere display around the drone when it and its shield is active. |
---
Rocket drone (rocket jet effect):
| Variable      | Datatype | Description |
|---------------|----------|-------------|
| tick          | Integer  | Defines how often the sphere will appear, the center of which is the rocket coordinates.<br/>**Note.** *The lower this value, the lower performance.* |
| delay         | Integer  | Defines the delay before the appearance of the sphere in ticks. This is necessary for the sphere to appear behind the rocket rather than around it to create a more realistic jet effect. |

# Circle
Creates a circle in the XZ plane (horizontally).<br/>
*Currently this effect can only be applied to the shield-generator drone.*

General config:
```yaml
circle_effect:
  type: circle
  particle: REDSTONE
  radius: 3.8
  distance: 10
  amount: 1
  size: 1
  rgb:
    r: 255
    g: 125
    b: 0
  y-offset: 0.4
```
| Variable      | Datatype | Description |
|---------------|----------|-------------|
| type          | String   | Effect type. Must be `circle`. |
| particle      | String   | Particle type. List of all particles can be found at the [link](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Particle.html). |
| radius        | Double   | Circle radius in blocks. |
| distance      | Integer  | Defines the rotation angle for calculating the next particle's coordinate as `π / distance`. The larger this value, the more particles will form the circle. |
| amount        | Integer  | Number of particles in each coordinate. |
| size          | Integer  | Particle size. |
| rgb           | Integer  | Defines the particle color in RGB format. |
| y-offset      | Double   | Defines the shift of circle center along the y-axis. |
---
### Extra variables

Shield-generator drone:
| Variable      | Datatype | Description |
|---------------|----------|-------------|
| delay         | Integer  | Defines the delay in ticks between the circle display around the drone when it and its shield is active. |
---
# Line
Creates a beam of particles.

General config:
```yaml
line-effect:
  type: line
  particle: FLAME
  space: 0.1
  amount: 1
  size: 3
  rgb:
    r: 255
    g: 165
    b: 0
  y-offset: 0.4
  delay: 0
```
| Variable      | Datatype | Description |
|---------------|----------|-------------|
| type          | String   | Effect type. Must be `line`. |
| particle      | String   | Particle type. List of all particles can be found at the [link](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Particle.html). |
| space         | Double   | Distance between particles in blocks. |
| amount        | Integer  | Number of particles in each coordinate. |
| size          | Integer  | Particle size. |
| rgb           | Integer  | Defines the particle color in RGB format. |
| y-offset      | Double   | Defines the shift of all beam particles along the y-axis. |
---
### Extra variables

Machine gun drone:
| Variable      | Datatype | Description |
|---------------|----------|-------------|
| distance      | Double   | Defines the beam length in blocks that starts from the drone. |
---

Flamethrower drone:
| Variable      | Datatype | Description |
|---------------|----------|-------------|
| distance      | Double   | Defines the beam length in blocks that starts from the projectile. |
