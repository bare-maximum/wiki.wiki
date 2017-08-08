[<< back to table of contents](https://github.com/bare-maximum/wiki/wiki)

## Basics
* linked list of data
* linear order not given by physical location in memory, (unlike arrays)
* Can be singly linked (each contains a reference to the next node in the list)
* 1-->2-->3-->null
* or double linked (each contains a reference to the next and to the one preceding a node in the list)
* null<--1--><--2--><--3-->null
* can contain a head and tail value that point to the first and last values


## time complexity
* insert to the end - constant, in the middle - linear
* delete - linear
* search - linear
  
## Pros
* easy to implement
* backtracking possible in doubly linked list
* items can be added/removed from middle

## Cons
* use more storage than arrays because of their references 
* nodes aren't necessarily stored next to eachother, increasing time to get individual nodes
* can't reverse traverse in singly linked list
