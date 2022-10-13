# RewardInfo
An RewardInfo Object consists of the reward data.

##  Importing the package
To properly use the Object you should import the package using the following import: <br />
```import mods.loyaltyrewards.RewardInfo;```

## Constructing RewardInfo
To construct an RewardInfo Object you need to insert the following parameters (time is in seconds) <br />
```String uniqueID, int time```<br /> 
```String uniqueID, int time, boolean repeatable```<br /> 
Note: When not specified it will automatically set it to non-repeatable<br /> 
<br />
An example would be the following: <br />
`var rewardData = new RewardInfo("5secondapple", 5, true);` <br />
Which would create a RewardInfo Object with ID "5secondapple" that triggers every 5 seconds<br />
<br />
**Note:** Without a RewardAction the reward will do absolutely nothing<br />

# RewardAction
An RewardAction Object consists of the reward action.

##  Importing the package
To properly use the Object you should import the package using the following import: <br />
```import mods.loyaltyrewards.RewardAction;```

## Constructing RewardAction
To construct an RewardAction Object you can construct it in the following ways: <br />
```var action1 = new RewardAction().createItemReward(<item:minecraft:apple> * 5);```<br /> 
```var action2 = new RewardAction().createItemRewards([<item:minecraft:apple> * 5, <item:minecraft:bread> * 5]);```<br /> 
```var action3 = new RewardAction().createCommandAction("/seed");```<br /> 
```var action4 = new RewardAction().createCommandActions(["/seed", "/forge tps"] as string[]);```<br /> 
<br />
**Note:** For multiple different rewards you need multiple RewardAction Object's <br />
<br />
After creating the wanted rewards you can add them to the RewardInfo Object using the following <br />
```rewardData.setAction(action1);```<br /> 
You can also set multiple actions using ```rewardData.setActions(RewardAction[] actions)``` which takes in an array of RewardAction's.<br /> 

## Registering Reward
To register the RewardInfo object you can should import the ``Rewards`` package using: <br />
``import mods.loyaltyrewards.Rewards;`` <br />
<br />
An example would be: <br />
``Rewards.addReward(rewardData);`` (Which would register the above example variable) <br />

## Example file
An example script file can be found [Here](https://pastebin.com/YW66j60B)