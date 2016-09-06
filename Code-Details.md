# src Folder

* Test
 * Test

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