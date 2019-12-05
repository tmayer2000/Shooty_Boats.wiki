# Welcome to the Shooty Boat Wiki.

## Navigation
<a name="top"></a> 
1. [Directory Structure](#direct) 
2. [Classes and methods](#classes)
3. [How to extend the game](#extend)

## <a name="direct"></a>Directory Structure
* `src` is a folder containing Python source code.
* `Square.py` Python source code.
* `Play.py` Python source code. Used to run the game. 
* `Game.py` Python source code.
* `Player.py` Python source code.
* `Board.py` Python source code.
* `LICENSE.txt` is a text file containing the game's license.

## <a name="classes"></a>Classes and methods
* The `Board` class contains the data of the current board.
    - register_hit: registers a hit at the coordinate specified
    - put_boat: places a ship at the coordinate specified
    - get_choose: returns the previously used coordinate
    - get_player_board_string: returns string representation of the players game board
    - get_target_board_string: returns string representation of the opponents game board

* The `Square` class represents a single coordinate in a Board object. Contains data relating to a the contents of the coordinate
    - give_boomed: sets the tiles boom value to true
    - get_status: returns the a string representing the statues of the coordinate

* The `Player` class stores data and logic for a player.
    - ask_for_coordinates: asks the player to input a coordinate
    - get_random_coordinates: generate random ship coordinate for CPU
    - place_ship: registers a ship at the specified coordinate
    - place_ship_randomly: registers a ship at a random coordinate for a CPU
    - select_target: asks the player to input the desired coordinate to hit
    - make_move: makes a move for the player at the specified coordinate
    - make_random_move: makes a random move for a CPU

* The `Game` class stores the data and logic for a Shooty Boats game.
    - run_game: used to actually run game
    - run_battle_stage: runs the 2nd stage of the game
    - run_ship_placing_stage: runs the 1st stage of the game
    - is_game_over: checks if the game is over

 


## <a name="extend"></a>How to extend the game

Here are some ways you can extend Shooty Boats.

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
