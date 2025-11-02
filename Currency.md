# Currencies
ItemsAPI aggregates all currency providers in order to simplify the usage of currencies across plugins.

Example:
```yaml
money:
  symbol: "$"
  integration: vault

coins:
  symbol: "C$"
  integration: CoinsEngine
  currency-name: "coins" # Name of the currency in CoinsEngine
```

## Parameters
Each currency has `required` and `integration-specific` parameters.

### Symbol
type: `required`

Plugins can use that symbol for text messages.

### Integration
type: `required`

What currency integration should be used for currencies?

**Options**:
- Vault
- PlayerPoints
- CoinsEngine

### Currency name
type: `integration-specific` (CoinsEngine)

What is the name of the currency as defined in that plugin?