By: Samuel Waters

## What I've Learned From Watching Recent Development In Game & Simulation Development

I didn't really see any game/simulation development news/content this week. I was busy trying to shorten my Flappy Bird project video to be less than 17 minutes (I got it down to 13).

## What I've Learned On Unity

- I worked on modifying the tile-based movement system from the tutorial I watched to make the movement look more snappy (still in progress)
- I made it so that the player can pickup objects from the ground in front of them and then drop them back down onto tiles
- I started to create the button objects that will power doors and stuff (still in progress)
- I'm using LayerMasks to make sure the player only picks up the right stuff
- I'm using Physics2D.OverlapCircle() to check if there are objects in front of the player (both for movement and pickups)

## Issues I've Encountered and How I've Addressed Them
- I ran into the issue of the player being able to pickup almost anything, which I solved by using the LayerMasks I mentioned above.
- Making the Flappy Bird video shorter was difficult, so I split it into sections that I could combine later and wrote rough scripts for each section so that I didn't lose focus or drag on (as much) when recording
- I also couldn't figure out how to play the game while in scene view for a while. I looked it up and I just had to drag out the game view so that the scene and game views were tabs in separate windows