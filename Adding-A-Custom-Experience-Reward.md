Before you add an experience reward, you need to have the basic reward setup. If you have not done that already, you need to head [here](https://github.com/wyldmods/ChanceCubes/wiki/Creating-a-Custom-Reward) to set up the base for the reward.

# Fields:

### Required Fields:
* experienceAmount - Type: Integer - The amount of experience that you want the reward to spawn.

### Optional Fields:
* delay - Type: Integer - The delay for the exp to wait after the Chance Cube is broken before spawning.
* numberOfOrbs - Type: Integer - The number of orbs to spawn. Note the total exp will be divided among the number of orbs

## Example:
![Example](http://puu.sh/sVhZ3/860737faf1.png)

# Config Tutorial:

The experience reward is a fairly easy reward to setup. The first step is adding the experience reward type identifier of  
> "Experience": [] 

after either the chance value or the last reward that you added. Once that is done simply add 

> {"experienceAmount":amount} 

additionally you can add two more optional tags that are listed above for more customization

>  {
>      "experienceAmount":amount, 
>      "delay":delay, 
>      "numberOfOrbs":orbsToSpawn
>  } 

between the square brackets of the sound reward. After that simply replace amount with your desired experience amount and viola! You have added a sound reward!
Here is what an example experience reward will look like in the config 

![](http://puu.sh/jAP3G/622cdcad0c.png)