# src Folder

* Test
 * Test

***
#src/Model Folder
Some

* AIHardPlayer
 * Test

* AllMediumPlayer
 * Test

* AIOption
 * Code here is a enumeration giving the player the option to choose AI difficulty
 * 3 options available: Easy, Medium, Hard

* AIPlayer
 * Test

* AttackResult
 * Test

* BattleShipsGame
 * Test

* Direction
 * Code here is a enumeration that gives the direction the ship is allowed to be oriented.
 * There are 2 options: Left to Right, Up to Down.

* ISeaGrid
 * Test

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