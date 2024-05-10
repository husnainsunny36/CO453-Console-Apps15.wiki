# Game Description

   
![PyGame](https://github.com/husnainsunny36/CO453-Console-Apps15/blob/master/Images/Screenshot%202024-05-01%20155052.png)
# General Game Requirements
*The student must remove these general features and replace them with a specific game summary and list of proposed specific game features to gain the marks.  The deadline is Week 11*

The game must be based on an Object-Oriented approach using at least three classes and containing the following basic general features.  You can use other languages such as Java or Python.

## Basic Features
1. The player can move a character around the screen to accomplish some objective.
2. Other moving objects/characters will try to stop the player accomplishing their objective.
3. As the player proceeds their score can be increased by certain acts.
4. As the player proceeds their time/health/energy or some other attribute will be decreased by certain acts.
5. There should be graphical setting or background for the game.

## Advanced Features
6. The game contains fixed objects such as walls, trees, rocks.
7. The game should contain collision detection between the player object and other objects
8. Some of the moving characters are animated.
9. The game contains projectiles
10. The game can spawn enemies

## Outstanding Features
11. The game contains sound effects and music
12. The game demonstrates outstanding game play

# Game Analysis & Design
## Game Use Case Diagram 
![Use Case Diagram](https://github.com/husnainsunny36/CO453-Console-Apps15/blob/master/Images/Use%20case%20game.drawio.png)
## Use Case Descriptions 
| Use Case         | Description                                                                                                                                                                |
|------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Start Game       | This is the initial action where the player begins playing the game. This could involve loading the game environment.                                                       |
| Play Level       | Once the game starts, the player enters a specific level or stage. This is where the core gameplay happens. The use case involves navigating the game environment, interacting with game elements, and progressing towards the level's objectives. |
| Collect Points   | This is a sub-use case of "Play Level" where the player collects coins during the gameplay. Collecting coins might contribute to the player's score.                         |
| Shoot Projectiles| Another sub-use case of "Play Level", this involves the player shooting projectiles at enemies.                                                                             |
| Kill Enemies     | Extending from "Play Level", this use case involves the player actively engaging and defeating them. This could impact the player’s survival and progress in the game.      |
| Avoid Enemies    | Extending from "Play Level", this use case involves the player avoiding contact with enemies. This could impact the player’s survival and progress in the game.             |
| Lose/Win         | This use case denotes the conclusion of a game level or session where the player either wins (by meeting the objectives) or loses (by failing to meet objectives or losing all lives/health). |
| Restart Game     | If the player loses or chooses to start over, this use case allows them to restart the game. This will reset the game state to the beginning of the level.                  |
| Exit             | This is the action of quitting the game. It involves closing the game application and terminating all game-related processes.                                                 |
| Player           | The primary user of the system, directly interacting with the game and performing all the use cases described.                                                 |
| Enemy            | Likely a system-controlled actor, which engages with the player in the context of avoiding/killing enemies.                                                 |


## Game Class Diagram 
![Class diagram](https://github.com/husnainsunny36/CO453-Console-Apps15/blob/master/Images/Class%20Diagram%20new.drawio.png)

# Game Testing

## Screen Shots
![Start Game](https://github.com/husnainsunny36/CO453-Console-Apps15/blob/master/Images/Screenshot%202024-05-01%20155203.png)
![Start Game](https://github.com/husnainsunny36/CO453-Console-Apps15/blob/master/Images/Screenshot%202024-05-01%20154933.png)
![Start Game](https://github.com/husnainsunny36/CO453-Console-Apps15/blob/master/Images/Screenshot%202024-05-01%20155052.png)
![Start Game](https://github.com/husnainsunny36/CO453-Console-Apps15/blob/master/Images/Screenshot%202024-05-01%20155149.png)

## Game Video






https://github.com/husnainsunny36/CO453-Console-Apps15/assets/145754978/c7cd2879-af83-4052-a788-fd020073d6c8




# Evaluation
*The student should add five limitations or useful extensions that could be added to the application*
1. Introduce more varied environments with unique themes, obstacles, and aesthetics to maintain player interest over longer play sessions.
2. Add more interactive elements such as platforms that move or change in response to player actions, which can introduce new strategies and challenges.
3. Allow players to customize their character's appearance, which could add a personal touch and increase engagement.
4. Implement a skill or level-up system where players can improve their character’s abilities or unlock new skills as they progress. This can add depth and a sense of achievement.
5. Adding a settings option in the main menu of the game to manage audio preferences, such as turning off music or sound effects, would be an excellent enhancement.