[<< back to table of contents](https://github.com/bare-maximum/wiki/wiki)

## Basics
* sorting algorithm
* builds sorted array one item at a time
* inefficient for large collections
* simple to implement
* efficient for small collections
* does not change relative position of elements with equal values
* only needs constant amount of additional memory
* quadradic time complexity - worst case, and average, linear best case, rare


## How is it used?
* iterates over collection, and puts it into it's own sorted list, inserting it wherever it belongs
* quadradic because it iterates over original collection, and potentially has to go through entire new collection to see where it needs to be inserted