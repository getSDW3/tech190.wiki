By: Samuel Waters

# What I've Learned From Watching Recent Development In Game & Simulation Development  
I learned about the singleton pattern, which is basically a design pattern where a given class only ever has 1 instance and can be accessed globally. The tutorial I followed for adding sound effects used this pattern.  
  
I also learned about coroutines, which are functions that can yield their execution and resume executing later, which lets you do things asynchronously. I want to learn more about them in depth, since it seems like they might have been a better way to implement tile-based player movement compared to what I did. I used a coroutine for the player death animation so that different parts of the animation would play one after the other and so that the game over screen would appear a little bit after the animation finished.
  
# What I've Learned On Unity  
Added sound effects  
  
Added background music  
  
Animated the player when moving and picking stuff up  
  
Player dies when hit by laser  
  
Created the various UI screens (tutorial, main menu, game over, level clear, pause)
  
Froze player actions during the above screens  
  
Furthest level reached is saved, start button from main menu continues at the furthest reached level  
  
Reached a total of 10 levels created (4 are tutorial levels)  
  
General bug fixes for everything I ran into while testing  
  

# Issues I've Encountered and How I've Addressed Them  
I had a few issues with sound effects either playing when they shouldn't or not playing when they should. I had to reexamine my code to find the errors in my logic.  
  
Had some issues with saving/loading the correct level when working with user progress. I found that I was saving the furthest level without loading it in the awake function of the scene switcher that I was using in each level. This caused the scene switcher in the main menu to overwrite the furthest level as 1 (the default value) during its awake, before loading it in during my LoadFurthestLevel() function. This was the error that happened during my presentation in class.
