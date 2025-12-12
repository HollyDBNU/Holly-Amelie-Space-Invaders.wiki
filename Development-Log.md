# Planning & Preparation

During the planning and preparation stage, we created a checklist to organise our workflow and ensure we covered every core requirement before moving into full production. 

<img width="278" height="887" alt="image" src="https://github.com/user-attachments/assets/40699788-8729-42f3-9378-8d27fe2d5191" />


We also set several stretch goals to guide our ambitions beyond the minimum specification. 

<img width="873" height="855" alt="image" src="https://github.com/user-attachments/assets/1d5f6bc7-2ba4-4c78-ba49-740787dc73cd" />


By establishing these goals early and planning, we were able to prioritise tasks while still having a ideas for extended features if time allowed.

This planning phase helped ensure our project remained structured, achievable, and adaptable throughout development.

# **Amelie Dale:**

This section of the development log documents the full process of fulfilling the following requirement:

**Requirement: The full invaders array should include the three types of aliens. These should move**
**from side to side, and fire at the player at random. Their speed of movement should increase as the**
**invaders are reduced in number (from being shot).**

Each entry has the following:
- A link to the relevant commit
- Purpose of the entry
- Content of the entry
- Testing performed on the entry

### Entry 1: Initial Game Setup

**Commit:** [Initial Project Setup](274ab7772c40f0fc4d343b570348b52f01eb8df5)

**Purpose:** Creating a base PyGame window onto which we can build our space invaders game as well as a main loop that the rest of the mechanics can be built on.

**Contains:**
- PyGame Initialisation
- A 600x600 window
- A basic game loop which runs at 60 fps
- A placeholder Game class ready for future features

