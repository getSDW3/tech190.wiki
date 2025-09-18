By: Samuel Waters

## What I've Learned From Watching Recent Development In Game & Simulation Development

I watched a video on Dual Grid Tile Systems that got recommended to me (again I don't think its anything brand new, but its new to me).  
You would use this for when you have multiple types of flooring and want to draw less tiles than you would have to otherwise.
Basically you have a 'world' grid that does not get shown to the player but represents the physical tiles.   
And you have a 'display' grid that handles the visual appearance of the tiles.  
The display grid is offset from the world grid by 1/2 of the tile size so that for each tile in the visual grid there will be 4 overlapping world grid tiles. The display grid displays the correct tile based on the 4 adjacent world tiles.

With this system, if you have 2 types of flooring, you only need to draw 16 (2^4) tiles with this system since there are only 4 adjacent tiles to consider.  
Without this system you would need to draw 256 (2^8) tiles since there would be 8 adjacent tiles to consider.  

## What I've Learned On Unity

- Completed the finishing touches on the Flappy Bird project, and recorded the video. (its 17 minutes, I need to shorten it)  
- Started with the next project   
- How to set up a Unity project with Git and Git LFS   
- Working with tilemaps
- Creating a basic grid-based movement system

## Issues I've Encountered and How I've Addressed Them
- I found that the particle system did not work properly in the build even though it did in the editor. So I had to change some stuff so that it worked in the build. Learned I will have to debug both the build version and the editor version.   
- Had some issues setting up my Unity project with Git. I looked at some web posts and eventually found a video that helped.  