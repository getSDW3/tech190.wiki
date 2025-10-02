By: Samuel Waters

# What I've Learned From Watching Recent Development In Game & Simulation Development
I didn't really see any game/simulation development news/content this week.

# What I've Learned On Unity
- Made buttons that get pressed when a player or object is on top of them.
- Made power sockets that turn on when connected to a pressed button, or when the connected socket is turned on.
- Working with drawing order, so that the correct objects appear in front of other objects (i.e. the player should appear above a button when in the same spot.
- Trying to "animate" some of my sprites. The sprites are static, but have both an on and off version, so I am switching the Sprite Renderer sprite between both versions.

# Issues I've Encountered and How I've Addressed Them
- Buttons get pressed if the player moves below and object while carrying a button.
- The player cannot move upwards when carrying certain objects.
- I fixed the above two problems by disabling the colliders on objects when the player picks them up, and reenabling them when the player puts them down.