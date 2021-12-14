The handler class contains Armor and Custom color data. It's role is to handle the custom armor.

**How to get access to this class:**

AdvancedArmor class method:

> #getHandler()
* Returns the handler class


**How to get a list of all registered armor:**
<pre><code>
for (Armor armor : plugin.getAdvancedArmor().getHandler().getArmor()) {
     System.out.println(armor.getName());
}
</code></pre>