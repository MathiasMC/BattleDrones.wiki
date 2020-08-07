### Iridium Skyblock
You can allow only spawn drone on island by setting `use: true`

`toggle` section you can remove to disable this if found it will disable the specifies in `disabled` on tp to island this overrides the `use`

```yaml
# IridiumSkyblock support (allow only spawn in island)
iridium-skyblock:
  use: false
  # Remove toggle section to disable
  toggle:
    commands:
      - 'battledrones message {player} &7[&dBattleDrones&7] &cDisabled your drone will not attack {types}, someone came to your island to visit.'
    # PLAYERS, ANIMALS, MONSTERS
    disabled:
      - PLAYERS
  no-island:
    - 'battledrones message {player} &7[&dBattleDrones&7] &cYou cannot spawn your drone, you are not on an island.'
  island:
    - 'battledrones message {player} &7[&dBattleDrones&7] &cYou cannot spawn your drone, you are not an member of this island.'
```
---

### Lands

config.yml: `lands: true`

If enabled, drones will recognize the target as an ally if the drone owner and the target are part of at least one the same land.