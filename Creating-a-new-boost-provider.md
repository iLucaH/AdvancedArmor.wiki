## Boost providers allow you to boost currencies and items not included with AdvancedArmor. 

# So how do boost providers work?
To boost currencies using armor, an event to listen to is required. The amount of currency or items that are multiplied is changed in the event. With that being said, providers listen for that event so you can modify the outcome.

To assure that your plugin is compatible, it must have an event to listen for such as a SellEvent. The event that should be listened for must contain 2 things; a #getAmount method and a #setAmount method. 

# Creating a boost provider

Example:
<code>
AdvancedArmor instance = AdvancedArmorAPI.getInstance().getPlugin();
instance.getAPI().registerBoostProvider(PlayerExpChangeEvent.class, new BoostProvider<PlayerExpChangeEvent>(instance, BoostType.EXP) {
    @Override
    public void onBoost(PlayerExpChangeEvent event) {
        event.setAmount((int) resolveNewAmount(event.getPlayer(), event.getAmount()));
    }
});
</code>

