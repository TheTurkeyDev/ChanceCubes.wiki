Before you add a block reward, you need to have the basic reward setup. If you have not done that already, you need to head [here](https://github.com/wyldmods/ChanceCubes/wiki/Creating-a-Custom-Reward) to set up the base for the reward.

# Fields:

### Required Fields:
* message - Type: String - The message to be sent to the player who broke the Chance Cube.

### Optional Fields:
* None currently


# Config Tutorial:

### Adding the block to the reward.
Blocks are one of the most versatile and fun rewards to play around with and add a very cool aspect to the rewards system. There are 5 values that are required with every block reward and 2 optional values as well to provide more functionality. First we will start off with creating the reward and adding the required info.

### Step 1: Adding the Block Reward type:
In order to tell the mod that we want to add a the block reward type to the reward we need to add the Block tag.
This is done by adding "Block": after either the comma after the chance value of the reward or the comma after the last reward type added. Once you have done that you need to add one opening and one closing square bracket after the colon. Again it is suggested to put these on separate lines for appearances sake. Your file should look something like this if you only have the Block reward added. If you have more reward types already added it may look differently. 

![](http://puu.sh/iUJ3F.png)

Do note that if you are planning to add more reward types to this reward after the block type, you need to add a comma after the closing sqaure bracket of your block reward type. If you are not planning to add another reward type then DO NOT add the comma as you reward will not work.

### Step 2: Adding the Actual Block and Other Required Info:
Now that you have the block reward type added to your custom reward, you are now ready to add the required info that will actually spawn in the block.