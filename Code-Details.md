# src Folder

* Deploymentcontroller.vb- It controls the player actions during the deployment phase. The height, size and width of the ships are specified. Used to take commands from the player’s keyboard. Also makes the whole square matrix of the game.
* Discoverycontroller.vb - It attacks the position of the mouse which is over the square. This program also has code which helps to switch the turn of attacking between player and computer.
* EndingGamecontroller.vb – It manages the interaction after the end of the game. For example showing text “winner” or “You Lose” with sound as well. If the player wins, it prompts for the player name (three letter). It then passes the name with the score to the scoreboard.
* Gamecontroller.vb – It is responsible for controlling the game. If the player exits the main menu the game is over. It manages user input and current state of the game. It is responsible for starting the game and allows the player to set the difficulty level. It returns the current state of the game i.e. which screen is currently being used. User can start a new game, view settings, high scores. It stops the old game when it is finished and creates a new game.
* Gamelogic.vb – It opens a new graphics window. It loads resources (images, music etc.) and handles if the game is quitted. It frees resources and closes audio at the end of the program or the application is executed.
* Gameresources.vb- it loads the background, fonts, the ships (i.e. all the images) including animation such as error, hit, sink, siren, miss, winner, loose. It loads the background music as well.
* Gamestate.vb- it controls the action and view displayed to the player. For ex player is viewing the main screen, player is viewing the play screen.
* Highscorecontroller.vb- It controls displaying and controlling high score data. Allows the scores to be compared to facilitate sorting. It loads the score from the high score text file. It saves the scores back to high score text files. Once the program is executes the user saves scores are erased.
* Menucontrolller.vb- It handles the drawing and user interaction. So the game controller calls the menu controller.
* Utilityfunctions.vb- it includes number of utility methods like it determines if the mouse is in the given rectangle.






***
#src/Model Folder


* AIHardPlayer
 * One of the types of player options, and turns up the difficulty
 * In this mode the AI knows the direction of the shop when it hits a target.
 * It will try to destroy the ship around it once its known by the AI.
 * Target class = Target allows AI the know some information like the source of a shot target (size of ship).
 * AIStates = AI searching for the ship, or attacking.
 * Coordinates = AI knowing generating/remembering the coordinates, targets coordinates if hit.

* AllMediumPlayer
 * Similar to AIHardPlayer, but the AI is less smart, most code are generally the same.

* AIOption
 * Code here is a enumeration giving the player the option to choose AI difficulty
 * 3 options available: Easy, Medium, Hard

* AIPlayer
 * AIPlayer is the parent class which collects most data used for AIHard and AIMedium.
 * Row, Column = Location is stored
 * Processes shots

* AttackResult
 * Gives the result after a shot has been made.
 * Receives the locations, shot, ship values.

* BattleShipsGame
 * This code controls a big part of the game, it adds 2 players and makes sure all ships are deployed before starting.
 * It allows players to shoot, swap turns, and check if player ships are destroyed.
 * AddDeployedPlayer = Adds both players.
 * AttackResult = Checks attack and swaps turn to next player.

* Direction
 * Code here is a enumeration that gives the direction the ship is allowed to be oriented.
 * There are 2 options: Left to Right, Up to Down.

* ISeaGrid
 * Code here gives the interface for the basic grid of the game.
 * Width and Height = values are taken to set up the grid.
 * EventHandler = gives access to the rows and checks for any changes.
 * TileView Item = values are taken to indicate if any tiles are shot during game.
 * AttackResult = tells us when a certain row/column is hit.

* Player
 * While the player has its own grid _PlayerGrid, this checks all player related moves.
 * Misses = checks if an attack missed.
 * SeaGrid = Checks ship locations.
 * Other code include, attacking, ships status(destroyed), enemy shots.

* ResultOfAttack
 * Code here is a enumeration that is returns result of an attack.
 * There are 5 states: Hit, Miss, Destroyed, ShotAlready, GameOver.
 * Hit = Player Hit something, 
 * Miss = Player Missed,
 * Destroyed = Player destroyed a ship,
 * ShotAlready = Location was shot already,
 * GameOver = The player killed all the opponents ship.

* SeaGrid
 * A grid where ships are deployed, this code is only used for ISeaGrid via SeaGridAdapter.
 * Checks deployment validity, number of hit locations, destroyed ships, ship locations.
 * HitTiles = Locations due to attack results.

* SeaGridAdapter
 * This allows for change in the sea grid. When a ship is present it changes the status of the tile.
 * If a ship is deployed and is valid, the sea grid remembers its location and marks sea to ship.

* Ship
 * All the ship details, such as name, size, hits taken, deployed, destroyed.
 * Direction = If the ship is deployed UpDown or LeftRight.
 * Size = Size of the ship, if its a submarine, Carrier etc.
 * Hits = Number of hits before destroyed, used with Size.

* ShipName
 * Code here is a enumeration that names all the ships in the game. Returns a value set to label the used ship.
 * There are 6 types: None, Tug, Submarine, Destroyer, Battleship, AircraftCarrier.

* Tile
 * Tile knows the location on the grid, if there is a ship, or if a tile is shot.

* TileView
 * Code here is a enumeration that is visable for the Tile.
 * There are 4 states: Sea, Miss, Ship, Hit
 * Sea = The viewer can view the sea but not the ship location
 * Miss = The viewer know if the site was attacked but missed
 * Ship = The viewer can view the ship on the tile
 * Hit = The viewer knows if the site was attacked and hit a target.

***

# Unused Code