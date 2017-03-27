**Battleship directory**

Bin – The folder all the file need to create the game is placed when compiled

build.sh – The executable file which is ran to compile the game

clean.sh – The executable file to clean resources used by the game ???

contributors.txt - 

lib – Contain the library of SwinGame

README.md - 

Resources – Contain all the resources used by the game(some of the resource may not be used)

run.sh – The executable file to execute the game(play)

src – Contain all the source code to create the Battleship game

tmp – Empty folder now but may contain temporary files later

**Resources directory**

Animations – Folder containing the startup animation of Swingame

Bundles – Folder containing text files that specifies which item is load for animation and for file dialog window

Fonts -  Folder containing several fonts that can be loaded in the game (arial, couriel, ffaccess, maven_pro_regular)

highscores.txt – Text file containing the high score of the players

images – Folder containing images that may be used by the game and file dialog user interface image 

panels – Folder containing Text file that specifies the characteristics of the user interface of file dialog

sounds – Folder containing Sound file that is used by the game

* error.wav
* hit.wav – sound when player hit the opponent ship
* horrordrone.mp3
* lose.wav – sound played when player loses
* sink.wav – sound that represent ship sinking
* SwinGameStart.ogg – sound for SwinGame animation
* SwinGameStart.wav – sound for SwinGame animation
* watershot.wav
* winner.wav – sound played when player wins

SwinGame.icns – File to load the icon when the game is loaded

SwinGame.ico – Icon file of Swin Game when game is loaded

**Src directory**

DeploymentController.vb – handles the player input to change player state

DiscoveryController.vb – handles input to launch battle

EndingGameController.vb – handles input at the end of the game and provide an end screen to show win/lose

GameController.vb – manages all the input of player and display the game state

GameLogic.vb – Contains the loop that create interaction on screen between user and game
 
GameResources.vb – Load all the resources needed for the game 

GameState.vb – Contain enumerations of state of the game

HighScoreController.vb – Display score and saving high score to text file

MenuController.vb – handles interaction between the user and menu user interface

UtilityFunctions.vb – contain utility method for drawing items and interacting with the mouse

**Model directory**

AIHardPlayer.vb – Contain Artificial Interlligent code to represent Hard difficulty

AIMediumPlayer.vb – Contain Artificial Interlligent code to represent Medium difficulty

AIOption.vb – Contain enumeration of difficulty for the player to choose (Easy, Medium, Hard)

AIPlayer.vb - Contain Artificial Interlligent code to represent Easy(Normal) difficulty

AttackResult.vb – Provide the result of the attack launched by players

BattleShipsGame.vb – Initiate the two players fllet of ships, allows player to shoot and swap turn and lastly determine if a player has lost

Direction.vb – Contain enumeration of the orientation of the ships (vertically or horizontally)

ISeaGrid.vb – display a read-only grid of  the opponent fleet of ships and the player’s shots

Player.vb - ???

ResultOfAttack.vb – Contain enumeration of the result of an attack(Hit, Miss, Destroyed, ShotAlready, GameOver)

SeaGrid.vb – display the grid of player’s ships deployed

SeaGridAdapter.vb - 

Ship.vb – Contains all the state of the ships(information about the ship)

ShipName.vb – Contain enumeration of the ship’s name and their size

Tile.vb – Contain state of location of a grid

TileView.vb – Contain enumeration of a tile’s location(Sea, Miss, Ship, Hit)
