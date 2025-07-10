# ItemsAPI string formatting

Strings passed through the API (name, lore) will receive the string formatting. Its purpose is to colorize strings

Color code character: `&`

Hex color: `&#RRGGBB`

Gradient: `<gradient:#RRGGBB:#RRGGBB>text</gradient>`

### Color

```yaml
item:
  name: "&aThis &6is &9colored&f&l!"
```

### Hex

```yaml
item:
  material: "&#66ba81Mint Green"
```

### Gradients

```yaml
item:
  material: "<gradient:#ff0000:#bc4d4d>Test</gradient> <gradient:#00ff51:#1d7138>Item</gradient>"
```