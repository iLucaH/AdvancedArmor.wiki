The handler class contains Armor and Custom color data. It's role is to handle the custom armor.

**How to get access to this class:**

AdvancedArmor class method:

> #getHandler()
* Returns the handler class



**How to get a list of all registered armor:**
<pre><code>
#getHandler().getArmor()
</code></pre>


**Adding your own custom armor through your plugin:**
<pre><code>
// Our multiplier boost amounts
int helmetBoost = 10;
int chestplateBoost = 10;
int leggingsBoost = 10;
int bootsBoost = 10;

// List for the lore we want on the armor
List<String> armorLore = new ArrayList<String>();
armorLore.add("This is a line in the lore");
		
// Map to hold all the enchants we want added
Map<Enchantment, Integer> enchants = new HashMap<Enchantment, Integer>();
enchants.put(Enchantment.PROTECTION_ENVIRONMENTAL, 5);

// List to hold all the Item flags we want
List<me.ilucah.advancedarmor.armor.Flag> itemFlags = new ArrayList<>();
itemFlags.add(new Flag(null, true)); // This will set the item to unbreakable.
itemFlags.add(new Flag(ItemFlag.HIDE_ENCHANTS, false)); // This will add the HIDE_ENCHANTS item flag.
		
// Initialising the armor variable
Armor newArmor = new Armor("Name", "DisplayName", BoostType.EXP, helmetBoost, chestplateBoost,
	             leggingsBoost, bootsBoost, armorLore, new ArmorColor("CUSTOMCOLOR", 10, 10, 10), enchants, itemFlags);
		
// Adding it to the armor list in the handler class
#getHandler().getArmor().add(newArmor);
</code></pre>


> Link to the class for more information: 
* https://github.com/iLucaH/AdvancedArmor/blob/master/src/main/java/me/ilucah/advancedarmor/handler/Handler.java