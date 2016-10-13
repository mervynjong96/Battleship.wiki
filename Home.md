# Team & Title Details #
---
Our little team consists of 4 members:
* mervynjong96
* jasonchan03
* professorgene
* sky

Our team is preparing a simple documentation or wiki for a widely known board game titled, Battleships.

# Overview of the Gameplay #
---
Battleship is a game about strategy. It revolves around two players, taking turns to choose a location to nuke. If a ship is occupying that particular location, the nuke will damage its engine. Think of the engine as the ships' health. When a ship takes enough hits, it will spontaneously combust, thus, sending into oblivion, never to sail again. The game continues until one of the players runs out of ships.

![Fools, you are. Aim, you cannot.](wiki/overview.jpg)

Battleships is mostly played on a physical realm (I.E. South Korea versus North Korea), but not all of us are well versed in piloting battleships. Thankfully, the game is available in the form of a board game! There are also PCs, consoles and mobile variants of Battleships as well! We hope to release Battleships to the Virtual Reality Headsets as it is currently lacking in quality games such as Battleship. Nothing feels amazing than firing a torpedo right up another player's oil tanks!

Likewise, Battleships sticks true to its nature, normally having military aesthetics. The styles could be either in 2D or 3D depending on how the game is played out. Sound wise, common bombing and explosion effects are mostly seen and heard. This is why Battleships gives players that nostalgic feeling of World War 1 or 2 whenever they go off.

# Game Screens & Flow #

---
![](wiki/Gamescreen.PNG)

The figure above shows that how player(s) is interacts with the system. Once the program is started, the player(s) is requested to enter his/her name. After the entering of the name, the player is in the Main Menu where player(s) has to choose their option. In the Main menu, the player(s) is able to access to the High Score, read How to Play the Game in the Help page or understand what is this game about and who developed this game in the About section. There will be 2 play style or game mode available for the player(s) to select. For example, player can choose to either play against your friend or a random player or against an artificial intelligence (AI). Although the game is started, player(s) is still allowed to quit anytime through the quit button'. After the game ends, player(s) will transfer immediately to the High Score section which is accessible in the Main Menu. The score of the player(s) is recorded in the High Score section ONLY if the game is finished. To end the program or to quit the game, player(s) has to press the quit button which is the 'q' on the keyboard.

![](wiki/Gameplay.png)

Figure above shows a simple Battleship program. Although it is a simple Battleship user interface, but it has the same rules and concept as the actual one. Other than that, the figure shows that the player is playing against a computer which is an AI which is one of the game mode included.

# User Interface #

The user interface for the battleship game consists of two 10x10 board where player(s) can position their ships. The UI also includes 5 ships for player to choose. The amount of health each ship is displayed and the damage each ship take is shown as well. Confirmed hits on ship will change the color of the block that was hit. Everytime a ship is destroyed, the top right corner will show an announcer stating which ship was just sunked. 

# Gameplay #
---
Battleship game only require 2 players. Before the game starts, there is preparation stage whereby the players are required to put their own battleships in the map. In addition, players cannot see each other's planning on assigning places to their battleships on the map. However each battleships are different in its size in which that some battleships consume 4 units space and some take 3 or less units space.

Game starts when both player are ready. In addition, players can only view their own battleships on the map during gameplay session. Along the gameplay session, only one player can take control of the game, the other one can only be spectator to view the latest gameplay result made by other player. The battlefield control will be passed back to the player when another player failed to keep track on destroying the player's battleships. However, the player can still have the control at later turn when the player successfully locate another player battleship, which is, destroyed an unit space of one of the battleship until the player failed to locate the battleship unit. Moreover, the unit space on a player's map cannot be shoot again by another player once it was shoot.

Game ends when one of the player was first lost all of his/her battleships that had been destroyed by another player.

# Assets #
---
The game may include the following assets:
* Sound effect when hitting battleship during gameplay
* Background image for the game

# List of Functional Issues #
---
*	Cursor does not match the ship placement on the grid.
*	The right arrow button and up arrow button does not work properly.
*	Ships are always placed horizontally.
*	Ships cannot be turned vertically.
*	High scores menu can be put more than three letters or numbers.
*	Difficulty settings does not work properly.