**Testing Performed:**
- Window opens and closes without crashing. Tested by simply running the code and closing the window
![Window open close](https://github.com/user-attachments/assets/a4c73803-7710-44be-b76d-6b4d60f1ecae)

- Verified to be running at 60 FPS. This was done by adding in a line of code reading: print(clock.get_fps())
<img width="1432" height="943" alt="FPS" src="https://github.com/user-attachments/assets/698a70ff-6c18-4239-bdb5-35bfc09faacd" />


### Entry 2: Alien Class Creation and Basic Rendering Integration

**Commit:** [Add Alien Class and integrate basic alien rendering into game loop](https://github.com/HollyDBNU/Holly-Amelie-Space-Invaders/commit/02a831d0059caed7f5c13cefeb4fa35b9789ad8f)

**Purpose:** Introducing the first invader into the game. This stage establishes the foundation for the full alien array by creating an Alien class, organising sprite assets, and confirming that aliens can be instantiated and rendered correctly within the main game loop.

**Contains:**
- Added Alien class
- Added a Graphics/ folder to store alien sprite images
- Added an aliens sprite group to the Game class for managing all invader instance
- Added test code inside the Game class to spawn a red alien to confirm rendering work
- Using Reference 1 to help support and learn Space Invaders. 

**Testing Performed:** 
- Sprites load correctly from file path.
- Alien Rendered successfully:
<img width="607" height="638" alt="Alien Drawing" src="https://github.com/user-attachments/assets/393e3e29-f96c-4c10-ba10-904c920453a1" />

### Entry 3: NumPy-Based Alien Grid Generation

**Commit:** [Implement NumPy-based alien grid generation](https://github.com/HollyDBNU/Holly-Amelie-Space-Invaders/commit/fa432e9c519ec7e820bf78f698c22251134f1c52)

**Purpose:** To place the aliens using a scalable, efficient system that generates the entire alien fleet automatically. Using NumPy's vectorised operations enables consistent grid formation, clean code, and the option to extend to harder levels later on.

**Contains:**
- Added an `alien_grid()` method that builds the formation of aliens using NumPy-generated coordinate arrays
- Added vectorised calculation of alien positions, meaning there is no need for nested loops
- Added row-based colour assignment, producing the classic layered invader appearance
- Integrated the grid generator into game initialisation so the formation loads automatically when the game begins
- Using Reference 3 to support and advice my creation.

**Testing Performed:**
- To test this code, the aliens were drawn to the screen in formation. Spacing and colour coding can be seen:

<img width="610" height="641" alt="Alien Grid - Still" src="https://github.com/user-attachments/assets/c1a5d002-b16e-4d75-811f-2013226a2454" />

### Entry 4: Move the Aliens horizontally and downwards when triggered by hitting the edge of the screen

**Commit:**[Add horizontal movement and edge-triggered downward shift](https://github.com/HollyDBNU/Holly-Amelie-Space-Invaders/commit/a8cec4b5615ef753f2baacdf8380f430e73a881e)

**Purpose:** To give the alien fleet authentic Space-Invaders-style behaviour by enabling horizontal movement, detecting screen-edge collisions, and triggering a vertical drop when the formation changes direction. This creates the classic sweeping descent pattern and lays the groundwork for increasing difficulty as play continues.

**Contains:**
- Integrated horizontal movement by updating all aliens each frame using `self.alien_direction * self.alien_speed`.
- Added edge detection logic inside `alien_finder()` that flips direction whenever any alien touches the left or right screen boundary.
- Implemented `alien_move_down(distance)` to drop the entire alien formation vertically whenever a direction flip occurs.
- Removed old redundant update call so alien movement is now fully handled through the modified update system.
- Ensured movement and edge-checking are called each frame through the run() loop.

Testing Performed:
- Aliens confirmed to be moving down when hitting the edge
- Aliens moving at a consistent speed and changing direction when hitting the edge
- Logic applied to entire fleet
- Visual confirmation:

![Aliens moving sideways and down 2](https://github.com/user-attachments/assets/df1f61c1-eb39-4bec-abba-3af788e65161)

### Entry 5: Laser Class and Timed Random Alien Firing

**Commit**: [Add Laser class and implement timed random alien firing](https://github.com/HollyDBNU/Holly-Amelie-Space-Invaders/commit/38fdb2e4d49b11302a77544ab43d1e24dffd4371)

**Purpose:** To introduce enemy projectile behaviour by allowing aliens to shoot at regular intervals. This update adds the dedicated Laser class, integrates timed firing through Pygame’s event system, and ensures fired lasers behave correctly within the game world. This is a key step toward enabling full combat interactions between the player and the alien fleet.

**Contains:** 
- Added a new laser class for enemy projectiles
- Added logic for selecting a random alien to fire every 800ms
- Integrated laser creation into the main game loop
- Added code to destroy the laser when out of bounds for efficiency

**Testing Performed:**
- Confirmed that the `ALIENLASER `event fires approximately every 800ms using the following code. The output below confirms that the laser is working as expected.

```py
if event.type == ALIENLASER:
                game.alien_shoot()
                print("Shot time:", clock)
```

<img width="209" height="275" alt="Screenshot 2025-12-11 130949" src="https://github.com/user-attachments/assets/67683736-c732-4df8-9061-323220fbe019" />

- Visually confirmed that each spawned laser appears at the correct location and maintains the expected velocity. 

![Aliens Shoot Randomly](https://github.com/user-attachments/assets/df5d4a14-e42d-4563-9ff3-6450f295b289)

### Entry 6: 

**Commit:** [Increase Aliens speed when killed](https://github.com/HollyDBNU/Holly-Amelie-Space-Invaders/commit/99b46ec39e60fbb53938f4d2ecdb3a07c2548d93)

**Purpose:** To implement the requirement that the alien formation becomes progressively faster as their numbers decrease. This introduces dynamic difficulty scaling, reflecting the original Space Invaders behaviour where the final few aliens move significantly faster than the full formation.

**Contains:**
- Logic in check_alien_speed_up() to increase alien_speed whenever the alien count decreases
- Added code to kill a random alien when the spacebar is pressed to demonstrate for the individual requirement

**Testing Performed:**
- Visual confirmation of aliens being 'killed' at random when spacebar pressed:

![Aliens killed at random](https://github.com/user-attachments/assets/c5c2c6f1-2943-4057-a2ea-d5d9bb7902b7)

- Used the following code to confirm that speed increases when alien count decreases. The image shows that speed is increasing as alien count decreases.

```py
if alien_count < self.previous_alien_count:
            base_speed_increase = 0.03
            speed_increase = base_speed_increase * self.speed_multiplier

            self.alien_speed = min(self.alien_speed + speed_increase, self.max_alien_speed)
            print('Speed:', self.alien_speed, 'Alien Count:', alien_count)

            if self.use_numpy:
                self.create_alien_positions()    
```

<img width="301" height="306" alt="image" src="https://github.com/user-attachments/assets/556e512a-196a-4743-8f2e-f45f16cadd5e" />

### Entry 7: Start Menu System Implementation

**Commit:** [Add Start Menu and NumPy powered difficulty modes](https://github.com/HollyDBNU/Holly-Amelie-Space-Invaders/commit/1dd2a826c498837ddddd2f295c06701918494fb8#diff-309aee6e617234ad6c72c0981a7e37d079d849d623130d387854caab348db4b0L18-R250)

**Purpose:** To introduce a functional start menu that appears before gameplay begins, allowing the player to choose a difficulty mode. 

**Contains:**
- Added `self.show_menu`, `self.buttons`, and supporting variables to enable menu display and input handling
- Implemented `draw_start_menu()` to render:
  - The Space Invaders title
  - Easy / Medium / Hard buttons
  - Instruction text
- Added logic to record button rectangles for click detection
- Prevented the main game from running while the menu is active by returning early in `run()` when `self.show_menu` is `True`

**Testing Performed:**
Verified the menu renders correctly on launch, including title and three selectable options. Further testing occurred once difficulty levels has been established.

<img width="600" height="600" alt="start_menu_screenshot" src="https://github.com/user-attachments/assets/dd91c841-b345-462a-9808-293b5c0ed7e1" />

### Entry 8: Difficulty Settings and Timer-Based Alien Firing

**Commit:** [Integrate start menu, difficulty selection, and NumPy alien updates](https://github.com/HollyDBNU/Holly-Amelie-Space-Invaders/commit/1dd2a826c498837ddddd2f295c06701918494fb8#diff-309aee6e617234ad6c72c0981a7e37d079d849d623130d387854caab348db4b0L18-R250)

**Purpose:** To configure game behaviour based on selected difficulty and connect this into the alien movement system and timed alien shooting mechanic.

**Contains:** 
- Added `set_difficulty(level)` to configure:
  - `use_numpy` toggle
  - Vertical movement patterns for Medium and Hard(sine, sine+phase)
  - `speed_multiplier`
  - `alien_timer_interval`
- Automatic rebuilding of alien NumPy arrays through `create_alien_positions()` once difficulty is selected
- Integrated timed alien firing using:
  - `ALIENLASER = pygame.USEREVENT + 1`
  - `pygame.time.set_timer(ALIENLASER, self.alien_timer_interval)`
- Ensured the main loop listens for `ALIENLASER `and triggers `alien_shoot()` accordingly

**Testing Performed:**
- Raised and resolved Issue #1: [Menu buttons drawn but clicks do not register.](https://github.com/HollyDBNU/Holly-Amelie-Space-Invaders/issues/1)
- Raised and resolved Issue #2: [Aliens stop moving left/right when NumPy movement patterns are enabled](https://github.com/HollyDBNU/Holly-Amelie-Space-Invaders/issues/2)
- Raised and resolved Issue #16: [Vertical distortion when aliens die in Medium and Hard](https://github.com/HollyDBNU/Holly-Amelie-Space-Invaders/issues/16)
- Raised and resolved Issue #17: [Fleet does not move down on wall collision in Medium/Hard (NumPy movement enabled)](https://github.com/HollyDBNU/Holly-Amelie-Space-Invaders/issues/17)
- Visually confirmed that each level has a fleet in a coherent grid, and movement is expected. 
  - Easy:

![easy](https://github.com/user-attachments/assets/e171c02e-6164-4b16-b19e-8c1118b20aa6)

  - Medium:

![medium](https://github.com/user-attachments/assets/7a52da82-da17-43fb-9f7f-719f79f007d5)

  - Hard:

![hard](https://github.com/user-attachments/assets/fdb92feb-a7f4-48dd-977f-ae25df070b3c)

- Confirmed that each levels speed still increases when aliens are killed using the following code:
```py
if alien_count < self.previous_alien_count:
            base_speed_increase = 0.03
            speed_increase = base_speed_increase * self.speed_multiplier

            self.alien_speed = min(self.alien_speed + speed_increase, self.max_alien_speed)
            print('Speed:', self.alien_speed, 'Alien Count:', alien_count)

            if self.use_numpy:
                self.create_alien_positions()
```
  - Easy:
<img width="299" height="254" alt="image" src="https://github.com/user-attachments/assets/4fab259c-eeb8-4cf0-8f7a-a6ff78f68a74" />

  - Medium:
<img width="295" height="305" alt="image" src="https://github.com/user-attachments/assets/ddf7e2d5-dd90-4c3f-8094-e16ffbf9b65d" />

  - Hard:
<img width="294" height="256" alt="image" src="https://github.com/user-attachments/assets/2d89f7ea-c1f7-4330-af33-27b423b989d2" />


### Entry 9: Custom Fonts and Start Screen Graphic Integration

**Commit:** [Add Custom Fonts and start screen graphic
](https://github.com/HollyDBNU/Holly-Amelie-Space-Invaders/commit/9568b5fdf8136d4c5ca23fa7d1ece5325b8772d2)

**Purpose:** To enhance the presentation quality of the start menu by introducing custom typography and adding a visual graphic asset. This update supports a more polished and thematic introduction to the game, improving user experience before gameplay begins.

**Contains:** 
- Imported custom font files for the title text and animated graphic element
- Updated `draw_start_menu()` to use the custom font
- Added a start screen graphic element beneath the title
- Used horizontal scrolling logic for the graphic using `inv_x1`, `inv_x2`, and `inv_speed` to create a continuous animated effect.
- Supported by using Reference 2.

**Testing Performed:**
- Raised and Resolved Issue #11: [Rotating invader banner stops mid-loop on start screen](https://github.com/HollyDBNU/Holly-Amelie-Space-Invaders/issues/11) 
- Visual confirmation of start screen displaying correctly:

![Start Screen with Graphics](https://github.com/user-attachments/assets/5e974bf2-3835-4764-814b-9f9257d4da05)

### Summary

In summary, the alien fleet now performs all behaviours listed in the requirement, as well as enhanced movement modes. 

The final implementation meets the requirement by providing:
- A complete alien formation made up of three different types.
- Side-to-side movement with screen-edge detection
- Downward stepping behaviour
- Randomised alien firing at timed intervals
- Progressive speed increases as aliens are killed

The final implementation also goes beyond the brief by: 
- Implementing a functional start menu
- Incorporating difficulty scaling using NumPy functions


#Reference list

* Reference 1 -Code, C. (2021). clear code github spoace invaders - Search Videos. [online] Bing.com. Available at: https://www.bing.com/videos/search?q=clear+code+github+spoace+invaders&&view=detail&mid=5F769E8800F87FCE775F5F769E8800F87FCE775F&FORM=VRDGAR [Accessed 15 Nov. 2025].

* Reference 2 - Nguyen, F. (2024). retrotech - Search - dafont.com. [online] Dafont.com. Available at: https://www.dafont.com/search.php?q=retrotech [Accessed 20 Nov. 2025].

* Reference 3 - Williams, A. (2024). PyTutorial | How to Install NumPy in Python. [online] Pytutorial.com. Available at: https://pytutorial.com/how-to-install-numpy-in-python/ [Accessed 28 Nov. 2025].

# **Holly Dickinson:**

# Obstacle Requirement

Entry: Obstacle Development and Debugging 
Commit: Implement obstacle class with grid-based blocks

Purpose: The purpose of this entry is to document the full development journey of my obstacle system for the Space Invaders project. The obstacle is constructed using a grid of small block sprites, and must render correctly, scale properly, and interact with gameplay elements such as lasers. This log explains the original issues, the improvements I made step-by-step, and the testing carried out to refine the final design.
General techniques are demonstrated in online tutorials (Reference 1; Reference 2), while the Pygame-specific implementation details—such as creating Surfaces and rects—were guided by the official Pygame documentation (Reference 3).

Contains:
* An obstacle class that loops through a 2d grid
* A block class used to generate the obstacle
* Row and column values to create a scalable size.
* Debugging improvements to ensure the obstacle is working and does not crash the game

## Initial Code — Early Obstacle Structure

The first version consisted of a basic Block class and Obstacle class. At this stage the system loaded, but several features were missing such as proper rendering, positioning logic, and collision-ready rects. This resulted in unreliable visuals and inconsistent obstacle behaviour.


<img width="1552" height="596" alt="image" src="https://github.com/user-attachments/assets/df6925fe-92b8-4b77-8c20-41f2d7566127" />


## Added Constants for Scalability

I then introduced two constants to make the obstacle more reliable:

* CELL_SIZE – determines the width/height of each block
* BLOCK_COLOR – defines the colour of each block


<img width="380" height="56" alt="image" src="https://github.com/user-attachments/assets/bbd896cb-c739-4a5c-a1da-d2d0844348e1" />



These changes removed hard-coded magic numbers and made future editing far easier.

## Added pygame Import

A simple but essential step: ensuring pygame was imported at the top of the file. Predominately using reference 3 to help support my actions

This enabled surface creation, rect usage, and sprite functionality. Which I then checked within the Terminal.


<img width="876" height="193" alt="image" src="https://github.com/user-attachments/assets/b80e060c-ccdb-4c83-a148-9286b3a4facc" />

## Improved the Block Class

The Block class was rewritten to become a proper Pygame sprite. 

Improvements included:
* Creating a visible Pygame Surface Filling the surface with the selected block colour 
* Adding a rect for rendering and collision detection Removing placeholder code and replacing it with meaningful logic 

This allowed each block to display correctly and interact with lasers. 

<img width="88" height="70" alt="image" src="https://github.com/user-attachments/assets/398e20fd-adb6-449a-bc44-63fa030856c8" />


## Designed the Obstacle Grid Shape

I replaced a partial early grid with a fully structured shape representing the classic Space Invaders shield. 
The grid defines: Cells that should contain blocks (1) Cells that should remain empty (0) 

This allowed me to visually test the silhouette of the obstacle. 


<img width="314" height="223" alt="image" src="https://github.com/user-attachments/assets/e6ca70da-504f-4cca-84c4-392d5c29f86d" />


6. Completed the Obstacle Class The final version of the obstacle used an improved loop structure: Replaced index-based loops with enumerate() for safer iteration Prevented index errors when rows were uneven Created blocks using CELL_SIZE for correct scaling Added each block to a shared sprite group for rendering & collisions. As a result the obstacle was system fully functional.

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

## Implemented Horizontal Movement

The next stage introduced player-controlled movement through keyboard input.

Enhancements included:
* Using pygame.key.get_pressed() for smooth, continuous input
* Allowing left and right movement through arrow keys
* Ensuring consistent and responsive movement at a fixed speed

This allowed for movement similar to the original Space Invaders arcade game.


![left and right](https://github.com/user-attachments/assets/600dc49a-15db-4816-af8b-1155642ad508)

## Added Laser Firing and Cooldown System

To replicate classic gameplay, the spaceship needed to fire projectiles upward.
After creating a laser file I linked it back to my spaceship allowing it to shoot.
Also incorporating a laser sound to go above and beyond my requirement.

This system ensured lasers fired at a controlled rate while supporting simple audio integration.


![shoot](https://github.com/user-attachments/assets/c95d2c14-7ff4-442b-a780-2e1c4a4d454f)

##Added Boundary Control and Reset Functionality

To ensure stable and consistent gameplay, I introduced boundary's and a reset system were introduced. The boundary logic keeps the spaceship within the playable area, preventing it from moving past either edge. And the reset method was implemented to reposition the player at the start of each round and clear any active lasers. Together, these features created a functional space ship

## References 

* Reference 1-> Code, C. (2025). Space Invaders Python Code Github - Search Videos. [online] Youtube.com. Available at: https://www.bing.com/videos/search?q=space+invaders+python+code+github&&view=detail&mid=5F769E8800F87FCE775F5F769E8800F87FCE775F&FORM=VAMGZC [Accessed 2 Jul. 2021].

* Reference 2-> Maranan, M. (2023). How to Create a Space Invaders Game in Python - the Python Code. [online] Thepythoncode.com. Available at: https://thepythoncode.com/article/make-a-space-invader-game-in-python [Accessed 5 Dec. 2025].

* Studio, E. (2022). The Monogram Font | dafont.com. [online] Dafont.com. Available at: https://www.dafont.com/the-monogram.font [Accessed 8 Dec. 2025].

# Laser Requirment

Entry: Laser Development and Debugging  
Commit: Implement Laser sprite with movement and off-screen removal

Purpose:
The Laser provides the player projectiles used to interact with enemies and obstacles. Each laser is a small Pygame sprite that moves vertically, is managed by a sprite group for updates and collisions, and is removed when it leaves the play area.
This page summarises the design choices, implementation details, and testing performed to ensure reliable firing. References 1 and reference 2 were used to support this creation.

Contains
* A Laser sprite class
* 0ff-screen removal (top and bottom)  
* Small, efficient Surface for minimal draw cost  
* Integration with the spaceship's laser group for update and collision handling, Whilst collisions were not apart of my main requirement, to show that my obstacles worked I incorporated some collision code within my individual main.

## Designing the Appearance 

Before adding any logic, I created a simple representation for the laser:
A small, thin rectangle for a clean “beam” effect
A fixed size, so multiple lasers could be on screen.
A bright red colour to contrast against the green obstacles and dark background.

This was done with a basic Pygame Surface:
self.image = pygame.Surface((2, 12))
self.image.fill((255, 0, 0))

I chose this size after testing it with ((10, 12)) which was thicker, not consistent with the original theme of space invaders.
This approach allowed me to avoid image files and keep the laser lightweight, which is important since lasers can be fired frequently.

## Positioning and Movement

To make the laser fire naturally from the spaceship’s cannon, I positioned it using the ship’s rect.center, which keeps the beam aligned regardless of movement, screen size, or future sprite changes, Once positioned I added a speed class to move lasers in both directions.


![lasers](https://github.com/user-attachments/assets/7701b201-60fb-4c9c-9461-564935c02430)


## Testing & Behaviour
* Verified upward-firing lasers (speed negative) travel toward the top of the screen and are removed when off-screen.
* Verified lasers correctly collide with enemy sprites and obstacles.
* Single-frame and rapid-fire tests ensure cooldowns and multiple lasers are handled by the sprite group without frame hitches.

# Mystery Ship — Development & Enhancements
**Entry:** Mystery Ship Implementation and Polish  
**Commit:** Add autonomous mystery ship with audio, font, and background music

## Purpose
This entry documents the implementation of a Mystery Ship for the Space Invaders project. This feature goes *above and beyond* the base requirement: in addition to implementing a traversing bonus enemy, I added an explosion sound effect, a looping background music track, and a custom retro font for on-screen score and UI, improving player feedback and overall polish. The objective was to increase engagement and demonstrate extra technical and design effort beyond the core assignment.

# Mysteryship - Beyond Requirement

Entry: Mystery Ship Implementation and Polish
Commit: Add autonomous mystery ship with audio, font, and background music

Purpose: This entry documents the implementation of a Mystery Ship for the Space Invaders project. This feature goes beyond the base requirement: in addition to implementing a bonus enemy, I added an explosion sound effect, a looping background music track, and a custom retro font for on-screen score and UI to improve the game . The objective was to increase engagement and demonstrate extra technical and design effort beyond the assignment.


Contains:
* A MysteryShip sprite that goes along the top of the screen and is removed when off-screen or hit.  
* Explosion sound effect on destruction via `pygame.mixer.Sound()`   
* Persistent background music using `pygame.mixer.music` to create atmosphere.  
* A custom font (monogram) for score readouts to increase a space invaders aesthetic.  
* Integration notes on spawn frequency, scoring, and sound management.

## Implementation Summary

* Spawn & timing: Mystery ship appears sporadically using a timed USEREVENT (`MYSTERYSHIP`) set to a random interval (4–8s) to keep encounters unpredictable.  
* Movement: The ship starts just off the right edge and moves left at a fixed speed until it leaves the left side of the screen.  
* Scoring: On hit, the player receives a score bonus (e.g., +500) and a short popup can display the awarded points in a custom font.  
* Audio: Explosion sound plays when the ship is destroyed; background music plays on loop to enhance the game mood.


![Mysteryship](https://github.com/user-attachments/assets/745ed4fc-e009-4856-b5be-b017fec5ecf6)

## Above requirement

While the base requirement was simply to implement core gameplay , the Mystery Ship adds a skill-based reward and several polish features:

* Audio feedback: Explosion sound and background music improves the game making it more enjoyable.
* Visual identity: A custom font for score popups and elevates presentation.
* Gameplay depth: Improves replayability.

## Balancing & Tuning

* Spawn frequency: Randomized between 4–8 seconds to keep it rare and valuable.
* Speed: Tuned to be possible but challenging to hit.
* Score: Large enough (+500) to be meaningful, but balanced.

## Summary

This Space Invaders project demonstrates the full development of key aspects of the game including obstacles, the player spaceship, lasers, and an above-requirement mystery ship feature. Throughout the process, each component was designed, tested, and refined using different techniques supported by online tutorials and official Pygame documentation. The obstacle system was built using a grid of block sprites, the spaceship was added with smooth movement, firing, and boundarys , and a laser system. Beyond the core requirements, a mystery ship was added with sound effects, randomised spawning, custom retro font , and background music to enhance gameplay and presentation. Together, these systems form a polished, functional game.#



# Integration & Collaboration Summary

Throughout the development of our Space Invaders project, we encountered several integration challenges that affected our workflow and final code structure. Most of these issues were related to technical limitations in GitHub, as well as file-path inconsistencies across devices.

### Technical Issues Encountered
## 1. GitHub Sync Failures
During development, GitHub repeatedly experienced syncing issues, including:
* Files appearing updated locally but not pushing correctly
* Merge conflicts occurring even when no conflicting changes existed
* The repository temporarily breaking and refusing to accept commits
* GitHub Desktop occasionally losing connection with the remote branch
* These problems slowed down integration and prevented us from keeping a single, clean shared codebase during some stages of development.

## 2. File Path & Asset Directory Changes

* Another major issue involved asset paths and inconsistent directory structures:
* Image and sound files were stored in different folders on each contributor’s machine
* Pygame asset paths broke after each pull due to mismatched directory names
* File sizes and naming conventions (e.g., uppercase/lowercase PNG names) caused loading failures
* Some assets needed resizing or reformatting to work consistently on both systems
* This required us to repeatedly adjust file paths, standardise folder names, and create fallback loaders to ensure the game ran reliably on both ends.


## To prevent further conflicts:

Due to limited time because of a last minute change of teams and to prevent further time constrains we created and adapted to make the following:

* A fully merged, working version of the game in a separate document which we then integrated into the main.
* A clean file path structure ensuring it is consistent.
* A stable main file where all final adjustments were applied
* This acted as the support when GitHub syncing became unreliable.
* Live Collaboration Sessions

## To ensure we still collaborated actively, we worked together on calls where we:

* Debugged code in real time
* Adjusted logic and gameplay elements together
* Finalised sprite behaviour, shooting mechanics, spacing, and animations
* Verified that both machines were running the game identically


<img width="759" height="193" alt="image" src="https://github.com/user-attachments/assets/178db092-62ee-4c94-ab35-1caa400cf5c0" />



<img width="183" height="567" alt="image" src="https://github.com/user-attachments/assets/8f9fb89f-c623-4d41-8774-b040e683a94a" />



These live sessions allowed us to continue development smoothly despite GitHub issues and ensured both contributors had equal input into the final version of the game.

# Conclusion

Although technical challenges with GitHub syncing, asset path conflicts, and environment differences disrupted our original workflow, we successfully adapted by collaborating directly through real-time calls, in person meetings and working together to build a game and help each other. 
This ensured the final game was co-created, fully integrated, and functioning as intended. 

# Self Evaluation

During our final call we took the time to go through our project, ensuring we hit all criteria and tried to exceed some of them. We created an evaluation ready for our next programming and coding tasks we may get in our jobs or within University.

<img width="994" height="493" alt="image" src="https://github.com/user-attachments/assets/3d3b7751-c806-4d04-93da-e6a019dcbeec" />

