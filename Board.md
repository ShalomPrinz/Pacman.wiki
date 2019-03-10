# Variables
## private
### Creature[][] board
Two dimensional board of creatures.
### int ghostsNumber
Number of ghosts on this board.
### Vector<MovingCreature> movingCreatures
This vector holds all moving creatures on this board.

# Public Methods
## Constructors
### void Board()
Calls Board(String[]) with null string array.
### void Board(String[])
Initializes ghostsNumber variable.
Sets board by string array. For a regular array, every element represents a board line.
If the array is null, board will be set by text file.
## Getters
### Creature[][] get()
Returns a copy of the current board.
### Creature get(Location l)
Returns the creature in the specified Location.
### int getDimensions(char dim)
Returns board lines number for 'X' and columns number for any other char.
### int getGhostNum()
Returns ghosts number on this board.
### MovingCreature[] getMovingCreatures()
Returns an array made from the movingCreatures vector.
## Setters
### void set(Location l, Creature c)
Sets the specified location in the board to the specified creature.
## General
### void limitToSpecificCreatures(Type[] typesAllowed)
Any creature on this board, which its type is not from the given array, will be replaced by Null creature.
### boolean isStaticCreature(Creature c)
Returns false if the given creature can move, and true if not.

# Private Methods
## Setters
### Creature setBoard() throws FileNotFoundException
Sets board by text file.
### Creature[][] setBoardWithStringArray(String[] sts)
Sets board by string array.
## General
### Creature StringToCreature(String st)
Returns the appropriate creature for the given string. "W" = wall, "-" = point, "P" = pacman, "G" = ghost. Any other given string will return (new) Null creature.
### void initialize(Location l, Creature c)
Sets the specified location in the board to the specified creature. If the given creature is moving creature, it will be added to the movingCreatures vector.