# List of Files #
---
*	Bin – stores debugged game.
*	Lib – stores the library required to run the game.
*	Resources – stores important resources such as animations, fonts, images and sounds.
*	Animations – stores animation files.
*	Bundles – stores bundled data.
*	Fonts – stores fonts
*	Images – stores images.
*	Panels – stores how resources is placed.
*	Sounds – stores sound.
*	Highscores.txt – stores highscore.
*	Swingame.icns
*	Swingame.ico – game icon.
*	Src – stores program codes.
*	Model
*	AIHardPlayer.vb – AI that knows ship location.
*	AIMediumPlayer.vb – AI that tries to destroy ship if found.
*	AIOption.vb – Controls AI difficulty.
*	AIPlayer.vb – Type of player that randomly deploy ships, generate coordinates & shoot at tiles
*	AttackResult.vb – Checks whether a shot has been made.
*	BattleShipsGame.vb – The main section of the game. Controls turns, players etc.
*	Direction.vb – Controls ship orientation
*	ISeaGrid.vb – Defines the grid for both players to see and attack.
*	Player.vb – Controls both player’s grids, ships etc.
*	ResultOfAttack.vb – Returns an attack’s result.
*	SeaGrid.vb – Controls where ships are deployed.
*	SeaGridAdapter.vb – Lets players change sea grid view.
*	Ship.vb – Ship class that holds all of its own details.
*	ShipName.vb – Holds the name of ships.
*	Tile.vb – Tile class that knows its own location on the grid.
*	TileView.vb – Value for a given tile.
*	DeplomentController.vb – Controls play actions during deployment.
*	DiscoveryController.vb – Handles battle phases.
*	EndingGameController.vb – Manages end game interactions.
*	GameController.vb – Manages input.
*	GameLogic.vb – Starts the game.
*	GameResource.vb – Loads resources required.
*	GameState.vb – Controls actions and what players see.
*	HighScoreController.vb – Collects highscores.
*	MenuController.vb – Creates and draws the menus for players.
*	UtilityFunctions.vb – Interations for mouse.
*	Temp – stores temporary data.
*	Build.exe – builds the program.
*	Clean.exe – cleans up program files.
*	Contributors.txt – the text file listing the contributors.
*	Out.txt – outputs compilation success or failure.
*	README.md – the document for users to read up on how to run the program.
*	Run.exe – runs the program.

# Code Standardization #
---
## Naming Conventions
*  include an "f" in front of all fields

## Layout Conventions
*  Write only one statement per line.
*  Write only one declaration per line.
*  Braces of methods should not be on the same line as the method itself.
*  Indent long continuous lines by one tab.

##  Commenting conventions
* Place comments above or below code, but not on the same line.
* Insert one space between the comment delimiter “//” and the comment text itself.
* End comments with periods.

# Files (code or resources) which is not being used or not needed #
---
*	Select Case button
*	            Case SETUP_MENU_EASY_BUTTON
*	                SetDifficulty(AIOption.Hard)
*	            Case SETUP_MENU_MEDIUM_BUTTON
*	                SetDifficulty(AIOption.Hard)
*	            Case SETUP_MENU_HARD_BUTTON
*	                SetDifficulty(AIOption.Hard)
*       End Select (PerformSetupMenuAction in MenuController)
*	'SwinGame.FillRectangle(Color.White, btnLeft, btnTop, BUTTON_WIDTH, BUTTON_HEIGHT)  (DrawButtons in MenuController)
*	'If small Then fillColor = _SMALL_SHIP Else fillColor = _LARGE_SHIP
*	'SwinGame.DrawText("Paused", Color.White, GameFont("ArialLarge"), 50, 50) (DrawGameMenu in MenuController)
*	'SwinGame.DrawText("Main Menu", Color.White, GameFont("ArialLarge"), 50, 50) (DrawMainMenu in MenuController)
*	'SwinGame.FillRectangle(Color.LightBlue, SHIPS_LEFT, SHIPS_TOP + i * SHIPS_HEIGHT, SHIPS_WIDTH, SHIPS_HEIGHT) (DrawDeployment in DeploymentController)
*	'Else
*	'SwinGame.FillRectangle(Color.Gray, SHIPS_LEFT, SHIPS_TOP + i * SHIPS_HEIGHT, SHIPS_WIDTH, SHIPS_HEIGHT) (DrawDeployment in DeploymentController)
*	'SwinGame.DrawRectangle(Color.Black, SHIPS_LEFT, SHIPS_TOP + i * SHIPS_HEIGHT, SHIPS_WIDTH, SHIPS_HEIGHT) (DrawDeployment in DeploymentController)
*	'SwinGame.DrawText(sn.ToString(), Color.Black, GameFont("Courier"), SHIPS_LEFT + TEXT_OFFSET, SHIPS_TOP + i * SHIPS_HEIGHT) (DrawDeployment in DeploymentController)
*	'SwinGame.FillRectangle(Color.LightBlue, PLAY_BUTTON_LEFT, PLAY_BUTTON_TOP, PLAY_BUTTON_WIDTH, PLAY_BUTTON_HEIGHT) (DrawDeployment in DeploymentController)
*	'SwinGame.DrawText("PLAY", Color.Black, GameFont("Courier"), PLAY_BUTTON_LEFT + TEXT_OFFSET, PLAY_BUTTON_TOP) (DrawDeployment in DeploymentController)
*	'RemoveHandler _human.PlayerGrid.Changed, AddressOf GridChanged (EndGame in GameController)
*	'AddHandler _human.PlayerGrid.Changed, AddressOf GridChanged (StartGame in GameController)
* 'SwinGame.FillRectangle(Color.Blue, left, top, width, height) (DrawCustomField in Utility Functions)
*	'SwinGame.DrawText("Paused", Color.White, GameFont("ArialLarge"), 50, 50) (DrawSettings in MenuController)
*	'SwinGame.DrawText("U/D", Color.Gray, GameFont("Menu"), UP_DOWN_BUTTON_LEFT, TOP_BUTTONS_TOP) (DrawDeployment in DeploymentController)
*	'SwinGame.DrawText("L/R", Color.White, GameFont("Menu"), LEFT_RIGHT_BUTTON_LEFT, TOP_BUTTONS_TOP) (DrawDeployment in DeploymentController)

