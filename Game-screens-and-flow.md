The following example screenshots illustrate how a Battleship-like game can be designed.

# Main Menu
![Main menu screen](https://raw.githubusercontent.com/wiki/weicong-me/Battleship/images/screenshots/01.png)

As shown on the above screenshot, a software implementation of Battleship should offer the ability to play the game in both a multiplayer mode (as in the original board game) and a singleplayer mode (since writing an AI for Battleship should not be too difficult).

# Placing ships
At the start of the game, both players' grids will be empty. Both players need to place their ships somewhere on their own grid. Neither player will be able to see the ships placed on their opponent's grid. See below for before-and-after screenshots of ship placement:

![Before placing ships](https://raw.githubusercontent.com/wiki/weicong-me/Battleship/images/screenshots/02.png)
![After placing ships](https://raw.githubusercontent.com/wiki/weicong-me/Battleship/images/screenshots/03.png)

# Taking turns
After placing their ships, players take turns firing at tiles on their opponent's grid, trying to hit their opponent's ships.

If a player attacks a tile containing one of their opponent's ships, then the player will see a "hit" marker on their opponent's grid, as in the following screenshot (notice the explosion-like image on the Computer's grid):

!["Hit" marker](https://raw.githubusercontent.com/wiki/weicong-me/Battleship/images/screenshots/04.png)

If a player's attack lands in an empty tile, then that player will see a "miss" marker on their opponent's grid, as in the following screenshot (notice the splash-like image on the Computer's grid):

!["Miss" marker](https://raw.githubusercontent.com/wiki/weicong-me/Battleship/images/screenshots/06.png)

Once a player has hit each tile occupied by a particular opposing ship, they are notified that the opposing ship has been sunk, and the class of this ship is revealed, as in the following screenshot:

![3-tile ship has been sunk](https://raw.githubusercontent.com/wiki/weicong-me/Battleship/images/screenshots/07.png)

# Winning and losing
The winner of the game is whoever manages to sink all of their opponent's ships first. The following screenshots show the Computer firing the winning shot:

![The computer is about to fire the winning shot](https://raw.githubusercontent.com/wiki/weicong-me/Battleship/images/screenshots/23.png)
![The computer has won the game](https://raw.githubusercontent.com/wiki/weicong-me/Battleship/images/screenshots/24.png)

# Credits
These screenshots are of KNavalBattle, a Battleship-like game licensed under the GNU General Public License Version 2. See the [project's website](http://games.kde.org/kbattleship) for more information.