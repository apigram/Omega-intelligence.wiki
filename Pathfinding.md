# Pathfinding

The Omega library contains useful procedures for pathfinding algorithms such as A* and Dijkstra's algorithm. Either of these two options can be used by invoking `Game.ShortestPath(GameState*, PathMethod)`, where `GameState*` is a pointer to the initial game state and `PathMethod` is one of:
* DIJKSTRA
* ASTAR

NOTE: The initial GameState object should not have a cost value.

This function will return an array of indexes showing the chosen path. If the A* method is used, the A* heuristic will be calculated for each game state using Manhattan distance.

## Future Improvements
* The ability to select the heuristic calculation method for A* pathfinding (ie. Manhattan, Diagonal or Euclidean distance).