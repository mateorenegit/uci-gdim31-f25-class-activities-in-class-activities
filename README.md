# in-class-activities
## Hello world!
### W1
Write your W1 activity Devlog here.
In my version of the game I kept the camera as a child within the Cat model as a First Person POV.
However, if the camera was taken off the cat and put outside of the model, it would stay still and not follow the cat.
The player would still be able to view the cat, just not follow it. 
https://whatnotpebble.itch.io/w1

### W2
Create future Devlog sub-headers with the three # symbols, then write your Devlogs below them.
1) Because Floats are fractionless numbers. R, G, B was divided by 3 (0.66666). Int defines only whole numbers, strings and booleans are not applicable because they only regard text or t/f statements, not fractions.
2) Because Int is applicable to only whole numbers. _bounce falls under that category similarly to the specifics of R, G, B. 
3) Its because the value we put did not include f after the whole number 1.0. 
## Open-Source Assets
### W1
- Animals: https://assetstore.unity.com/packages/3d/characters/animals/animals-free-animated-low-poly-3d-models-260727 
- Low-poly environment: https://assetstore.unity.com/packages/3d/environments/landscapes/low-poly-simple-nature-pack-162153 

### W3
Activity 1:
1. The input would be the player's friendship level as well as the flag for the dialogue. The output would be the dialogue succeeding itself. 
2. The method input would be the percentage or decimals. The output is void since the sanity dictates the output, not a if or when. 
3. The method would return a boolean since the beat is dependant on a true or false statement. Basically meaning, "did we hit the beat or not?". The output would be "we hit it" or "we didn't".

Activity 2: 
Metaphor: In the original W1 minigame, the Cat Moving Script itself is the class. The blueprint. 
While the actual script written or key features in it are the Components.
The Member Variables are the data. Data as in the color of the cat, traits, etc. 

Part 3:
The balls get really bright because every time they bounce the value of their color is multiplied (*=) and increased instead of resetting between the bounces. 

### W4
Table #10
1.) We found that adding a Rigid Body to the Cat and and turning Freeze Rotation checked for the X, Y, and Z axis allows the ball to be hit by the cat instead of phased. 
	We added Rigid Body to the Soccerball and Cat but none on the Goal because Rigidbody is only applicable to physics based objects. The Goal doesn't need this.
	The Ball has a sphere collider with Is Trigger unchecked so that the ball can move whereas the goal has Is Trigger checked. The goal only has a box collider on with Is Trigger. 

2.) Me and Yixiong encountered an error in Step 1 where the OnTrigger enter method written with the .tag was not working as written on the slides.
	This was due to the full method type we initially wrote as (Collider other). So we had to write our if statement as:
	        if (other.gameObject.tag == ("Goal"))
To work. Emphasis on other.gameObject.tag! Took awhile to fix and got some assitance but resolved at the end. 

### W6 (Skipped W5)
P1: 
1.) The member variables should be floats and bools. Floats for the movement speed and turnspeed. Bools to check our controls. Replicated from the CatW5 Script.
2.) It should have an Update() method because we want to have this code run frame by frame since its a constant thing. It should also include our Navmesh code with a method 
	like SetDestination() so the deer can walk on our walkable terrain. 
3.) The methods should run every frame (Update() Method) and tell our deer where to walk (SetDestination() method) on the navmesh.

### Week 7"/"W7
i. Unity Engine: We discussed navigating Unity, setting up GameObjects, and troubleshooting issues within the engine.

ii. Unity Coding: We worked on writing and debugging C# scripts involving object movement, timers, and behaviors.

iii. General C# Coding: We discussed variables, methods, classes, data types, conditional statements, and syntax.

iv. Math: We discussed calculating movement speeds, using numerical values, and understanding how time affects movement.

v. Other Tools: We discussed using GitHub and GitHub Desktop to clone repositories, commit changes, and push code.
	https://docs.google.com/document/d/12l7FHfmPBRSnvi6Jb-3WfliCk0vT8dCjRlWnLtkU3Pc/edit?tab=t.0#heading=h.9xlfb9n0qj3f

### Week 8
The problem was that the muskrat was only moving in a singular direction rather than moving where he was facing. Vector3 moves the muskrat with world's Z-axis regardless of the where the muskrat is facing.
Using transform.forward we're able to move however way based on where the muskrat is facing. 

### Week 9
https://docs.google.com/drawings/d/1Q5Lgtvv8ssThyosyRKgx5sTRqwH-rB0GLjLLIyc1DTU/edit?usp=sharing
I got some work done on the GameObject terrain for the ground and placed a few 3D assests like trees and flowers.
I added some Rigidbody and Collider components for the movement and collision detection for the Player GameObject.
I looked at the Katamari code and figured I'd save this for later and work primarily just on the terrain. 

### Week 10
https://docs.google.com/drawings/d/1Q5Lgtvv8ssThyosyRKgx5sTRqwH-rB0GLjLLIyc1DTU/edit?usp=sharing
I worked on the terrain a little more and fixed an issue with the box collider not working with the obstacle houses.
I worked with the rest of my table to help solve their problems with the 2D and 3D finals, like animation transition issues and improper coding. 
I also used the rest of my time trying to find background music for the game. 