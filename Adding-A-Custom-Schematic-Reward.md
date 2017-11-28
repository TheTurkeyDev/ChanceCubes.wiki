Before you add a block reward, you need to have the basic reward setup. If you have not done that already, you need to head [here](https://github.com/wyldmods/ChanceCubes/wiki/Creating-a-Custom-Reward) to set up the base for the reward.

# Fields:

### Required Fields:
* fileName - Type: String - The name of the schematic file that contains the block info. Must either contain .schematic or .ccs

### Optional Fields:
* xOffSet (Available in versions 2.3.1 and up)- Type: Integer - The offset to spawn the schematic in the x direction.
* yOffSet (Available in versions 2.3.1 and up)- Type: Integer - The offset to spawn the schematic in the x direction.
* zOffSet (Available in versions 2.3.1 and up)- Type: Integer - The offset to spawn the schematic in the x direction.
* delay - Type: Integer - The delay between blocks that will be spawned.
* falling - Type: Boolean - True makes the block spawn slightly overhead and fall into position. False will spawn the block in normally where it is set to.
* relativeToPlayer - Type: Boolean - True makes the block spawn with the offset's based on the players position and not the Chance Cube. False does the opposite.
* includeAirBlocks (Available in versions 2.3.2 and up)- Type: Boolean- Whether or not to include air blocks when placing the schematic.

## Example:
![Example](http://puu.sh/sViI1/49241f1863.png)
