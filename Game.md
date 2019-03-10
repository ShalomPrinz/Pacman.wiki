# Variables
## Public
### boolean gameOn
If true, game is active, which means that pacman is alive. othewise, he is dead.
### static final Direction defaultDirection
Represents the default initial direction for all creatures in the game. Its value = Direction.LEFT.
## Private
### Board topBoard
This Board contains all the moving creatures in the game, and Null creatures for static Creatures.
### Board botBoard
This Board contains all the static creatures in the game, and Null creatures for eaten points / moving creatures / empty spot.
### int score
Holds the game score.

# Public Methods
## Constructors
### Game()
Calls Game(final String[] b) with null string array.
### Game(final String[] b)
Initializes gameOn variable, and both boards - top and bottom, and limits them to the appropriate creatures.
## Getters
### int getScore()
Returns current game score.
### Location getNextLocation(Location movingCreatureLocation, Direction d)
Returns the next location of the given moving creature, for the given direction.
### Creature getCreatureAt(Location l)
Returns the creature in the given location. Although there are two boards in each game, the boards never contradict each other. There is only one appropriate creature for each location.
## Setters
### void setScore(int score)
Sets the game score to the given score.
### void set(MovingCreature mC)
Moves the given moving creature from it's location to where it should go next.
## General
### void stopGame()
Stops the game - sets gameOn value to false.
### void move(MovingCreature[] moveUs)
Moves the given array of the moving creature, simply by calling each one of them to move itself.

# Private Methods
## Setters
### int setDimensionOutOfBoard(int location, int dimension)
Helps moving creatures to move all other the board, and get out of it to the other side if there are no walls in the way.
## General
### Location changeLocationByDirection(int x, int y, Direction d)
Returns the next location, according to the given direction.

# Enums
## Direction
Represents all possible moving directions in the game. values: RIGHT, LEFT, UP, DOWN.