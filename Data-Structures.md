Omega contains several different built-in data structures that developers can use to solve problems in an efficient manner.

## Trees
Omega contains a generic `Tree` template class that allows data to be stored as nodes in a n-ary tree. This template class can be specialised or extended to enhance its functionality or constrain it. An example of this is the built-in `BinaryHeap` template class.

### Binary Heap
A `BinaryHeap` object is a special case of a true binary tree that includes automatic node sorting when inserting or removing nodes. This kind of tree allows for O(log n) searches and is used internally as part of Set operations (described below).

When data is added to a binary heap, it will be automatically sifted up to its correct position in the heap. When a node is deleted, the tree will be pruned and will automatically sift nodes down the tree until it is a balanced heap once again.

### Treap
A `Treap` object functions as an unordered binary tree that uses implicit randomly-generated priorities to maintain its order. Order is implicitly maintained whenever a node is added or deleted in a similar fashion to a binary heap.

## Graphs
Omega contains a generic `Graph` class that can be used to represent a group of nodes connected to each other. A connection between nodes can have an optional weight assigned to it. This weight value allows for the graph to undergo standard algorithms such as Dijkstra's algorithm or A*. The result of these algorithms is an array of the node traversal path.

## Sets
Omega contains a `Set` template class that can be used to store an unordered collection of objects. This class has the following operators:
* Addition (+ operator) - Returns a new set with all objects from both sets, including duplicates.
* Union (| operator) - Returns a new set that contains the values in both sets (without duplicates)
* Intersect (& operator) - Returns a new set that contains the values common to both sets only.
* Minus (- operator) - Returns a new set that contains the values in the first set that are not in the second set.
* Equality (== operator) - Returns true if both sets contain the exact same objects (regardless of ordering); otherwise false.

Union, Intersect, Equality and Minus operations employ binary heaps internally to speed up searches during the application of set theory.

### Predicates
Sets can be further expanded to generate subsets by using `SetPredicate` functors. These predicates will create subsets of the parent set where each element satisfies the predicate conditions. These resultant subsets can then have standard set operations (eg. Unions or intersects) applied to them to obtain sets that are the result of several different predicates.

## Grid
Omega contains a `Grid` class that can be used to store a 2D grid of data. This kind of data structure has many different uses eg. representation of a game board or a calculation matrix.

Access to individual elements can be achieved by using the `()` operator, passing in an X and Y parameter. This operator can be used both to set a value and obtain a read-only value.