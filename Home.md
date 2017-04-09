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

![](https://github.com/marsh1797/BattleshipGame/blob/588fa74ade7880b5f671321b86a00e1d631c7bbb/BattleshipGame_C%23/images/GetShipMouseisOver().jpg)
During the deployment stage where the player can customize the position of their ships, this method is suppose to select the ship where the mouse is over. But in the game, the ship will only be selected when the player clicks on it.

_**Changes that need to be made: Allow the user to select the ship they want to position when the mouse hovers over it.**_

### 2. DoDeployClick() in DeploymentController.vb

![](https://github.com/marsh1797/BattleshipGame/blob/588fa74ade7880b5f671321b86a00e1d631c7bbb/BattleshipGame_C%23/images/DoDeployClick().jpg)
This method is responsible for for positioning the ships based on where the mouse clicks. Instead, it places the ship 3 vertical squares away from where the mouse clicks. That means that, when the player wants to place their ships at the most outer squares, they have to click outside the grid.

_**Changes that need to be made: Make the mouse pointer in-sync with the fleet position that the player wants in the grid.**_

### 3. DrawEndofGame() in EndingGameController.vb 

![](https://github.com/marsh1797/BattleshipGame/blob/588fa74ade7880b5f671321b86a00e1d631c7bbb/BattleshipGame_C%23/images/DrawEndofGame().jpg)
This method is responsible for displaying the whether the player wins or lose after finishing the game. However, as stated in the functional issues, sometimes, it does not display at all. But when it does, it only shows for about half a second.

_**Changes that need to be made: Make sure the win/lose state is always displayed and delayed for at least 4 seconds**_

### 4. DrawDiscovery() in DiscoveryController.vb

![](https://github.com/marsh1797/BattleshipGame/blob/588fa74ade7880b5f671321b86a00e1d631c7bbb/BattleshipGame_C%23/images/DrawDiscovery().jpg)
This method is responsible for displaying the number of shots, hits and splashes the player has made. Sometimes, it does not display correctly (as stated in functional issues above). 

_**Changes that need to be made: Ensure the number of shots, hits & splashes aligned with what is in the game board**_

### 5. SaveScores() in HighScoreController.vb

![](https://github.com/marsh1797/BattleshipGame/blob/588fa74ade7880b5f671321b86a00e1d631c7bbb/BattleshipGame_C%23/images/SaveScores().jpg)
SaveScores() is responsible for saving the player's highscore and name to highscores.txt. However, they are not stored in the highscores.txt and when the player closes the game and goes back to look at the high score board, their name and score is not there. 

_**Changes that need to be made: Ensure the player's highscore & name keyed in is stored in highscore.txt and displayed even after the player closes the game**_
