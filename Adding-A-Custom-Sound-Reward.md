Before you add a sound reward, you need to have the basic reward setup. If you have not done that already, you need to head [here](https://github.com/wyldmods/ChanceCubes/wiki/Creating-a-Custom-Reward) to set up the base for the reward.

# Fields:

### Required Fields:
* sound- Type: String- The name of the sound to play

### Optional Fields:
* delay - Type: Integer - The delay for the sound to wait after the Chance Cube is broken before being played.


# Config Tutorial:

The sound reward is a fairly easy reward to setup. The first step is adding this sound reward type identifier of  
> "Sound": [] 

after either the chance value or the last reward that you added. Once that is done simply add 

> {"sound":"soundName"} 

between the square brackets of the sound reward. After that simply replace soundName with your desired sound and viola! You have added a sound reward!
Here is what an example sound reward will look like in the config 

![](http://puu.sh/jAOk4/08a0d622c7.png)