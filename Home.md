# Introduction
This app will a create a simple 2D game similar to PacMan where the player moves a character around the screen eating, picking up or shooting some item, whilst other actors (objects that also move around) hinder or get in the way of the player's character completing their mission.    

The app must be developed using Visual Studio, C# and [MonoGame](https://www.monogame.net/) for any suitable platform such as Mobile Phone, Tablet, Games Console or Desktop using IOS, Android, Windows, Linux, PS4, XBox.  If you are working on a Mac with IOS please watch the first 7 minutes of [Getting Started with MonoGame using Visual Studio for Mac](https://www.youtube.com/watch?v=Hxo9A0-qcVo&ab_channel=TheDarksideofMonoGame)

[Please watch the following YouTube Video Series over the Easter Break](https://github.com/BNU-CO453/ConsoleApps15/wiki/Introduction-to-MonoGame)     

Come back from Easter with a selected game outline.   You can start the game from scratch with a new MonogGame project (see the videos for week 9) or take a copy of this 

[ App05 MonoGame Template created by Derek and Andrei by clicking on the **Use this Template** Button](https://github.com/BNU-CO453/App05MonoGame) 
or    
[ App05 MonoGame Template for Mac IOS](https://github.com/BNU-CO453/MacApp05Game)
   
![MonoGame](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/App05%20MonoGame.jpg)
# General Requirements (16 Marks) 
*The student must remove these general features and replace them with a specific game description and list of proposed game features to gain the specified marks.  The deadline is Week 11*

The game must contain the following general features
1. The player must move their character around the screen up/down/left/right dodging the enemy
2. An enemy will move around the screen same as the character and will try to eliminate the player by getting in their way
2. As the player proceeds coins will be laid around the setting to boost the players score.
3. As the player proceeds time/health/score shall be decreased if the player moves around too much or does not collect any coins
4. A compulsory asset must be a graphical setting or a background
5. The game should prevent the player from hitting other items that shall lower their score as walls/enemies.
6. An additional aspect of your own choice should be added to the game.
7. If in pairs or groups each individual must add their own stage.

PLEASE GET A GAME WORKING WITH SIMPLE SPRITES FIRST AND THEN ADD ONE OR MORE OF THESE EXTENSIONS.
The majority of the marks > 70% are for a simple working game.
# Game Use Case Diagram (20 Marks)
![App05 Use Case Diagram](https://github.com/hnisar01/App05Game/blob/master/Images/App05%20use%20case%20.png)
# Use Case Descriptions (20 Marks)
*Move Player - The Player will be able to move the character up/down/left/right around the screen

*Dodge Enemy - There will be an enemy NPC in the game that will try to hit the Player and the Players duty is to make sure they dodge the enemy

*Pickup Coins - To ensure that the player gets a higher score there will be coins laid around the screen that will boost the players score.

*Lose Game - The Player will lose the game by getting hit by the enemy NPC and not achieving the score needed.

*Win Game - The Player will win the game by reaching the score needed to win the game by dodging the NPC and collecting the coins.

*Restart Game - To Restart the game the player must escape the program and run it again
# Game Class Diagram (20 marks)
Controllers Class Diagram
![App05 Class Diagram](https://github.com/hnisar01/App05Game/blob/master/Images/game%20class%20diagram.JPG)
Models Class Diagram
![App05 Class Diagram](https://github.com/hnisar01/App05Game/blob/master/Images/models%20diagram.JPG)
# Game Testing
## Example Finished Game
![Andrei's 3rd Game](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/App05Template.JPG)
## Screen Shots (16 Marks)
Start of the game.
![App05 Use Case Diagram](https://github.com/hnisar01/App05Game/blob/master/Images/App05%20use%20case%20.png)

Middle of the Game. Reaching half the score needed to win.
![App05 Use Case Diagram](https://github.com/hnisar01/App05Game/blob/master/Images/App05%20use%20case%20.png)

Winning the Game.
![App05 Use Case Diagram](https://github.com/hnisar01/App05Game/blob/master/Images/App05%20use%20case%20.png)

Losing the Game.
![App05 Use Case Diagram](https://github.com/hnisar01/App05Game/blob/master/Images/App05%20use%20case%20.png)
## Game Walkthrough (46 Marks awarded in Testing)
*A live demonstration or video of winning the game*
*An live demonstration or video example of loosing the game*
# Evaluation (20 Marks)
*The student should add five limitations or useful extensions that could be added to the application*
1. A multiplayer mode should be allowed.
2. A database where the highest score are saved.
3. The player could choose between the characters.
4. Different controls could be allowed apart from the keyboard.
5. To be able to customise the characters in the game.