# Custom Recipe Remainders
For Items to have a custom remainder, all you have to do is implement `CustomRemainder`. It adds one method that allows you to customize your Item's remainder.
````java
public ItemStack getRemainder(ItemStack stack, PlayerEntity player);
````
* `ItemStack stack` is the remainder following vanilla logic. Return this if you don't want to change anything - useful if you only want the remainder to sometimes be changed. This is a copy, so modifying it is safe.
* `PlayerEntity player` is the player who used the Item in a recipe. Through `player.world` you can access the world, and through `player.inventory` you can see other Items in the player's inventory. This can also be used to see things about the player, such as whether they are in Creative mode, or in water, etc.