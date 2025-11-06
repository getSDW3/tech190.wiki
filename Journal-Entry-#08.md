Journal Entry #08
 

By: Samuel Waters

# What I've Learned From Watching Recent Development In Game & Simulation Development  
Just reading the textbook.  
  
# What I've Learned On Unity  
Finished adding the doors; they now open the level cleared screen when entered.  
The level cleared screen lets the player go to the next level or the main menu.  
Added the ability for the player to rotate objects that are being held in 90 degree increments.  
Started designing the first few tutorial levels.  
  
# Issues I've Encountered and How I've Addressed Them  
There was an issue where the laser would be created with the wrong coordinates if the emitter it came from it had been rotated. After some testing, I found that my method of converting world coordinates to local coordinates only accounted for position. I added a script to the laser itself that sets its global rotation to (0, 0, 0) every frame in LateUpdate(). The laser itself does not need to rotate, only the emitter; so locking its rotation fixes the issue. (I think there is a Unity Transform method used to convert coordinates which might be a more efficient solution; I'll try it out later at some point)
