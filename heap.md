[<< back to table of contents](https://github.com/bare-maximum/wiki/wiki)

## Basics
* a tree in which children are always larger or smaller than parents
* the root node is either the largest or smallest number
* binary heaps can only have up to two children
* no particular relationship other than parent-child, even among siblings
* useful if you need to remove the object with the highest or lowest priority

## Time Complexity
* assuming a binary min-heap
* find-min - constant
* delete-min - logrithmic
* insert - logrithmic
* merge - linear


## Pros
* can create a heapsort that has one of the best in-place sorting
* access to the min or max element in constant time

## Cons
* no particular relationship among siblings
