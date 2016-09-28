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
•	Bin – stores debugged game.
•	Lib – stores the library required to run the game.
•	Resources – stores important resources such as animations, fonts, images and sounds.
o	Animations – stores animation files.
o	Bundles – stores bundled data.
o	Fonts – stores fonts
o	Images – stores images.
o	Panels – stores how resources is placed.
o	Sounds – stores sound.
o	Highscores.txt – stores highscore.
o	Swingame.icns
o	Swingame.ico – game icon.
•	Src – stores program codes.
o	Model
	AIHardPlayer.vb – AI that knows ship location.
	AIMediumPlayer.vb – AI that tries to destroy ship if found.
	AIOption.vb – Controls AI difficulty.
	AIPlayer.vb – Type of player that randomly deploy ships, generate coordinates & shoot at tiles
	AttackResult.vb – Checks whether a shot has been made.
	BattleShipsGame.vb – The main section of the game. Controls turns, players etc.
	Direction.vb – Controls ship orientation
	ISeaGrid.vb – Defines the grid for both players to see and attack.
	Player.vb – Controls both player’s grids, ships etc.
	ResultOfAttack.vb – Returns an attack’s result.
	SeaGrid.vb – Controls where ships are deployed.
	SeaGridAdapter.vb – Lets players change sea grid view.
	Ship.vb – Ship class that holds all of its own details.
	ShipName.vb – Holds the name of ships.
	Tile.vb – Tile class that knows its own location on the grid.
	TileView.vb – Value for a given tile.
o	DeplomentController.vb – Controls play actions during deployment.
o	DiscoveryController.vb – Handles battle phases.
o	EndingGameController.vb – Manages end game interactions.
o	GameController.vb – Manages input.
o	GameLogic.vb – Starts the game.
o	GameResource.vb – Loads resources required.
o	GameState.vb – Controls actions and what players see.
o	HighScoreController.vb – Collects highscores.
o	MenuController.vb – Creates and draws the menus for players.
o	UtilityFunctions.vb – Interations for mouse.
•	Temp – stores temporary data.
•	Build.exe – builds the program.
•	Clean.exe – cleans up program files.
•	Contributors.txt – the text file listing the contributors.
•	Out.txt – outputs compilation success or failure.
•	README.md – the document for users to read up on how to run the program.
•	Run.exe – runs the program.

# Code Standardization #
---
* Naming Conventions
- include an "f" in front of all fields

* Layout Conventions
- Write only one statement per line.
- Write only one declaration per line.
- Braces of methods should not be on the same line as the method itself.
- Indent long continuous lines by one tab.

* Commenting conventions
- Place comments above or below code, but not on the same line.
- Insert one space between the comment delimiter “//” and the comment text itself.
- End comments with periods.


# Possible extension ideas or new features #
---
* Instead of just having text to display current status of the game, we could (if capable) implement a virtual announcer to update players of the current status of the game through speech.

