Before you add a block reward, you need to have the basic reward setup. If you have not done that already, you need to head [here](https://github.com/wyldmods/ChanceCubes/wiki/Creating-a-Custom-Reward) to set up the base for the reward.

# Fields:

### Required Fields:
* fileName - Type: String - The name of the schematic file that contains the block info. The .schematic extention is optional in the file name field.

### Optional Fields:
* Delay - Type: Integer - The delay between blocks that will be spawned.
* Falling - Type: Boolean - True makes the block spawn slightly overhead and fall into position. False will spawn the block in normally where it is set to.
* RelativeToPlayer - Type: Boolean - True makes the block spawn with the offset's based on the players position and not the Chance Cube. False does the opposite.
