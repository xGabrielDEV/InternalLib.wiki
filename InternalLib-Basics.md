# Basics

First of all, you don't need to setup anything in your main class, you can just use it normally in your project. Now that you can start learning, I would like to give you some examples of uses.

## Scoreboard

```java
public void applyScoreboard(Player player) {
    // The lines of the scoreboard
    List<String> lines = new ArrayList<>();
    lines.add("");
    lines.add("§fHello, i'm a line!");
    lines.add("§eSorry to waste your time!");

    InternalScoreboard scoreboard = new InternalScoreboard("§3§lTitle", lines, player);

    // Sets the scoreboard updating delay, i put 40 ticks (2 seconds)
    scoreboard.setUpdatingDelay(InternalLib.getInstance(), 40L);
    // Finnaly applies the scoreboard to a player.
    scoreboard.showTo();
}
```

## ItemStack
```java
   public void createItem() {
       // Creates a item with DisplayName, Material, Byte and Amount;
       ItemStack item = new ItemBuilder("§cApple!", Material.APPLE, 0, 1);
       ItemStack itemWithLore = new ItemBuilder("§cApple!", Material.APPLE, 0, 1, someLore);
       ItemStack itemWithEnchantment = new ItemBuilder("§cApple!", Material.APPLE, 0, 1, enchantment);
   }
```

Those are some examples to show how the Library can make you waste less time, and product more!