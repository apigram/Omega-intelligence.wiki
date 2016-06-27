# Game State Data
When a `GameState` object is created, it is passed a `std::dictionary<GameData*>` value. The `GameData` abstract type allows Game States to store different kinds of situational data such as decision trees, node graphs, binary heaps, game boards, word or number sets, etc.

NOTE: The GameData objects in the dictionary parameter must be heap-allocated pointers (ie. Allocated using `new`); otherwise they will go out of scope. The GameState class will ensure that they are properly deallocated when the object is destroyed.

# Predefined Data Objects

The following pre-defined data classes are available:
* `Tree` - Represents a tree object. These can be used for decision-making processes and also to represent a list of decisions already made.
    * `BinaryHeap` - Represents a Binary Heap (ie. a tree whose parent nodes have no more than 2 child nodes and is ordered accordingly). These are useful for sorting number and allowing speedy search.
    * `Treap` - Represents a random-order binary tree. These are useful for fast searching.
* `Graph` - Represents an abstract node graph. A graph contains a collection of `Node` objects with links between them; each link supporting a weight value. Pathfinding operates using a graph.
* `Grid` - Represents a 2D grid. Useful for storing a human-readable maze or for representing a game board.
* `Set` - Represents an unordered collection of objects. Useful for pattern matching or lingual processing.

# Defining your own GameData Class

A new GameData class can be created either through subclassing the GameData class directly, or by subclassing one of the pre-defined GameData classes.

The following virtual functions must be implemented:
* `void* GetData()`
* `void SetData(void* data)`

If you are subclassing a pre-defined data class, you must ensure its constructor is invoked as part of your subclass' constructor. Likewise, the destructor should also be invoked in this manner.

# Obtaining GameData objects from a GameState

Obtaining the data within a GameState is very simple. All that you need to do is reference the data as you would an array by using subscripts ([]); however the value in the subscript should be the string value of the key the data was bound to.
This subscript operator can also be used to add data to the game data list.