# Journal Entry #01

Note: I sectioned this journal entry as described in the syllabus, but I'm not entirely sure what the 1st section was supposed to be. So for now I've treated it as being what I learned about game development outside of doing it in Unity

## What I've Learned From Watching Recent Development In Game & Simulation Development
_I don't think its recent so I don't know if it counts for this, but..._  
  
I watched a video on Look Up Textures (LUT).  
How it works is you have your sprite texture in your game, but instead of using the color of each pixel normally, you use that color to get a new color from an LUT.  
  
The RGB value at each pixel of the sprite texture represents a position in the LUT. You look in the LUT at the coordinates derived from the RGB value and use the color at that spot in the LUT as the new color the pixel in your sprite. All of this happens in the fragment shader of a shader that you put on the sprite or parent object.  
  
I imagine that if you have finer gradients or are using 3D, you would want use the LUT within the vertex shader and have the fragment shader interpolate between those vertex colors instead of creating an LUT that accounts for hundreds or thousands of colors.

## What I've Learned On Unity
I've been working on the Flappy Bird project, so far I've done everything in the tutorial video except for saving the high score. I've listed the Unity concepts/tools that I learned through the tutorial below:

- Familiarizing my self with the editor interface
- Importing assets
- Creating game objects
- Adding components to game objects
- Referencing game objects inside of scripts
- Adding both public (to be changed in editor) and private variables to scripts
- Moving objects with rigidbody
- Checking for inputs in a script
- Moving objects without rigidbody
- Creating prefabs out of game objects
- Instantiating prefabs and destroying the instances later
- Using UI elements such as text
- Basics of scene management
- Using basic particle effects
- Using the animation tools

## Issues I've Encountered and How I've Addressed Them
- I had trouble trying to use images as particles in Unity, so I looked at a tutorial on YouTube which helped me get it working
- I also had some problems using the animation system in Unity since there are many different windows I need to do stuff in. I tried looking up the problems I was having and found some helpful answers from Unity community discussion posts of people facing similar problems.