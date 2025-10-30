By: Samuel Waters   
   
# What I've Learned From Watching Recent Development In Game & Simulation Development   
Just reading the textbook. I kind of skimmed over the combat-focused sections for now, since my game doesn't really have that, but will go back later.  

# What I've Learned On Unity   
Implemented Mirrors that reflect lasers.   
Modified lasers so that they update whenever objects are placed on their path or colliding objects are moved away.   
Added in the doors. They don't take you to the next area yet, but they do open and close properly.   
   
# Issues I've Encountered and How I've Addressed Them   
Had an issue where the laser was always reflecting to the same spot. This was because the laser would collide with a wall after being reflected, and the walls are all part of the same tilemap & collider; so when I used the center of the hit object for the lineRenderer it would always be in the same spot. Had to add a check in the code to just use the raw contact point from the RaycastHit2D instead of the center of the object if a wall is hit.   
   
Apparently MeshCollider is not great with being updated at runtime, meaning that the player can now walk into lasers. I fixed this problem by changing to EdgeCollider2D which is more compatible with the LineRenderer and is better with being updated often.   