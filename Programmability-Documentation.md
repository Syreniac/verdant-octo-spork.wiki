This is my quick documentation of how to program bees

1. Blocks can be created by clicking the top yellow button. This will essentially freeze the program and read in a string with scanf (I think the game might jump a little because the timer should still be ticking even if the program has frozen? Maybe not). There's a list of block names that you can use down at the bottom of this page.

2. Blocks can be moved around by holding down right click on them and dragging them. Blocks can overlap because of some trickery that I've inserted into the program, and you won't suddenly pick up a whole stack of them at once.

3. Blocks can have links draw between them by holding down left click and mousing over to the block you want to link to. The first time you click on a block, you'll be setting the PRIMARY link, the second time it'll be the SECONDARY link and the third click will break both links.

4. Blocks can be deleted by pressing Q whilst hovering the mouse over them.

5. The START block cannot be deleted or moved, and it only links to one block at a time. This block represents the starting position for the AI, and whatever it is linked to is the first block that the AI will handle.

5. Once you've set up your blocks, press the lower yellow button to 'compile' your code into instructions for your bees.

6. If your code is broken but still running, pressing the purple button will destroy the currently loaded script and call all the workers back to the hive where they will buzz around waiting for you to compile a new AI. (This won't help if you do something like make an infinite loop, or any number of things that will segfault the whole system, just be careful)

Valid block functions (basically anything that doesn't need extra arguments):
`     IfWorkerIdle`
     `WorkerReturnToHive`
     `IfWorkerHasCargo`
     `IfWorkerReturning`
     `IfWorkerOutOfBounds`
     `SetWorkerHeadingRandomly`
     `RememberCurrentLocation`
     `GoToRememberedLocation`
     `ForgetRememberedLocation`
     `IfNodeFound`
     `HeadToFoundNode`
    


