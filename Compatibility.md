### WorldGuard
```yaml
# WorldGuard support (disable attack & drone damage in regions) (you can add regions in the list remove [])
# damage:
#   - test
worldguard:
  use: true
  # Drone type
  laser:
    # Drone level
    1:
      damage: []
      players: []
      animals: []
      monsters: []
  # Drone type
  rocket:
    # Drone level
    1:
      damage: []
      players: []
      animals: []
      monsters: []
```

### Iridium Skyblock
You can allow only spawn drone on island by setting `use: true`

`toggle` section you can remove to disable this if found it will disable the specifies in `disabled` on tp to island this overrides the `use`

```yaml
# IridiumSkyblock support (allow only spawn in island)
iridium-skyblock:
  use: true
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

### Vault
You can use vault economy instead of build in coins system

For vault money to show in the gui instead of coins you need to replace the lore placeholder with PlaceholderAPI Vault placeholder
```yaml
vault: true
```

### Lands

If enabled, drones will recognize the target as an ally if the drone owner and the target are part of at least one the same land.

```yaml
lands: true
```

### SaberFactions & FactionsUUID
If in same faction or ally it will disable attack
```yaml
factions: true
```

### Towny Advanced
If in same town it will disable attack
```yaml
towny-advanced: true
```

### Residence
If in same residence it will disable attack
```yaml
residence: true
```