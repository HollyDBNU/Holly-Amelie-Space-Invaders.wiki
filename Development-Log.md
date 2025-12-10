# **Amelie Dale:**
### Entry 1: Initial Game Setup

Commit: [Initial Project Setup](274ab7772c40f0fc4d343b570348b52f01eb8df5)

Purpose: Creating a base PyGame window onto which we can build our space invaders game as well as a main loop that the rest of the mechanics can be built on.

Contains: 
- PyGame Initialisation
- A 600x600 window
- A basic game loop which runs at 60 fps
- A placeholder Game class ready for future features

Testing Performed:
- Window opens and closes without crashing. Tested by simply running the code and closing the window
![Window open close](https://github.com/user-attachments/assets/a4c73803-7710-44be-b76d-6b4d60f1ecae)

- Verified to be running at 60 FPS. This was done by adding in a line of code reading: print(clock.get_fps())
<img width="1432" height="943" alt="FPS" src="https://github.com/user-attachments/assets/698a70ff-6c18-4239-bdb5-35bfc09faacd" />



# **Holly Dickinson:**

# Obstacle Requirment

Entry: Obstacle Development and Debugging 
Commit: Implement obstacle class with grid-based blocks

Purpose: The purpose of this entry is to document the full development journey of my obstacle system for the Space Invaders project. The obstacle is constructed using a grid of small block sprites, and must render correctly, scale properly, and interact with gameplay elements such as lasers. This log explains the original issues, the improvements I made step-by-step, and the testing carried out to refine the final design.
General techniques are demonstrated in online tutorials (Reference 1; Reference 2), while the Pygame-specific implementation details—such as creating Surfaces and rects—were guided by the official Pygame documentation (Reference 3).

Contains:
* An obstacle class that loops through a 2d grid
* A block class used to generate the obstacle
* Row and column values to create a scalable size.
* Debugging improvements to ensure the obstacle is working and does not crash the game

## 1. Initial Code, Buggy Obstacle Implementation

My starting point was a basic obstacle system made up of a Block class and an Obstacle class.

The initial attempt included:
* A Block class with no Surface assigned (meaning Pygame had nothing to draw)
* No rect for positioning or collisions
* Hard-coded values (e.g., 3) for spacing
* A grid loop that caused repeated Index Error crashes whenever the grid wasn’t perfectly shaped
Evident within the commit below.


<img width="1552" height="596" alt="image" src="https://github.com/user-attachments/assets/df6925fe-92b8-4b77-8c20-41f2d7566127" />



As a result, this early version produced unreliable rendering, inconsistent behaviour, and frequent crashes.

## 2. Added Constants

To begin to fix previous errors, my next commit introduced two important constants:

* CELL_SIZE → controls the width/height of each grid cell, making the obstacle scalable
* BLOCK_COLOR → defines the fill colour of each block
Evident within the commit below.


<img width="1553" height="266" alt="image" src="https://github.com/user-attachments/assets/ea950a86-e658-4f73-9b8c-ed6817b542ec" />


This helped remove magic numbers and made the block behaviour cleaner and easier to manage later. Which later when combining our codes proved to be helpful as we can line them up and ensure continuity. 

## 3. Added pygame Import

To prepare for the improved rendering system, I added import pygame. I vital step I almost missed out on.
This ensured the file had everything needed for sprite creation, surfaces, and collision functions.
This commit mostly ensured that the module was self-contained.

This was essential because the Pygame library provides the tools for sprite creation, Surfaces, rects, and collision detection.
My understanding of this step came directly from the Pygame documentation (Reference 3).


<img width="1554" height="217" alt="image" src="https://github.com/user-attachments/assets/83831c8b-9740-4d8d-978d-61acda95ba22" />


## 4. Improved Classification of the Block

In this stage, I rewrote the Block class entirely, transforming it into a fully defined Pygame sprite.

Changes included:

* Creating a Pygame Surface so the block is visible.
* Filling the surface with a chosen colour.
* Defining the rect using get_rect() to allow proper placement.
* Removing placeholder variables and replacing them with meaningful logic.

This allowed each block to be drawn correctly and collide with lasers. Evident in the Commit Below.


<img width="1558" height="599" alt="image" src="https://github.com/user-attachments/assets/2f69ba73-c6bb-4bd7-b525-435917b4aaa8" />


## 5. Fully Defined the Grid to Create the Shape

Next, I replaced the partial grid with a full, properly structured grid representing the Space Invaders obstacle shape.

This grid:
* Defines which cells should contain blocks (1)
* Defines which cells should be empty (0)
* Controls the overall silhouette of the obstacle

Creating the grid early allowed me to visually test the obstacle structure before refining the behaviour.


<img width="1559" height="699" alt="image" src="https://github.com/user-attachments/assets/38c5b9f0-3fac-4017-917f-9dd4598ac523" />


## 6. Completed the Obstacle Class

The final obstacle code required a full rewrite of how the obstacle loops through the grid.

Changes included:
* Switching from range(len(grid[0])) to a safer double enumerate()
* Preventing Index Errors when rows were empty or shapes were irregular
* Generating each block using CELL_SIZE instead of hard-coded 3
* Adding the block to a sprite group so Pygame could handle rendering and collisions
* Improving readability and scalability


<img width="1560" height="612" alt="image" src="https://github.com/user-attachments/assets/0b6529fd-3abd-4337-be54-66ea0e335911" />


With these fixes, the obstacle class became robust, modular, and fully functional.

## 7 Incorrect Spacing Formula

The first issue I encountered when creating 4 that needed spacing across the screen was a spacing issue evident below.

Changes included:
* Identifying the incorrect use of usable_width // num
* Replacing it with a gap-based value using (num - 1)
* Ensuring spacing only activates when more than one obstacle exists
* Testing the alignment for consistent positioning


<img width="1359" height="262" alt="image" src="https://github.com/user-attachments/assets/32157107-7b1f-44d9-9bf6-64a417d5084e" />


Instead of dividing the usable width by the number of gaps between obstacles, the code divided by the number of obstacles. This caused the obstacles to appear unevenly spaced, With this fix, the obstacles became evenly distributed between the margins, producing correct placement every time.

## 8 Incorrect Attribute Name

The next issue was a runtime error caused by using the wrong attribute inside the loop, the code attempted to access obs.block_group, which does not exist in the Obstacle class. The correct attribute is obs.blocks_group, containing all block sprites that make up a single obstacle.


<img width="1356" height="438" alt="image" src="https://github.com/user-attachments/assets/5f9090f5-2125-4e7c-8357-a1499ff70362" />


By changing the attribute name and testing the game so it no longer crashed due to the obstacle the obstacle system successfully loaded all block sprites, enabling full interaction with lasers and gameplay events. The tips from Reference 1 helped me to support the fixing and creation of this.


## Trial and Error Improvements

Once the main system worked, I performed some testing to refine the final look.

Colour Testing:
I experimented with colours such as:
((243, 200, 80)) which was yellow but decided to revert back to the ordinal green of 0,255,0 (final choice) As the requirment specified green, and this green shade was similar to other Space invader games.

Colour adjustments helped improve visibility and match the classic art style.

Cell Size Testing:
I tested multiple CELL_SIZE values, including:
6,15 Back to 6

This allowed me to find a value that produced the best balance between clarity, size, and retro styling.

Spacing Test (Original “3”):
I experimented with scaling the spacing value:
Changed 3 → 6
Then back to 3

Finally aligned spacing with CELL_SIZE
This resulted in more consistent proportions.



## How I Used the References:

When creating my obstacle system, I followed examples from online tutorials that demonstrated how Space Invaders obstacles are typically built using grids of blocks.

Reference 1-> Code, C. (2025). Space Invaders Python Code Github - Search Videos. [online] Youtube.com. Available at: https://www.bing.com/videos/search?q=space+invaders+python+code+github&&view=detail&mid=5F769E8800F87FCE775F5F769E8800F87FCE775F&FORM=VAMGZC [Accessed 2 Jul. 2021].

Reference 2-> Maranan, M. (2023). How to Create a Space Invaders Game in Python - the Python Code. [online] Thepythoncode.com. Available at: https://thepythoncode.com/article/make-a-space-invader-game-in-python [Accessed 5 Dec. 2025].

Reference 3-> Shinners, P. (n.d.). Pygame Tutorials - Import and Initialize — Pygame v2.0.0.dev25 Documentation. [online] www.pygame.org. Available at: https://www.pygame.org/docs/tut/ImportInit.html [Accessed 5 Dec. 2025].

# Spaceship Requirement

Entry: Player Spaceship & Mystery Ship Integration
Commit: Implement player movement and mystery ship with explosion sound

Purpose:
The purpose of this entry is to document the full development journey of the player spaceship and mystery ship systems for the Space Invaders project. The player spaceship must move, remain within the screen edge and must shoot. In addition to meeting the core project requirements, I also implemented a mystery ship feature that travels across the top of the and plays an explosion sound when destroyed. This mystery ship was not part of the original specification, but was developed as an above and beyond extension to enhance the gameplay

Contains:
* A Spaceship class which moves and stays within the screen
* A MysteryShip that spawns, travels across the top of the screen, and can be destroyed
* Integration of sounds to load and play an explosion sound when the mystery ship is hit
* Spawn timing logic (intervals/randomised) for the mystery ship to ensure unpredictability
* Small amounts of Collision handling so lasers remove the mystery ship, trigger sound, and update score the rest of the collision requirement has been handled by Amelie due to our split of requirement 2
* Debugging and test notes to ensure movement is smooth, audio plays once per destruction, and no crashes occur.


# Spaceship Requirement (player)

Purpose:
The purpose of this entry is to document the full development process of my player spaceship, The spaceship needed to move smoothly across the screen, fire lasers, and stay within the boundaries. This log outlines the design process, the improvements made throughout development, and the testing. Whilst their may be some links to the firing of lasers, the development of that will be within its own Wiki Section. General gameplay logic and design patterns were explored through online tutorials and documents (Reference 1; Reference 2)

Contains:
* A Spaceship class that handles movement, firing, and positioning
* Boundary logic to keep the player on-screen
* A laser sound effect triggered during firing, above requirement
* Reset functionality to reposition the player between rounds

## Initial Spaceship Setup

The first stage of development involved creating the core spaceship sprite.

Key steps included:

* Loading the spaceship image
* Creating a rect anchored at the bottom centre of the screen
* Introducing a speed variable for movement
* Preparing a laser sprite group for future firing behaviour

This established the basic visual and positional foundation for the spaceship.




