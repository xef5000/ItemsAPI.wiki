# Material parameter
type: `required`

Example usage:
```yaml
item:
  material: stone
```

## Values

Possible values can be found here: https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html

This field is case-insensitive.

This field supports various plugins.

### Base64 Player heads

```yaml
item:
  material: "base64:data"
```

### Plugin - ItemsAdder

```yaml
item:
  material: "itemsadder:namespace:key"
```

### Plugin - Nexo

```yaml
item:
  material: "nexo:key"
```

### Plugin - Oraxen

```yaml
item:
  material: "oraxen:key"
```

### Plugin - MMOItems

```yaml
item:
  material: "mmoitems:type:id"
```

### Plugin - HeadDatabase

```yaml
item:
  material: "hdb:id"
```