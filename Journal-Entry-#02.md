By: Samuel Waters

## What I've Learned From Watching Recent Development In Game & Simulation Development

I watched a video on Dual Grid Tile Systems that got recommended to me (again I don't think its anything brand new, but new to me).
You would use this for when you have multiple types of flooring and want to draw less tiles than you would have to otherwise.
Basically you have 1 tile grid that is invisible and are the actual physical tiles that interact with stuff. (world grid)
And you have a second tile grid that handles the visual appearance of the tiles. (visual grid)
The visual grid is offset from the world grid by 1/2 of the tile size in both the x and y directions.
For each tile in the visual grid there will be 4 world grid tiles that overlap it.
You then find out which tiles are overlapping and then use them to calculate which tile (image) to display at that spot.
If you have 2 types of flooring, you only need to draw 16 tiles with this system (2^4 b/c there are 4 relevant tiles each with 2 options)
Without this system you would need to draw around 256 tiles since you would place the tile based on all 8 surrounding tiles

## What I've Learned On Unity

Completed the finishing touches on the Flappy Bird project, and recorded the video. (as of now its 17 minutes, I need to shorten it)
Started with the next project
How to set up a Unity project with Git and Git LFS

## Issues I've Encountered and How I've Addressed Them
Learned that everything working when in the Unity editor does not guarantee that it works in the build.  
Need to debug both the build version and the editor version of things.
Had some issues setting up my Unity project with Git. I looked at some web posts and eventually found a video that helped.