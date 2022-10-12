##  Importing the package
To start adding/removing Spoiling you should import: <br />
```import mods.loyaltyrewards.RewardManager;```
And create a variable of the IRecipeManager: <br />
```var rewardManager = <recipetype:loyaltyrewards:reward_recipe>;```

## Adding Spoiling
The syntax for adding a reward that gives an item and executes a command would is the following: <br />
``rewardManager.addReward(String name, int time, boolean repeatable, IItemStack[] stacks, String[] commands`` <br />
An example would be: <br />
``rewardManager.addReward("5_second_diamond_command", 5, true, [<item:minecraft:diamond>], ["/execute as @s run me Says hi"])`` (which would give a diamond every 5 seconds and say hi)<br /><br />
The syntax for adding a reward that just gives items is the following: <br />
``rewardManager.addItemReward(String name, int time, boolean repeatable, IItemStack[] stacks`` <br />
An example would be: <br />
``rewardManager.addItemReward("5_second_diamond", 5, true, [<item:minecraft:diamond>])`` (which would give a diamond every 5 seconds)<br /><br />

The syntax for adding a reward that just executes commands is the following: <br />
``rewardManager.addCommandReward(String name, int time, boolean repeatable, String[] commands`` <br />
An example would be: <br />
``rewardManager.addCommandReward("5_second_command", 5, true, ["/execute as @s run me Says hi"])`` (which would say hi every 5 seconds)<br /><br />
<br />

## Example script
An example script can be found [Here](https://gist.github.com/Mrbysco/1f7934eb7db31e0fb1f8d0b7b79b3e23)