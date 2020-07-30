You can access the api with ```BattleDronesAPI battledrones = new BattleDronesAPI();```

```
DroneHolder getDroneHolder(String uuid, String drone)

Set<String> getDroneholders()

PlayerConnect getPlayerConnect(String uuid)

Set<String> getPlayerConnects()

ItemStack getHeadFromTexture(String Base64-texture)

ItemStack getHead(String configName)

int getDroneHealth(String uuid)

int getDroneMaxHealth(String uuid)

String getDroneHealthBar(String uuid)

int getDroneHealthPercent(String uuid)

int getDroneAmmo(String uuid)

int getDroneMaxAmmo(String uuid)

String getDroneAmmoBar(String uuid)

int getDroneAmmoPercent(String uuid)
```