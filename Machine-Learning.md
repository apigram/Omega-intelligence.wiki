# Machine Learning

## GameState objects
Omega uses the GameState abstract class to process game states. There are several functions that can be used with this class for common problem solving algorithms, such as Minimax and A*. These GameState objects are stored in a graph within the overarching Game object.

## Saving game states
Core to Omega's machine learning features is the ability to save game states encountered as part of normal play. This can be done by using the save() function of the GameState class.

## Loading game states
To load game states, use the load() or loadAll() functions of the GameState class.

## Utilising Machine Learning
When previously experienced game states are loaded for a game with finite outcomes, these are compared with the current game state to infer the ideal state. This can be done by calling the Game object's GetWinningStates() function. This function will return a list of winning move stacks based on previously encountered states matching the current game state.