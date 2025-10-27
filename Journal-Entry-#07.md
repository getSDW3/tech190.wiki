By: Samuel Waters

# What I've Learned From Watching Recent Development In Game & Simulation Development
Nothing so far.

# What I've Learned On Unity
Implemented Mirrors that reflect lasers.
Modified lasers so that they update whenever objects are placed on their path or colliding objects are moved away.


# Issues I've Encountered and How I've Addressed Them
Had an issue where the laser was always reflecting to the same spot. This was because the laser would collide with a wall after being reflected, and the walls are all part of the same tilemap & collider; so when I used the center of the hit object for the lineRenderer it would always be in the same spot. Had to add a check in the code to just use the raw contact point from the RaycastHit2D instead of the center of the object if a wall is hit.

Apparently MeshCollider is not great with being updated at runtime, meaning that the player can now walk into lasers with my current implementation. Might try to fix by using EdgeCollider2D instead, which should work better, according to my research. But if it doesn't work and I can't stop the player from walking into the lasers, I will just let the player walk into them but kill them when they do.