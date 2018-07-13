**Loyalty Rewards requires use of Minetweaker/CraftTweaker. By default the mod adds no rewards.**

## Adding Rewards
```
The String of amountOfTime can be either "sec(onds)", "min(utes)", "hour(s)". As long as either sec, min or hour is in there it's correct.
If you wanna use the Players username in the RawCommand string type @PLAYER where the players username should be. If you need the position type @PLAYERPOS.

mods.loyaltyrewards.reward.addReward(String uniqueName, int time, String amountOfTime, IItemStack rewardStack);
mods.loyaltyrewards.reward.addReward(String uniqueName, int time, String amountOfTime, String RawCommand);
mods.loyaltyrewards.reward.addReward(String uniqueName, int time, String amountOfTime, IItemStack rewardStack, String RawCommand);
```

## Removing Rewards
```
mods.loyaltyrewards.reward.removeReward(String uniqueName);
```