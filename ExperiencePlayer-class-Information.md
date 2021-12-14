The ExperiencePlayer class is a class that inherits all experienced based methods from the Player class. As well as this, it contains AdvancedArmor methods useful for players.

**How To use:**

**Player object usage:**
<pre><code>
ExperiencePlayer experiencePlayer = new ExperiencePlayer(player);
ExperiencePlayer experiencePlayer = new ExperiencePlayer(playerName);
ExperiencePlayer experiencePlayer = new ExperiencePlayer(offlinePlayer);
ExperiencePlayer experiencePlayer = new ExperiencePlayer(uuid);
</code></pre>


**Get a players total boost:**
<pre><code>
double totalBoost = experiencePlayer.getCalculatedPercentagePlayerArmorExpBoost();
</code></pre>


**Check if a player is wearing custom EXP armor:**
<pre><code>
if (experiencePlayer.hasCustomArmorEquipped()) {
    // They do
} else {
    // They don't
}
</code></pre>


_**All methods:**_

> #getPlayer()
* Returns a org.bukkit.entity.Player;

> #getExperienceLevel()
* Returns an integer

> #getTotalExperience()
* Returns an integer

> #getExp()
* Returns a float