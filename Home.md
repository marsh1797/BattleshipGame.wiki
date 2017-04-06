# Battleship Game 

## Team and Title Details
Team:
* Marshall Mathias Wong LinWen
* Sally Yong Ming
* Wong Kai Chiek
* Eva Cheong Chiek Hua 

### Game Title: Battle Ship Game

### Functional Issues
1.There is no back button to return to the main menu after clicking on the start button as shown in figure below. Also, there is no information provided in the game that "ESC" key press acts as the back button.

![](https://github.com/marsh1797/BattleshipGame/blob/master/images/Battleships.jpg)

2.The mouse pointer does not in-sync with the fleet position that the player would like to assign to in the grid. 

3.Shots score shown in game is different from the sum of hits and splashes(as shown in the figure below) which supposedly shots and the total of hits and splashes must be equal. 

![](https://github.com/marsh1797/BattleshipGame/blob/master/images/score.jpg)

4."=WINNER=" will be shown on screen indicating the player wins the game however sometimes this is not the case which the message is not present.

5.This game doesn't have a confirm popup box before user quits the game.

6.Fleet direction can be changed to either horizontal or vertical by pressing on ARROW RIGHT and ARROW UP key. However, user is also able to press ARROW LEFT and ARROW DOWN key to change the direction which is not a good UI design.

![](https://github.com/marsh1797/BattleshipGame/blob/master/images/direction.jpg)

***

## File Listing and Description

### 1. Resources Folder
1.1 animations folder 

	1.1.1 splash.txt - Contains information regarding splash and explosion animation and how many frames its under.
	1.1.2 startup.txt - Contains information of SwinGame splash screen in frames. 

1.2 bundles folder

	1.2.1 FileDialog.txt - Contains information on images, sound effect error sound. 
	1.2.2 splash.txt - Contains information on loading all resources used by the splash screen.

1.3 fonts folder

	1.3.1 arial.ttf - Arial font
	1.3.2 cour.ttf - Cour font
	1.3.3 ffaccess.ttf - ffaccess font		
	1.3.4 maven_pro_regular - Maven regular font

1.4 images folder

	1.4.1 deploy.jpg - Ship deploy imagen
	1.4.2 deploy_button_hl.jpg - Deploy button image
	1.4.2 deploy_dir_button_horiz.jpg - deploy button image
	1.4.3 deploy_dir_button_vert.jpg - deploy button image	
	1.4.4 deploy_play_button.jpg - Play button image
	1.4.5 deploy_randomize_button.jpg - Randomize button image
	1.4.6 discover.jpg - Discovery image 
	1.4.7 explosion.png - Explosion image
	1.4.8 fdFile.png - File looking image
	1.4.9 fdFolder.png - Folder looking image
	1.4.10 FileDialog_Active.png - Active dialog image
	1.4.11 FileDialog_Background.png - Background dialog image
	1.4.12 FileDialog_Inactive.png - Inactive dialog image
	1.4.13 FileDialog_Scroll.png - Scroll dialog image
	1.4.14 FileDialog_ScrollSmall.png - Small scroll dialog image
	1.4.15 loader_empty.png - Empty loader image
	1.4.16 loader_full.png - Full loader image
	1.4.17 main_page.jpg - Main page image
	1.4.18 ship_deploy_horiz_1.png - Deploying ship image
	1.4.19 ship_deploy_horiz_2.png - Deploying ship image
	1.4.20 ship_deploy_horiz_3.png - Deploying ship image
	1.4.21 ship_deploy_horiz_4.png - Deploying ship image
	1.4.22 ship_deploy_horiz_5.png - Deploying ship image
	1.4.23 ship_deploy_vert_1.png - Deploying ship image
	1.4.24 ship_deploy_vert_2.png - Deploying ship image
	1.4.25 ship_deploy_vert_3.png - Deploying ship image
	1.4.26 ship_deploy_vert_4.png - Deploying ship image
	1.4.27 ship_deploy_vert_5.png - Deploying ship image
	1.4.28 splash.png - Splash image
	1.4.29 Splashback.png - Splashback image
	1.4.30 Swinburne.jpg - Swinburne logo image
	1.4.31 SwinGameAni.jpg - Swingame image
	1.4.32 SwinGameAni.png - Swingame pattern image

1.5 panels folder

	1.5.1 FileDialog.txt - Contains information related to code and fonts loading and images.

1.6 sounds folder 

	1.6.1 error.wav - Error warning sound
	1.6.2 hit.wav - explosion sound when got hit 
	1.6.3 horrordrone.mp3 - Drone sound
	1.6.4 lose.wav - Loser sound effect
	1.6.5 sink.wav - Sound effect when ship got sinked 
	1.6.6 SwinGameStart.vlc - Starting game sound
	1.6.7 SwinGameStart.wav - SwinGame intro sound
	1.6.8 watershot.wav - Sounds of water shots
	1.6.9 winner.wav - Sound effect for winner

1.7 highscores.txt - List of highscores in Game

1.8 SwinGame.icns - SwinGame ios macintosh os x resource file

1.9 SwinGame.ico - SwinGame icon


### 2. lib folder 
2.1 godly folder 

	2.1.1 libSGSDK.dylib - Swingame file extension from mac os x

2.2 mac folder 

	2.2.1 libSGSDK.dylib - Swingame file extension from mac os x

2.3 sdl13 folder 

	2.3.1 libSGSDK.dylib - Swingame file extension from mac os x

2.4 win folder

	2.4.1 jpeg.dll - Application extension file used by the operating system
	2.4.2 libfreetype.dll - Application extension file used by the operating system
	2.4.3 libogg-0.dll - Application extension file used by the operating system
	2.4.4 libpng12-0.dll - Application extension file used by the operating system
	2.4.5 libpng13.dll - Application extension file used by the operating system
	2.4.6 libtiff-3.dll - Application extension file used by the operating system
	2.4.7 libvorbis-0.dll - Application extension file used by the operating system
	2.4.8 libvorbisfile-3.dll - Application extension file used by the operating system
	2.4.9 mikmod.dll - Application extension file used by the operating system
	2.4.10 ogg.dll - Application extension file used by the operating system
	2.4.11 SDL.dll - Application extension file used by the operating system
	2.4.12 SDL_gfx.dll - Application extension file used by the operating system
	2.4.13 SDL_image.dll - Application extension file used by the operating system
	2.4.14 SDL_mixer.dll - Application extension file used by the operating system
	2.4.15 SDL_net.dll - Application extension file used by the operating system
	2.4.16 SDL_ttf.dll - Application extension file used by the operating system
	2.4.17 SGSDK.dll - Application extension file used by the operating system
	2.4.18 smpeg.dll - Application extension file used by the operating system
	2.4.19 swingame.rc - swingame resource script file
	2.4.20 zlib1.dll - Application extension file used by the operating system

2.5 cygpath file ------

2.6 SwinGame.dll - SwinGame application extension file used by operating system

2.7 SwinGame.mdb - SwinGame databases


### 3. bin folder 
3.1 Debug folder

	3.1.1 Resources Folder (Refer to 1. Resources Folder above)
	3.1.2 battleships.exe - Battleship Game application file
	3.1.3 battleships.pdb - File created from source files during debugging of battleships
	3.1.4 jpeg.dll - Application extension file used by the operating system
	3.1.5 libfreetype.dll - Application extension file used by the operating system
	3.1.6 libogg-0.dll - Application extension file used by the operating system
	3.1.7 libpng12-0.dll - Application extension file used by the operating system
	3.1.8 libpng13.dll - Application extension file used by the operating system
	3.1.9 libtiff-3.dll - Application extension file used by the operating system
	3.1.10 libvorbis-0.dll - Application extension file used by the operating system
	3.1.11 libvorbisfile-3.dll - Application extension file used by the operating system
	3.1.12 mikmod.dll - Application extension file used by the operating system
	3.1.13 ogg.dll - Application extension file used by the operating system
	3.1.14 SDL.dll - Application extension file used by the operating system
	3.1.15 SDL_gfx.dll - Application extension file used by the operating system
	3.1.16 SDL_image.dll - Application extension file used by the operating system
	3.1.17 SDL_mixer.dll - Application extension file used by the operating system
	3.1.18 SDL_net.dll - Application extension file used by the operating system
	3.1.19 SDL_ttf.dll - Application extension file used by the operating system
	3.1.20 SGSDK.dll - Application extension file used by the operating system
	3.1.21 smpeg.dll - Application extension file used by the operating system
	3.1.22 SwinGame.dll - Application extension file used by the operating system
	3.1.23 zlib.dll - Application extension file used by the operating system

### 4. src folder
4.1 Model Folder

	4.1.1 AIHardPlayer.vb - Source code for AI player with a player level of Hard. Incldudes actions performed by AI player.
	4.1.2 AIMediumPlayer.vb - Source code for AI player with diffculty level of Medium.Includes actions which are programmed for the AI player.
	4.1.3 AIOption.vb - Source code for selection of AI difficulty levels
	4.1.4 AIPlayer.vb - Basic source code with actions mounted on for AI player.
	4.1.5 AttackResult.vb - Source code for result of shot has been made in the game
	4.1.6 BattleShipsGame.vb - Source code for the game where it adds two make sure that both players ships are all deployed before staring the game. Allows players to shootand swap turns. Check if players are detroyed.
	4.1.7 Direction.vb - Source code for orienting ship direction
	4.1.8 ISeaGrid.vb - Source code which defines readonly interface of gird. Allows player to see and attack opponents grid
	4.1.9 Player.vb - Source code for player to have own grid and see enemy grid.Also to check if ships are deployed or destroyed.
	4.1.10 ResultofAttack.vb - Source code to initialize result of attack.
	4.1.11 SeaGrid.vb - Source code to define the grid which the ships are deployed.
	4.1.12 SeaGridAdapter.vb - Source code t allow change of sea grid view. Allows presented ship to change view into sea tile instead of ship tile.	
	4.1.13 Ship.vb - Source code of all ship details.
	4.1.14 ShipName.vb - Source code in enum of ship names. 
	4.1.15 Tile.vb - Source code for tile to know its location on the grid, if it is a ship or if it has been shot before.
	4.1.16 TileView.vb - Source code in enum of the values visible for a given tile.

4.2 DeploymentController.vb - Source code to get the ship that the mouse is currently over in the selection panel.

4.3 DiscoveryController.vb - Source code which hanldes the battle phase.

4.4 EndingGameContrller.vb - Source code responsible for managing the interactions at the end

4.5 GameController.vb - Source code responsibe for controlling the game, managing user input and displaying the current state of the game.

4.6 GameLogic.vb - Source ceode which defines flow of the game or logics.

4.7 GameResources.vb - Source code declaring and managing all resources used throughout game.

4.8 GameState.vb - Source code which represents the state of te Battleships game play.

4.9 HighScoreController.vb - Source code which controls displaying an collecting high score data.

4.10 MenuController.vb - Source code which handles the user interactions from the menus in the game.

4.11 UtilityFunctions.vb - Source code which includes a number of utility methods for drawing and interacting with the Mouse.

 5. build.sh - Shell Script file which builds all compiled files together.

 6. clean.sh - Cleans out all debugged folders which were previously run on previous build.

 7. contributors.txt - List of contributors to the project

 8. out.txt ---------

 9. README.md - Project running instructions

 10. run.sh - Runs the built files and debugs the game.

## Unnecessary Files

Some Unnecessary files are included in the lib folder such as:
* libSGSDK.dylib (located in godly, sdl13 and mac folder which is a file extension for MAC OS X)

Or even in the main folder 
* out.txt
* (no name txt file)


***
##  How much of the code has been documented:
The codes have been documented thoroughly as at the beginning of every vb file, function & method, XML documentation is found. 

## What Needs to be Done after Converting:
Based on the functional issues stated above and the analysis of codes, changes in these areas must be made:

### 1.GetShipMouseisOver() in DeploymentController.vb

![](https://github.com/marsh1797/BattleshipGame/blob/master/images/GetShipMouseisOver().jpg)
During the deployment stage where the player can customize the position of their ships, this method is suppose to select the ship where the mouse is over. But in the game, the ship will only be selected when the player clicks on it.

_**Changes that need to be made: Allow the user to select the ship they want to position when the mouse hovers over it.**_

### 2. DoDeployClick() in DeploymentController.vb

![](https://github.com/marsh1797/BattleshipGame/blob/master/images/DoDeployClick().jpg)
This method is responsible for for positioning the ships based on where the mouse clicks. Instead, it places the ship 3 vertical squares away from where the mouse clicks. That means that, when the player wants to place their ships at the most outer squares, they have to click outside the grid.

_**Changes that need to be made: Make the mouse pointer in-sync with the fleet position that the player wants in the grid.**_

### 3. DrawEndofGame() in EndingGameController.vb 

![](https://github.com/marsh1797/BattleshipGame/blob/master/images/DrawEndofGame().jpg)
This method is responsible for displaying the whether the player wins or lose after finishing the game. However, as stated in the functional issues, sometimes, it does not display at all. But when it does, it only shows for about half a second.

_**Changes that need to be made: Make sure the win/lose state is always displayed and delayed for at least 4 seconds**_

### 4. DrawDiscovery() in DiscoveryController.vb

![](https://github.com/marsh1797/BattleshipGame/blob/master/images/DrawDiscovery().jpg)
This method is responsible for displaying the number of shots, hits and splashes the player has made. Sometimes, it does not display correctly (as stated in functional issues above). 

_**Changes that need to be made: Ensure the number of shots, hits & splashes aligned with what is in the game board**_

### 5. SaveScores() in HighScoreController.vb

![](https://github.com/marsh1797/BattleshipGame/blob/master/images/SaveScores().jpg)
SaveScores() is responsible for saving the player's highscore and name to highscores.txt. However, they are not stored in the highscores.txt and when the player closes the game and goes back to look at the high score board, their name and score is not there. 

_**Changes that need to be made: Ensure the player's highscore & name keyed in is stored in highscore.txt and displayed even after the player closes the game**_

## Possible New Features
* Include online duel for the game
* Allow user to send message to the enemy
* Include more game mode for battle ship such as 3 ship game, 5 ship game and 7 ship game
* Improve the graphic and include animation
* Add countdown timer on the playing turn
* Include an option for the user to view the rules and instructions.

