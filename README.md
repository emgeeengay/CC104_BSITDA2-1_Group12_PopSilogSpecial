POP SILOG SPECIAL ARCADE

A Retro Neon Bubble-Popping Game

Pop Silog Special Arcade is a browser-based arcade game developed using HTML5, CSS3, and JavaScript. 
Players must pop as many bubbles as possible within 30 seconds, build combos, collect special bubbles, and achieve their highest possible score.

---

Group Members

1. Benjamin III C. Oclaray
2. Emgee M. Engay
3. RR Harvey D. Madarang
4. Ricardo Jr. C. Terrado

---

Game Features

- Retro Neon Design - A dark arcade interface with neon colors and a futuristic grid background.
- Bubble Popping - Pop bubbles by clicking or tapping them.
- Growing Bubbles - Bubbles gradually increase in size before automatically disappearing.
- Combo Scoring - Consecutive successful pops increase the points earned, up to 5 points per normal bubble.
- Special Bubbles - Collect golden, green, and orange bubbles for different effects.
- Booster Ability - Use collected booster charges to clear eligible bubbles on the screen.
- Game Timer - Complete the game within the 30-second time limit.
- Best Score - Saves the player's highest score using browser Local Storage.
- Sound Effects - Generates bubble-popping sounds using the Web Audio API.
- Pause and Restart - Pause, resume, or restart the game anytime.

---

Gameplay Instructions

1. Click the **Game!!!** button to start the game.
2. Pop bubbles by clicking or tapping them.
3. Earn points for every normal bubble popped.
4. Build combos by popping bubbles consecutively.
5. Watch out for special bubbles:

| Bubble Type | Effect |
|---------------|---------------------------|
| Golden Bubble | Gives one booster charge. |
| Green Bubble (+5) | Adds 5 seconds to the timer. |
| Orange Bubble (-10) | Deducts 10 seconds from the timer. |

6. Collect golden bubbles to obtain booster charges.
7. Activate the booster to clear eligible bubbles currently on the screen. Golden bubbles are not removed by the booster.
8. Try to achieve the highest score before the timer reaches zero.

Note: The booster can also clear green and orange time bubbles. These bubbles award points when cleared by the booster, but their time effects are not activated.

---

Game Controls

| Control | Function |
|-------------------|-------------|
| Mouse Click / Tap | Pop bubbles |
| Spacebar | Pause / Resume |
| R | Restart the game |
| Shift | Activate booster |
| Sound Button | Turn sound on or off |
| Pause Button | Pause or resume the game |
| Restart Button | Start a new game |
| Booster Button | Activate an available booster |

---

Data Structures Used

1. Arrays

The game uses arrays to store and manage different game objects:

- bubbles[] - Stores all active bubbles.
- particles[] - Stores particle effects created when bubbles pop or disappear.
- floatingTexts[] - Stores floating score notifications displayed after popping bubbles.

2. Objects

JavaScript objects store the properties of individual bubbles, particles, and floating texts.

Bubble objects contain properties such as:

- x and y - Bubble coordinates.
- radius - Current bubble size.
- maxRadius - Maximum bubble size.
- growthDuration - Time needed to reach maximum size.
- age - Time the bubble has existed.
- color - Bubble color.
- type - Identifies special bubble types.

Particle objects contain position, velocity, lifetime, and color properties.

Floating text objects contain position, displayed text, and lifetime properties.

3. Variables

Variables manage the game's state and behavior, including:

- score - Current player score.
- timeLeft - Remaining game time.
- combo - Current combo multiplier.
- bestScore - Highest saved score.
- gameRunning - Determines whether the game is active.
- gamePaused - Determines whether the game is paused.
- soundOn - Controls sound effects.
- boosterStock - Number of available booster charges.
- spawnTimer - Controls normal bubble generation.
- goldenSpawnTimer - Controls golden bubble generation.
- specialSpawnTimer - Controls time bubble generation.

---

Algorithms Used

1. Random Bubble Generation

Uses Math.random() to determine the position and color of newly generated normal bubbles.

2. Bubble Growth Algorithm

Bubbles gradually increase in size based on their age and growth duration. When their growth duration expires, they automatically disappear.

3. Collision Detection Algorithm

Uses the distance formula to determine whether a player's click or tap hits a bubble.

4. Combo Scoring Algorithm

Awards points based on the current combo multiplier. Consecutive successful pops increase the combo up to a maximum of 5. Missing a bubble resets the combo.

5. Game Timer Algorithm

Uses elapsed time through `requestAnimationFrame()` to update the countdown and manage the 30-second gameplay period.

6. Special Bubble Generation Algorithm

Generates golden bubbles and time-related special bubbles at timed intervals. Time bubbles randomly become either a bonus or penalty bubble.

7. Booster Algorithm

Removes all bubbles except golden bubbles currently on the screen and awards points based on the current combo multiplier.

8. Particle Animation Algorithm

Creates particle effects when bubbles pop or disappear. Their positions and lifetimes are updated through the game loop.

---

Key Functions

| Function | Description |
|------------------|--------------------------------------------|
| resizeCanvas() | Adjusts the game canvas to the arena size. |
| createBubble() | Generates a random normal bubble. |
| drawBubble() | Draws bubbles with neon visual effects. |
| createParticles() | Creates particle effects. |
| drawParticles() | Animates and removes expired particles. |
| showPoints() | Displays floating score notifications. |
| drawFloatingTexts() | Animates floating score texts. |
| draw() | Renders the game objects on the canvas. |
| playPopSound() | Generates the bubble-popping sound effect. |
| updateStats() | Updates the score, timer, and combo display. |
| updateBooster() | Updates booster availability and stock. |
| createGoldenBubble() | Generates a golden bubble. |
| createTimeBubble() | Generates a time bonus or penalty bubble. |
| activateBooster() | Activates the booster ability. |
| popBubble() | Detects player input and handles bubble popping and scoring. |
| gameLoop() | Handles the main game animation and updates. |
| togglePause() | Pauses or resumes the game. |
| startGame() | Initializes and starts a new game. |
| endGame() | Ends the game and displays the final score. |

---

Technologies Used

- HTML5 - Provides the structure of the game.
- CSS3 - Handles the retro neon design, layout, and visual effects.
- JavaScript - Controls gameplay, scoring, animations, and interactions.
- HTML5 Canvas - Renders and animates bubbles and particle effects.
- Web Audio API - Generates bubble-popping sound effects.
- Local Storage - Saves the player's best score locally in the browser.
- Google Fonts - Provides the Orbitron and Rajdhani typefaces used in the interface.

---

How to Run the Game

Requirements

- A computer.
- A modern web browser such as Google Chrome, Microsoft Edge, or Firefox.
- The project files.

Project Files

Make sure the following files are inside the same project folder:

CC104_Game_Prod_Prototype1/
│
├── index.html
├── style.css
├── script.js
├── brand-icon.jpg
├── cat-icon.jpg
└── README.md

Steps

1. Download or clone the project repository.
2. Open the project folder using Visual Studio Code.
3. Make sure all required files are present.
4. Open index.html using a web browser or the VS Code Live Server extension.
5. Click the Game!!! button to begin playing.

The game runs directly in the browser and does not require a database or backend server.

---

Project Objective

The objective of this project is to demonstrate the application of fundamental programming concepts, particularly data structures, algorithms, functions, event handling, collision detection, and animation through the development of an interactive browser-based arcade game.

---

Screenshots


---

POP SILOG SPECIAL ARCADE

Pop fast. Build combos. Beat your best!

Developed as a group project for CC104.