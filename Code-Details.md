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
 * 
 * Similar to AIHardPlayer, but the AI is less smart, most code are generally the same.

* AIOption
 * Code here is a enumeration giving the player the option to choose AI difficulty
 * 3 options available: Easy, Medium, Hard

* AIPlayer
 * AIPlayer is the parent class which collects most data used for AIHard and AIMedium.
 * Row, Column = Location is stored

* AttackResult
 * Test

* BattleShipsGame
 * Test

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
 * Test

* ResultOfAttack
 * Code here is a enumeration that is returns result of an attack.
 * There are 5 states: Hit, Miss, Destroyed, ShotAlready, GameOver.
 * Hit = Player Hit something, 
 * Miss = Player Missed,
 * Destroyed = Player destroyed a ship,
 * ShotAlready = Location was shot already,
 * GameOver = The player killed all the opponents ship.

* SeaGrid
 * Test

* SeaGridAdapter
 * Test

* Ship
 * Test

* ShipName
 * Code here is a enumeration that names all the ships in the game. Returns a value set to label the used ship.
 * There are 6 types: None, Tug, Submarine, Destroyer, Battleship, AircraftCarrier.

* Tile
 * Test

* TileView
 * Code here is a enumeration that is visable for the Tile.
 * There are 4 states: Sea, Miss, Ship, Hit
 * Sea = The viewer can view the sea but not the ship location
 * Miss = The viewer know if the site was attacked but missed
 * Ship = The viewer can view the ship on the tile
 * Hit = The viewer knows if the site was attacked and hit a target.

***

# Unused Code