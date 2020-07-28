# GUI
The BattleDrones is GUI-based plugin. There are three GUI types in total: Shop GUI, player drones GUI , drone GUI.<br>
Configuration files location: `/BattleDrones/gui`.

You can also run commands on gui item:
```
0:
  COMMANDS:
    PERMISSION: mypermission
    NO-PERMISSION:
      - 'command'
    LIST:
      - 'command'
```

### Shop
Accessible with the `/bd shop` command. The shop is the place where a player buy drones for built in coins or vault currency (if vault is enabled in the `config.yml`). By console you can also open the shop for specific player with `/bd shop <player>`.

### Player menu
Accessible with the `/bd menu` command. The player menu is the place where a player have all own bought drones. By console you can also open the menu for specific player with `/bd menu <player>`.

### Drone menu
Accessible with from `Player menu` by middle click on the drone. The menu may differ depending on the drone type.

### Additional variables

---
# Currency
The BattleDrones can use built-in currency `coins` or as well the vault.<br>
config.yml:
```yaml
# Vault (Use vault economy instead of build in coins system)
vault: false
```