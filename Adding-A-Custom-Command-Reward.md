Before you add a command reward, you need to have the basic reward setup. If you have not done that already, you need to head [here](https://github.com/wyldmods/ChanceCubes/wiki/Creating-a-Custom-Reward) to set up the base for the reward.

# Fields:

### Required Fields:
* command - Type: String - The command to be executed when the Chance Cube is broken. You can use the dynamic variable %player to substitute for the players name to be inserted when the cube is broken. %x, %y and %z can be substituted for ~ to make the reward spawn relative to the broken block. Alternatively %px, %py and %pz can be substituted for ~ to spawn the reward relative to the player.

### Optional Fields:
* delay - Type: Integer - The delay for the command to wait after the Chance Cube is broken before running.

## Example:
![Example](http://puu.sh/sVifg/3a9f65495b.png)

# Config Tutorial:
The command reward is a fairly easy reward to setup. The first step is adding the command reward type identifier of  
> "Command": [] 

after either the chance value or the last reward that you added. Once that is done simply add 

> {"command":"FullCommand"} 

between the square brackets of the command reward. After that simply replace FullCommand with your desired command and viola! You have added a command reward!
Here is what an example command reward will look like in the config 

![](http://puu.sh/jAPkt/17ea1b4de7.png)