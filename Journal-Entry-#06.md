By: Samuel Waters

# What I've Learned From Watching Recent Development In Game & Simulation Development
Nothing this week.

# What I've Learned On Unity
Finished with the Receiver, fixing the issues from last week.

Not much this week, spent a decent amount of time with the storyboarding and 10-page GDD.

# Issues I've Encountered and How I've Addressed Them
Had trouble last week when the receiver was not detecting collisions with the laser when its created. Turns out that since the MechCollider on the laser is technically a 3D element, it does not get detected by Physics2D operations. I found a workaround by adding logic to the laser that activates the receiver from the laser.
