You can access the api with ```BattleDronesAPI battledrones = new BattleDronesAPI();```

```
DroneHolder getDroneHolder(String uuid, String drone)

Set<String> getDroneholders()

PlayerConnect getPlayerConnect(String uuid)

Set<String> getPlayerConnects()

ItemStack getHeadFromTexture(String Base64-texture)

ItemStack getHead(String configName)

int getDroneHealth(PlayerConnect playerConnect, String uuid)

int getDroneMaxHealth(PlayerConnect playerConnect, String uuid)

int getDroneAmmo(PlayerConnect playerConnect, String uuid)

int getDroneMaxAmmo(PlayerConnect playerConnect, String uuid)

String getDroneHealthBar(PlayerConnect playerConnect, String uuid)
```