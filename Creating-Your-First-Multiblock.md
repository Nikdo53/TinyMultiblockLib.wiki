(check out the examples: SimpleMultiBlock and DiamondStructureBlock. More examples coming in future updates)

make a class that extends AbstractMultiBlock and implement its methods. 

**Tip: hover over any method and see its javadoc, a lot of them have extra info.**

Optionally make the block implement IPreviewableMultiblock to enable placement previews.
... And that's it! You've just created a simple multiblock.

## Rotations
While they could technically be added like in regular blocks (+ adding it to shared blockstates), there's a method that simplifies the whole process.
By just overriding getDirectionProperty(), the property will get automatically registered, set when placing and extracted in makeFullBlockShape().

Note that by default, getStateForPlacement() receives the horizontal direction. If you want the block get placed with UP and DOWN directions, you'll have to override it. 

## Per-block Blockstates
When trying to add models, you'll probably want each block to have a different blockstate. For this, check getStateForEachBlock() and IBlockPosOffsetEnum

