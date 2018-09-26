![swinlogo](https://user-images.githubusercontent.com/43190976/45724828-7b4a2c00-bbea-11e8-9577-d80969926385.jpg)

#  This is our team and the team members.

## Team 3
Class Day & Time: Wed 08:30am-10:30am
## Team Members:
1. Jeremy Tan Zengxiang 101208038
2. Jeremy Toh Hong Hing 101213618
3. Alibek Maratov       100060512

## Title Details
**Creating a Battleship Game**

## Overview of the gameplay
* A player versus player strategy game. Setting up ships on the battlefield and figuring out where the ships of the other player is. 
* Target Platform : Windows OS 
* Visual Style    : Retro 
* Audio Style     : wav/mp3 sound effects

## Game screens and flow
[[images/battleshipScreenFlow.PNG]]

## User Interface
* When the game start, it will go into the opening cut scene which would be something like the SwinGame SplashScreen as an example.
* After the cut scene, the main menu screen shows up with the options such as Tutorial, Play and Exit and some background music.

(Images shown is just a sample main menu and not the actual product) 

[[images/battleshipMainMenu.PNG]]
* When selecting Tutorial, the players will go through the tutorial mode to understand the basic gameplay and controls. The players are able to quit tutorial mode at any given time by pressing escape.
* When selecting Play, the first player will start the game by placing the battleships on the game board followed by the second player. Once done, the player will be directed to the gameplay screen and start the game.

(Images shown is just a sample game board and not the actual product)

[[images/battleshipGameBoard.PNG]]
* During Gameplay, the players are able to quit the game at any given time by pressing escape. 
* Once the game is over, players are given an option to play again. If they choose yes, they will proceed to a new game and start placing ships on the game board again. If no, they will be brought to the main menu.

(Images show is just a sample and not the actual product)

[[images/battleshipRematch.PNG]]
* Selecting the Credits in the main menu will play the credit scene. The credit scene can be exited at any time back to the main menu.
* Selecting the Quit will close the program.

# Gameplay
## Setting up the board game
* Each of the player will get an empty grid that must be filled with the provided ship figures.The ships should be allocated accordingly the provided space (10x10 squares). Each of the ship will have it's own fixed size.The five ships are: 

1. Carrier, with five holes
2. Battleship, with four holes
3. Cruiser, with three holes
4. Submarine, with three holes
5. Destroyer, with two holes

![types](https://user-images.githubusercontent.com/43191261/46041617-cb267700-c145-11e8-9575-17b3f77a3274.jpg)

* Two players must be positioned so that none of them can see each others board. After each of the opponent secretly puts his own five ships on the virtual empty grid the "ready" button will appear in order to show that one of the players is ready. After both of them will press the "ready" button, the game will start.

## Basic Gameplay

* Players take turns firing shots (by calling out a grid coordinate) to attack enemy ships.

![battleship_board](https://user-images.githubusercontent.com/43191261/46041453-68cd7680-c145-11e8-8d0b-8bc934b0c946.jpg)

* The player for whom the right to move is, should name the row letter and colomn number. After that, the opponent checks the coordinate, if there was no part of his ships there he verbally responds "miss", and if guessed correctly, accordingly "hit". The place for missed shots will be marked as blue stars, and when hit, orange stars. After one of the final guesses will be correct the mini explosion will be shown to both sides, which represents that one of the opponents ship got eliminated from the game.

### Example:

![example](https://user-images.githubusercontent.com/43191261/46043186-ee532580-c149-11e8-9e90-6937871f288e.jpeg)

### The game will be finished when one of the opponents will run out of ships.

## Rules
1. The person can continue his turn until the shot will be missed.
2. The ships must be aligned either vertically or horizontally,any other option is prohibited.
3. It is not allowed to cheat by whispering the coordinates to a third party or sharing the screen with the opponent.
4. The shots and the missed stars must be allocated accordingly, no cheating is allowed.
5. The shot can not be repeated in the same place twice.

## Sounds to be added
1. "Sound of placing the ships"
2. "Miss" shot.
3. "Hit" shot.
4. "Explosion".
5. "Victory".
6. "Loss".
7. "Ready button".

# Assets
1. Pictures.
2. Sound effects.
3. Mute button.
4. Be able to pause the game.
5. Timer.
6. Animation.


