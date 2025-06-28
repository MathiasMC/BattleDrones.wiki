### WorldGuard
```yaml
# WorldGuard support (disable attack & drone damage in regions) (drone config)
# You can also use the __global__ to disable everywhere
default:
  1:
    worldguard:
      damage: []
      players: []
      animals: []
      monsters: []
```
---

### Vault
You can use vault economy instead of build in coins system

For vault money to show in the gui instead of coins you need to replace the lore placeholder with PlaceholderAPI Vault placeholder
```yaml
vault: true
```