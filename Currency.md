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

gems:
  symbol: "G$"
  integration: custom
  deposit-command: "gems give {player} {amount}"
  withdraw-command: "gems take {player} {amount}"
  balance-placeholder: "%coinsengine_balance_raw_gems%"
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
- Xp
- PlayerPoints
- CoinsEngine
- TokenManager
- TokenEnchant
- SuperMobCoins
- BeastTokens
- UltraEconomy
- Custom

### Currency name
type: `integration-specific` (CoinsEngine, UltraEconomy)

What is the name of the currency as defined in that plugin?

Example:
```yaml
coins:
  symbol: "C$"
  integration: UltraEconomy
  currency-name: "coins" # Name of the currency in UltraEconomy
```

### Balance placeholder, deposit command, withdraw command
type: `integration-specific` (Custom)

Balance placeholder allows the plugin to see the balance of that player for that currency. It must not have any formatting.
Deposit and withdraw commands are command that can be used to deposit and withdraw the currency. The placeholders `{player}` and `{amount}` can be used.

Example:
```yaml
# Requires PlaceholderAPI
gems:
  symbol: "G$"
  integration: custom
  deposit-command: "gems give {player} {amount}"
  withdraw-command: "gems take {player} {amount}"
  # PlaceholderAPI placeholder for the balance
  # Must not contain special formating or color
  balance-placeholder: "%coinsengine_balance_raw_gems%"
```
