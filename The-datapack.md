# The bID datapack
The bID datapack is a library datapack aimed at mapmakers and commandcoders to simplyfy working with blocks and items.
Each block gets its own ID which can be used in commands and function scripts. bID is short for block identification which is not a very creative name.

To install it, unzip the file and generate whatever block library you want by editing the blocknames file and running the generator. If you want a library with all block variants minecraft has, take the bID Folder from "complete datapacks" and drop it into the datapacks folder of your world.


# executeable functions
There is multiple functions in the bID datapack which can be executed to utilize the datapack:

 detectblocks 
> function bid:detectblocks <

The detectblocks function is the most efficient way to call for a blocks block ID. The function uses block tags to find which block it is executed at.

Mapmakers might use a fixed bID library in which case they can call specific detection groups. This can be really useful especially when you use a custom bID library to classify blocks. The blockgroup can be found by simply looking at the block and opening the f3 menu. On the right it displays blockinfo of the Targeted Block. The blocks blockgroup is listed there after #bid:(blockgroup). 
> function bid:detectblocks/(blockgroup) <

After running the function, bID will store the block ID of the block the function was executed at in the detected.bID scoreboard of the executing entity. 

 placeblocks 
> function bid:placeblocks <

The placeblocks function is used to place a block from a block ID.

To run the function the executing entity has to be given a material.bID score which defines the block ID of the block which is wanted placed. The block will then be placed at the position the function was executed at.

 placesand 
> function bid:placesand <

The placesand function will spawn a falling block with the blockdata to match the given block ID.

To run the function the executing entity has to be given a material.bID score which defines the block ID of the block which the falling block should be. The falling block will then be summoned at the position the function was executed at. The spawned falling sand has the bIDspawn tag to be more handleable for your datapack.

 giveitems 
> function bid:giveitems <

The giveitems function will replace the weapon.mainhand slot of the executing Entity with the block corresponding to the block ID.

To run the function the executing entity has to be given a material.bID score which defines the block ID of the item which should be given to the entity.