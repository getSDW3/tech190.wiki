By: Samuel Waters
   
# What I've Learned From Watching Recent Development In Game & Simulation Development   
Just reading the textbook.   
   
Watched a few videos on puzzle design. One video suggested leading players into trying a false solution for the puzzle and then breaking that expectation of success when they try to execute on it.  
   
# What I've Learned On Unity   
Finished implementing the power wires   
   
Added parent class for all puzzle objects to allow for locking them in place   
    
Changed the grab script to check for a isLocked boolean in the new parent class   
   
Created some more of the tutorial levels   
   
# Issues I've Encountered and How I've Addressed Them   
Ran into some issues trying to get the power wires to work properly. Created a subclass of TileBase called WireTile which holds 2 sprites (on/off states) and a bool for the power state. I had to manually drag the sprites into each tile in the editor.   
   
I don't think this approach would be great for larger amounts of tiles, but I only have 15 so it was fine. Maybe it works well enough for larger tile counts if you do some editor scripting to automatically create the actual tiles and assign the sprites to them.