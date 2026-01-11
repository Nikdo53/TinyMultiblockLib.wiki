Core concepts of the lib you should know before making your first multiblock.

## What is a Multiblock?
By my definition, multiblock is a functionally single block, that's multiple blocks big, like a door or a bed. All blocks get placed at the same time, and all get destroyed when 1 of them is broken.

What are the blocks like the Immersive Engineering furnaces called then? Multiblock Structures or Structure Multiblocks (in code)

The main distinction is that the MB structure has other, different blocks under it. When destroying the IE furnace, you wouldn't expect it to just vanish into thin air, the blast bricks underneath should still be there.

While this lib does have support for MB structures, modders are expected to handle the placement logic themselves. Some people might want the MB to be placed instantly, while others could have a hammer that constructs it, there's no fit all solution. Though check the BlockPatternUtils for some helpers and the example DiamondStructureBlock for a minimal implementation.

##  Center Blocks
All blocks in an MB have a blockstate property based on if they're a center block or not. Despite it being called center, it doesn't necessarily have to be the actual center, just the place where the block would be placed, were it just a regular block. For example, a doors center would be the lower block, and the beds the feet.

Any block in a multiblock can get the blockpos of it's center either with IMultiBlock.getCenter(level, pos) or directly from the blockentity.

While I recommend to handle all logic on the center, there's nothing stopping you from doing it a different way.

## Shared Blockstates
(called synced blockstates on versions < 3.0)

Blockstate properties, which get automatically shared across the whole multiblock when their value gets changed. A good example would be the age of a crop, you wouldn't want 1 block to be at age 5, while others are still at age 0.

Can be added by overriding createSharedBlockStates and adding the property to the builder just like a regular StateDefinition builder.

