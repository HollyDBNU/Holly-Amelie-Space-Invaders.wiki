# **Amelie Dale:**
### Entry 1: Initial Game Setup

Commit: [Initial Project Setup](https://github.com/AmelieDale/Space_Invaders_Python/commit/fd7d3e084b969d0beb63b981d7ed728a5b07d084)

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

Entry: Obstacle Development and Debugging 
Commit: Implement obstacle class with grid-based blocks

Purpose: To create a Space Invaders obstacle made from multiple small blocks. This needs to generate correctly, appear at the right size, render on screen, and interact properly with other gameplay elements such as lasers and aliens.

Contains:
* An obstacle class that loops through a 2d grid
* A block class used to generate the obstacle
* Row and column values to create a scalable size.
* Debugging improvements to ensure the obstacle is working and does not crash the game

Testing Performed:
* Checked that the obstacle generated without crashing -> Verified by altering the code so that it no longer caused an Index Error
* Confirmed that the blocks were visible on screen -> Verified by fixing the block class
* Tested different values for block size and spacing -> Verified by finding the ideal scale after trial and error
* Ensure obstacles appeared in the correct position -> verified by altering the printing coordinates
* Verified collisions Between bullets and blocks -> verified by using Pygame's sprite collision

What Went Wrong and How I fixed it:

Error 1: Grid Loop Crash (Index Error)

* One of my first issues I encountered with my obstacle was that the game would crash consistently due to the way I looped through my grid, using my original code below

<img width="891" height="307" alt="image" src="https://github.com/user-attachments/assets/e571c830-884f-421e-b9bf-52a4d8bb5eb2" />

* Whilst this sporadically worked, it failed any time the grid was empty or incomplete, causing an Index Error, Meaning the obstacle wouldn't generate.

<img width="212" height="105" alt="image" src="https://github.com/user-attachments/assets/ad116d1d-119a-402d-bc5c-c3b8c5ec57fe" />

* To fix this , I rewrote the loop using enumerate() (For grid scanning, which therefore fixes the Index Error reliability), which processed each row and column. After implementing this change, the obstacle system, worked correctly and the game stopped crashing.



Error 2: Block Not Rendering (Image/Rect Not Defined)

* Another issue appeared when the obstacles block failed to appear on screen. This happened because the original block wasn't properly classed and didn't refine an image or a rect. Without a surface and a rect position, Pygame had nothing to draw, therefore no block appeared.

<img width="639" height="183" alt="image" src="https://github.com/user-attachments/assets/fb74d5e7-e203-45f0-a08d-2d1d216a6470" />

*To fix this, I created a proper Surface for the block and added a rect using get_rect(topleft=(x, y)). Once these were properly defined, the blocks became visible and the obstacle system worked as intended.

<img width="305" height="72" alt="image" src="https://github.com/user-attachments/assets/bfc69f00-2a10-47fd-a901-3ed91e298564" />


Trial and Error: 
* After fixing the core issues, I began experimenting with the numbers controlling the block size and spacing, which were originally hard-coded as * 3. I tested multiple values to see which produced the best visual result. Increasing the number made the blocks larger and easier to see, while decreasing it made them too small to notice during gameplay. Through this testing, I found a size that matched the classic Space Invaders look while fitting the proportions of my game window.
* This experiment led me to replace many number with a CELL_SIZE constant, making the obstacle system cleaner, more scalable, and much easier to tweak in the future. When we later merged all of our individual components together as a group, this improvement made integration much smoother, as having consistent sizing and cleaner code meant my obstacle system worked seamlessly alongside everyone else’s work.

<img width="158" height="47" alt="image" src="https://github.com/user-attachments/assets/4cfc3374-38e8-4af7-9063-37b75e1078b2" />

<img width="220" height="100" alt="image" src="https://github.com/user-attachments/assets/8a19d47c-ff4a-4423-a6bf-70aaeaf35030" />


How I Used the References:

When creating my obstacle system, I followed examples from online tutorials that demonstrated how Space Invaders obstacles are typically built using grids of blocks.

Reference 1-> Code, C. (2025). Space Invaders Python Code Github - Search Videos. [online] Youtube.com. Available at: https://www.bing.com/videos/search?q=space+invaders+python+code+github&&view=detail&mid=5F769E8800F87FCE775F5F769E8800F87FCE775F&FORM=VAMGZC [Accessed 2 Jul. 2021].

Reference 2-> Maranan, M. (2023). How to Create a Space Invaders Game in Python - the Python Code. [online] Thepythoncode.com. Available at: https://thepythoncode.com/article/make-a-space-invader-game-in-python [Accessed 5 Dec. 2025].

Reference 3-> Shinners, P. (n.d.). Pygame Tutorials - Import and Initialize — Pygame v2.0.0.dev25 Documentation. [online] www.pygame.org. Available at: https://www.pygame.org/docs/tut/ImportInit.html [Accessed 5 Dec. 2025].
