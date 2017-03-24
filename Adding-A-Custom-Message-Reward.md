Before you add a message reward, you need to have the basic reward setup. If you have not done that already, you need to head [here](https://github.com/wyldmods/ChanceCubes/wiki/Creating-a-Custom-Reward) to set up the base for the reward.

# Fields:

### Required Fields:
* message - Type: String - The message to be sent to the player who broke the Chance Cube.

### Optional Fields:
* delay - Type: Integer - The delay for the message to wait after the Chance Cube is broken before being sent.
* serverWide- Type: Boolean - If the message should be sent to all players on the server.
* range - Type: Integer - Range that all players that are with in will receive the message (If not server wide).

## Example:
![Example](http://puu.sh/sVhAy/b05e021a35.png)

# Config Tutorial:
The message reward is a fairly easy reward to setup. The first step is adding the message reward type identifier of  
> "Message": [] 

after either the chance value or the last reward that you added. Once that is done simply add 

> {"message":"customMessage"} 

between the square brackets of the message reward. After that simply replace customMessage with your desired message and viola! You have added a message reward!
Here is what an example message reward will look like in the config 

![](http://puu.sh/jAOQW/f4052321af.png)