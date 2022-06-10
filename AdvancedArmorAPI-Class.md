# AdvancedArmorAPI Class Documentation

## How to get an instance of the class.
### Static:
`AdvancedArmorAPI api = AdvancedArmorAPI.getInstance();`
### Main Class:
```java
AdvancedArmor instance = (AdvancedArmor) Bukkit.getPluginManager().getPlugin("AdvancedArmor");
AdvancedArmorAPI api = instance.getAPI();
```

## Methods
- `#getPlugin()` - Returns the AdvancedArmor instance.
- `#getArmorColors()' - Returns a list of all registered armor colors.
- `#getArmors()` - Returns a list of all registered armor sets.
- `#getBoostService()' - Returns an instance of the BoostService class
- `#getArmor(String armorName)` - Returns a nullable armor set by name.
- `#removeArmorSet(Armor armor)` - Unregisters an armor set.
- `#registerNewArmorSet(Armor armor)' - Registers a new armor set.
- `#removeProvider(Class<? extends Event> clazz)` - Removes a registered type provider for a specific event.
- `#getProvider(Class<? extends Event> clazz)' - Returns a type provider (parent boost provider) based on the registered event.
- `#registerProviders(TypeProvider provider, Class<? extends Event>... typeListeners)` - Registers a type provider (parent boost provider) to events.
- `#registerBoostProvider(Class<? extends Event> clazz, BoostProvider provider)` - Registers a boost provider (does not include Bi or Tri providers).