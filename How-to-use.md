# GUI
The BattleDrones is GUI-based plugin. There are three GUI types in total: Shop GUI, player drones GUI , drone GUI.<br>
Configuration files location: `/BattleDrones/gui`.

### Shop
Accessible with the `/bd shop` command. The shop is the place where a player buy drones for built in coins or vault currency (if vault is enabled in the `config.yml`). By console you can also open the shop for specific player with `/bd shop <player>`.

### Player menu
Accessible with the `/bd menu` command. The player menu is the place where a player have all own bought drones. By console you can also open the menu for specific player with `/bd menu <player>`.

### Drone menu
Accessible with from `Player menu` by middle click on the drone. The menu may differ depending on the drone type.

### Additional variables

You can add permission nodes and commands that will be executed when you click on an item in the GUI.<br>
Example:
```yaml
0:
  NAME: 'My new item'
  LORES: []
  MATERIAL: BLACK_STAINED_GLASS_PANE
  AMOUNT: 1
  COMMANDS:
    PERMISSION: battledrones.sometexthere
    NO-PERMISSION:
      - 'cmd'
      - 'cmd'
    LIST:
      - 'cmd'
      - 'cmd'
```
| Variable                | Datatype | Description |
|-------------------------|----------|-------------|
| COMMANDS:<br>&nbsp; &nbsp;PERMISSION:<br>&nbsp; &nbsp;NO-PERMISSION:<br>&nbsp; &nbsp;LIST: | &nbsp;<br>String<br>String<br>String | &nbsp;<br>Permission node.<br>List of commands that will be executed when clicking on the item **without** having permission defined above.<br>List of commands that will be executed when clicking on the item **with** having permission defined above. |

---
# Currency
The BattleDrones can use built-in currency `coins` or as well the vault.<br>
config.yml:
```yaml
# Vault (Use vault economy instead of build in coins system)
vault: false
```