#Bugs found in the program #
---
*	On the deploying phase, the ship position is always 2 grid below the grid selected by the mouse.
*	Once the last ship is selected in order to deploy during the deploying phase, the play button is failed to function.
*	The player can only rotate the ship once which the default is align vertically.
*	If the input for the player’s name in the high score section is more than four, the input field shows only the 2 characters.
*       Game crashes when one of the player's battleship is destroyed by AI, the game crashes


# Code Documentations #
---
The whole code of the following file listed below has been documented well:
* HighScoreController
* MenuController
* AIHardPlayer
* AIMediumPlayer
* AIPlayer
* AIOption
* AttackResult
* BattleShipsGame
* SeaGrid
* SeaGridAdapter
* Tile
* DiscoveryController
* EndingGameController
* DeploymentController
* GameLogic
* GameState
* Direction
* ISeaGrid
* ResultOfAttack
* ShipName
* TileView
* GameResources

There are some code of method do not implement documentation in the following files:
* GameController – PlayHitSequence, PlayMissSequence
* GameResources - LoadFonts, LoadImages, LoadSound, LoadMusic, ShowLoadingaScreen, PlaySwinGameIntro, ShowMessage, EndLoadingScreen, NewFont, NewImage, NewTransparentColorImage, NewTransparentColourImage, NewSound, NewMusic, FreeFonts, FreeImages, FreeSounds, FreeMusic, FreeResources
* UtilityFunctions – AddExplosion, AddSplash, AddAnimation, UpdateAnimations, DrawAnimations, DrawAnimationSequence
* Player – Score, RandomizeDeployment,Player
* Ship – Column, Direction, Ship, IsDestroyed, Hit

There are also some code statement have been commented out in the following file:
* DeploymentController – DrawDeployment

After converting the VB code to C# code, there is some comments added and applied on codes by the conversion tool itself on certain code while the remaining documentation and comments are remained unchanged that originated from VB code. In order to fix the missing code documentation, an understanding the functionality of the code is required.

The following code file are affected by the conversion tool on commenting the coding:
* GameController – Commenting on Select Case statement
* GameResources – Commenting on variable declaration in ‘foreach’ loops
* HighScoreController – Commenting on variable declaration in looping and placed outside the loop
* MenuController – Commenting on extracting array length and store it in a variable and set it as end condition for a looping
* ISeaGrid – Commenting on unsupportable parameterized properties
* SeaGrid – Commenting on unsupportable parameterized properties
* SeaGridAdapter – Commenting on unsupportable parameterized properties
* UtilityFunction – Commenting on Select Case statement, create initial value for a variable outside the loop

After investigating the documentation and comment made by conversion tool, they could be reference on alternating the coding and remove once completed changing the code properly.

# Possible extension ideas or new features #
---
* We could add a feature where we would allow the player to be able to enter their own name and be able to show on   the high score page.
* Instead of just having text to display current status of the game, we could (if capable) implement a virtual announcer to update players of the current status of the game through speech.
*	Make menu more visible.
*	Implement a back button.