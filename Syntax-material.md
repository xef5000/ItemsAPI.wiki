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

### Plugin - MythicMobs

```yaml
item:
  material: "mythicmobs:id"
```

### Plugin - ExecutableItems

```yaml
item:
  material: "executableitems:id"
```

### Plugin - QualityArmory

```yaml
item:
  material: "qualityarmory:id"
```

### Plugin - Nova

```yaml
item:
  material: "nova:id"
```

### Plugin - Eco

[How to find ID](https://plugins.auxilor.io/all-plugins/the-item-lookup-system#using-items-in-eco-plugins)

```yaml
item:
  material: "eco:ecoitems:<id>"
```

### Plugin - WildTools

```yaml
item:
  material: "wildtools:id"
```