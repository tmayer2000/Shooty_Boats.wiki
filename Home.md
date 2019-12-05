# Welcome to the Shooty Boat Wiki.

## Navigation
<a name="top"></a> 
1. [Directory Structure](#direct) 
2. [Classes and methods](#classes)
3. [How to extend the game](#extend)

## <a name="direct"></a>Directory Structure
* `src` is a folder containing Python source code.
* `Square.py` contains Python source code.
* `Ship.py` contains Python source code.
* `Play.py` contains Python source code. 
* `Game.py` contains Python source code.
* `Player.py` contains Python source code.
* `Board.py` contains Python source code.
* `LICENSE.txt` is a text file containing the game's license.

## <a name="classes"></a>Classes and methods
* The `Board` class contains the data of the current board.
    - register_hit: registers a hit at the coordinate specified
    - put_boat: places a ship at the coordinate specified
    - get_choose: returns the previously used coordinate

* The `Square` class represents a single coordinate in a Board object.
    - give_boomed: sets the tiles boom value to true
    - get_status: returns the a string representing the statues of the coordinate

* The `Ships` class represents a single ship.
    - hit: records a hit for the ship at coordinate specifed

* The `Player` class stores data and logic for a player.
    - run: uses an object (clock) to help track time and control the game's frame rate
    - restart_flipsies: restarts Flipsies and displays a new, unfilled board

## <a name="extend"></a>How to extend the game

These are four ways that anyone can extend Flipsies. However, there are many more possibilities if given enough time. 

**Option 1: Fully Implement Human vs Human**
- Make player abstract and seperate the cpu and human players 

**Option 2: Change the Difficulty of CPU**
- You can design a better algorithm for the CPU to guess where the player's ships are, with variable difficulty

**Option 3: Add Special Attack types**
- Add special attack types that can hit multipe coordinates at once in interesting ways.
- Check out the offical Battleship app. 

**Option 4: Add a GUI**
- Add a GUI so the game is no longer just text-based
- to get started go to [link]https://www.pygame.org/wiki/GettingStarted.
