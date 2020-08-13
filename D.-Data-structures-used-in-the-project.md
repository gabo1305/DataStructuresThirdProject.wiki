# Trees

### What is a tree?
Trees are data structures used for locating specific keys from within a set. In order for a tree to function as a search tree, the key for each node must be greater than any keys in subtrees on the right.
A tree consists of nodes connected by edges. Nodes are represented as circles and the edges as lines connecting the circles.
A tree is one of the fundamental data storage structures used in programming. It combines the advantages of an ordered array and a linked list.

![](https://yourbasic.org/algorithms/tree.png)

## Binary tree
A Binary Search Tree is a node-based data structure where each node contains a key and two subtrees, the left and right. For all nodes, the left subtree's key must be less than the node's key, and the right subtree's key must be greater than the node's key. These subtrees must all qualify as binary search trees.

## Splay tree
A splay tree is a **self-balancing binary search tree** with the additional property that recently accessed elements are quick to access again. It performs basic operations such as insertion, look-up, and removal in O(log n) amortized time. For many sequences of non-random operations, splay trees perform better than other search trees, even when the specific pattern of the sequence is unknown.

## AVL tree
An AVL tree is a **self-balancing binary search tree**. In an AVL tree, the heights of the two-child subtrees of any node differ by at most one; if at any time they differ by more than one, rebalancing is done to restore this property. Lookup, insertion, and deletion all take O(log n) time in both the average and worst cases. Insertions and deletions may require the tree to be rebalanced by one or more tree rotations.


## Linked Lists
Linked lists are data structures where each element (node) is a separate object and no necessarily adjacent in memory. The linked lists used in "Datos party" contain T type objects, that way these were generics. These nodes contain a data field reference to another node. This is how the nodes are linked. 

### Double Linked Lists
Most of the lists used were double linked lists, these are a variation of linked lists where each node has two references to other nodes instead of one.
The first is a link to the next node, like a simple list. The second
is the previous node. That way it's possible to move back and forward through the list.

These double linked lists were the pillars of this project, they were used in almost every situation in which storing information was necessary.

![](https://prepinsta.com/wp-content/uploads/elementor/thumbs/Introduction-to-Circular-Linked-Lists-onkiack0i5jb0qkns9ufgdrxhqpop7vkj5d6l630n4.png)

### Circular Lists
A circular list is a list in which every node has a successor and
the “last” element is succeeded by the “first” element.

A circular list is implemented in the board's logic to travel across every square in a loop.

***

## Matrix
A matrix can be thought of as a two-dimensional array or an array of arrays.

The matrix was implemented in minigames as tilemaps.

![](https://i.pinimg.com/originals/d1/bc/c3/d1bcc31daa4d09ca488af753b2c32dd8.jpg)

***

## Stack
A stack is an abstract data type that serves as a collection of elements, with two principal operations: pop and push. **Pop** which removes the element on the top of the stack, **push** add a new element on the top of the stack. Additionally, a **peek** operation may give access to the top without modifying the stack.

![](https://cdn.iconscout.com/icon/free/png-256/stack-overflow-2-569317.png)

## Graph

A graph is a pictorial representation of a set of objects where some pairs of objects are connected by links. The interconnected objects are represented by points termed as vertices, and the links that connect the vertices are called edges.
Formally, a graph is a pair of sets (V, E), where V is the set of vertices and E is the set of edges, connecting the pairs of vertices. 
![](https://revistadigital.inesem.es/informatica-y-tics/files/2017/03/Sin-t%C3%ADtulo-1.png)