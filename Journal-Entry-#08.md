By: Samuel Waters

# What I've Learned From Watching Recent Development In Game & Simulation Development  
Just reading the textbook.  
  
# What I've Learned On Unity  
Finished adding the doors; they now open the level cleared screen when entered.  
  
The level cleared screen lets the player go to the next level or the main menu.  
  
Added the ability for the player to rotate objects that are being held in 90 degree increments.  
  
Started designing the first few tutorial levels.
  
Prevented players from being able to stack buttons on top of other buttons (this looked weird visually).  
  
# Issues I've Encountered and How I've Addressed Them  
There was an issue where the laser would be created with the wrong coordinates if the emitter it came from it had been rotated. After some testing, I found that my method of converting world coordinates to local coordinates only accounted for position. I added a script to the laser itself that sets its global rotation to (0, 0, 0) every frame in LateUpdate(). The laser itself does not need to rotate, only the emitter; so locking its rotation fixes the issue. (I think there is a Unity Transform method used to convert coordinates which might be a more efficient solution; I'll try it out later at some point).  
  
There are some other potential issues with my code that I've thought of in hindsight. For example, I think that with my current implementation, placing an emitter onto the same socket as a button will press the button, powering the socket, which in turn will power the emitter. This is not intended, so I will eventually need to rework how the sockets interact with everything else. These sorts of issues are relatively minor, so I plan to fix them after finishing the first batch of levels post-tutorial, but before I start adding any new mechanics.
