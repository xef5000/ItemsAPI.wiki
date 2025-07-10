# For developers
Requires Java 17

Replace "VERSION" with the Jitpack version

[![](https://jitpack.io/v/xef5000/ItemsAPI.svg)](https://jitpack.io/#xef5000/ItemsAPI)

__Gradle__:
```groovy
plugins {
  id 'com.github.johnrengelman.shadow' version '8.1.1'
}

repositories {
  mavenCentral()
  maven { url 'https://jitpack.io' }
}

dependencies {
  implementation 'com.github.xef5000:ItemsAPI:VERSION'
}

tasks {
    shadowJar {
        // Replace "com.yourplugin" with your plugin's package name.
        relocate "com.github.xef5000.itemsapi", "com.yourplugin.libs.itemsapi"
        archiveClassifier.set('')
    }

    build {
        dependsOn shadowJar
    }
}
```

# API Usage

Once the API is properly installed and shaded into your plugin, here's how you can use the API:

```java
ConfigurationSection itemSection = getConfig().getConfigurationSection("item");
ItemStack item = ItemsAPI.fromConfiguration(itemSection);
```

Example of the "item" section in the config:
```yaml
item:
  material: stone
```
This would return one stone block

### Every item must have its own section

**Example 1: GUI configuration**
```yaml
gui:
  title: "test"
  rows: 3
  items:
    10:
      material: stone
      name: '&cClose'
      lore:
        - '&7Close the GUI'
```
In Example 1, the item must be loaded from "gui.items.10". To load this item, you would use:
```java
ConfigurationSection itemSection = getConfig().getConfigurationSection("gui.items.10");
ItemStack item = ItemsAPI.fromConfiguration(itemSection);
```
