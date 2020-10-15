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


## How to make a drone inside an existing category