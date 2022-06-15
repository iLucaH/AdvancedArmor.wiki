# Boost providers allow you to boost currencies and items not included with AdvancedArmor. 

## So how do boost providers work?
To boost currencies using armor, an event to listen to is required. The amount of currency or items that are multiplied is changed in the event. With that being said, providers listen for that event so you can modify the outcome.

To assure that your plugin is compatible, it must have an event to listen for such as a SellEvent. The event that should be listened for must contain 2 things; a #getAmount method and a #setAmount method. 

## Creating a boost provider
Example:

In this example, the PlayerExpChangeEvent is being used to demonstrate boosting the amount of experience earned by a player. We use the API class method `#registerBoostProvider()` and pass through an instance of a BoostProvider which is constructed inside the method. We parse the PlayerExpChangeEvent as a type parameter, and we use the [BoostType](https://github.com/iLucaH/AdvancedArmor/wiki/BoostType-enumerator-information) enum in the BoostProvider constructor to show that we want to boost EXP. We add the EventHandler annotation to show that we are listening for the event. The `PlayerExpChangeEvent#setAmount()` method is being used along side the inherited `BoostProvider#resolveNewAmount()` method to calculate the new amount based on the amount earned allocated in the event.
```java
AdvancedArmor instance = AdvancedArmorAPI.getInstance().getPlugin();
instance.getAPI().registerBoostProvider(PlayerExpChangeEvent.class, new BoostProvider<PlayerExpChangeEvent>(instance, BoostType.EXP) {
    @Override
    @EventHandler(priority = EventPriority.LOWEST)
    public void onBoost(PlayerExpChangeEvent event) {
        event.setAmount((int) resolveNewAmount(event.getPlayer(), event.getAmount()));
    }
});
```

## Boosting for more than one event in the one provider
2 events example:

Using the `AdvancedArmorAPI#registerProviders()` method, we can use the BiBoostProvider class (TypeProvider child) to register a BoostProvider using 2 events. 
```java
AdvancedArmor instance = AdvancedArmorAPI.getInstance().getPlugin();
instance.getAPI().registerProviders(new BiBoostProvider<AutoSellEvent, SellAllEvent>(instance, BoostType.MONEY) {
    @Override
    @EventHandler(priority = EventPriority.LOWEST)
    public void onBoostT(AutoSellEvent event) {}

    @Override
    @EventHandler(priority = EventPriority.LOWEST)
    public void onBoostV(SellAllEvent event) {}
}, AutoSellEvent.class, SellAllEvent.class);
```

It is possible to use 3 events using the TriBoostProvider in the same implementation as above.

## Async events
Bukkit allows you to fire async events in the event bus, which will cause conflicts with the boost provider since it calls another event which has to remain synchronous. To combat this, you can include optional:[true:false] to the constructor of the boost provider class. Example can be seen here:
```java
AdvancedArmor instance = AdvancedArmorAPI.getInstance().getPlugin();
instance.getAPI().registerBoostProvider(PlayerExpChangeEvent.class, new BoostProvider<PlayerExpChangeEvent>(instance, BoostType.EXP, true) { // <- true
    @Override
    @EventHandler(priority = EventPriority.LOWEST)
    public void onBoost(PlayerExpChangeEvent event) {
        event.setAmount((int) resolveNewAmount(event.getPlayer(), event.getAmount()));
    }
});
```

## Important information.

- The onBoost method must have an EventHandler annotation mapped to ensure that the event is being listened for. The EventHandler class does not have the @Inherited annotation, therefor has to be added manually. 
- It is important to add to the constructor if the listening event is asynchronous. 

