By: Samuel Waters

# What I've Learned From Watching Recent Development In Game & Simulation Development

Nothing this week

# What I've Learned On Unity
- Getting the Laser to fire
- Using Raycasts
- Using LineRenderer
- Using MeshCollider
- Player cannot walk into laser
- Laser stops when hitting objects
- Started creating the receiver

- Redoing the tile map with tiles that make it easier to tell what's going on

# Issues I've Encountered and How I've Addressed Them

Getting the laser to fire was difficult.  
  
The first issue I had was that it looked like the reference to the laser emitter in the power socket was being treated as null, even though I could see that it wasn't null in the editor. Turns out that I was only trying to fire in the turnOn() function of the socket with the button  and not the one with the emitter. So I had to revise my code so that the power socket would call the turnOn() function in the connected socket rather than just changing is powered to true like how I had it before.  
  
The next issue stopping the laser from working was that the Raycast I'm using for the laser was hitting the emitter's own collider. I couldn't fix by ignoring the Emitter layer since I need the laser to hit _other_ emitters, so I had to start the Raycast a little bit in front of the emitter. This solution only really works since the game is tile-based and I know there won't be any other colliders within 1/2 a tile of the center of the emitter.

Currently I'm stuck trying to get the receiver to detect collisions with the laser when its created.