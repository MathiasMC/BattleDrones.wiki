Note available from version 1.3.0 (in progress updating wiki)

 * [How to add heads](#how-to-add-heads)
 * [How to register your drone](#how-to-register-your-drone)

## How to add heads
```java
DroneAPI.getInstance().getDroneHeads().put("head-name", DroneAPI.getInstance().getItemStackManager().getHeadTexture("base64"));
```

## How to register your drone class
```java
MyClass myClass = new MyClass(plugin, "droneName", "droneCategory");
myClass.register();
```

## How to make a drone with a new category

This will add your new category to the gui files automatically

```java
DroneAPI.getInstance().setupMenu("displayName", lores, "MATERIAL", null, 1, 24, "droneCategory");
DroneAPI.getInstance().setupShop("displayName", lores, "MATERIAL", null, 1, 24, "droneCategory");
```


## How to make the class for your drone by default drone will have no ability

You need to make the class extends DroneRegistry

```java
import me.MathiasMC.BattleDrones.api.DroneRegistry;
import me.MathiasMC.BattleDrones.data.DroneHolder;
import me.MathiasMC.BattleDrones.data.PlayerConnect;
import org.bukkit.entity.Player;

public class MyClass extends DroneRegistry {

    public MyClass(MyPlugin plugin, String droneName, String droneCategory) {
        super(plugin, droneName, droneCategory);
    }

    @Override
    public void ability(Player player, PlayerConnect playerConnect, DroneHolder droneHolder) {
        
    }
}
```

## How to add an ability
```java
    @Override
    public void ability(Player player, PlayerConnect playerConnect, DroneHolder droneHolder) {
        final String uuid = player.getUniqueId().toString();
        final ArmorStand drone = playerConnect.head;
        final FileConfiguration file = DroneAPI.getInstance().getDroneFiles().get(droneName);
        final String path = playerConnect.getGroup() + "." + droneHolder.getLevel() + ".";
        final List<String> list = DroneAPI.getInstance().getFileUtils().getBlockCheck(file, path);
        playerConnect.ability = myPlugin.getServer().getScheduler().runTaskTimer(myPlugin, () -> {
            final LivingEntity target = DroneAPI.getInstance().getDroneTargets().get(uuid);
            if (target != null) {
                if (droneHolder.getAmmo() > 0) {
                    final Location droneLocation = drone.getLocation();
                    final Location targetLocation = target.getEyeLocation();
                    if (drone.hasLineOfSight(target) && DroneAPI.getInstance().getEntityManager().hasBlockSight(drone, droneLocation, targetLocation, list)) {

                    }
                }
                playerConnect.setHealing(false);
            } else {
                playerConnect.setHealing(true);
            }
        }, 0, 20).getTaskId();
    }
```