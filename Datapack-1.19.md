# Datapack
In Loyalty Rewards versions for 1.19 and above you are able to specify items/commands through recipe jsons using datapacks.

## Json info
The json will accept the following data: <br/>
- "stacks" - A list of items to give the player (Does NOT accept tags) <b>OPTIONAL</b>
- "commands" - A list of commands to run <b>OPTIONAL</b>
- "repeatable" - If the reward repeats <b>OPTIONAL</b>
- "time" - The amount of time in seconds  <b>REQUIRED</b>

## Example
For an example see [here](https://gist.github.com/Mrbysco/5dee3b2ff9a42d4769bc82f6c79a5cd3).<br>
The file will have to go in the recipes folder, so as an example the folder structure would be `data/<namespace>/recipes/<reward_here>`.