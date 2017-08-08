[<< back to table of contents](https://github.com/bare-maximum/wiki/wiki)

## Basics
* a tree data structure in which each node can only have up to two children
* the two children are split into left and right, where one is bigger than the parent, and the other smaller
* because it is sorted in this way, it allows for logrithmic searching instead of linear
* in order traversal of tree is very efficient

## Time complexity
* search - best case logrithmic, worst case linear (if each node only had one child)
* insert/delete - best case logrithmic, worst case linear

## Pros
* efficient operations such as search


## Cons
* because it is sorted, insert and delete can cause a need to re-arrange parent/child nodes
