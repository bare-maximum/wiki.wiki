[<< back to table of contents](https://github.com/bare-maximum/wiki/wiki)

## Basics
* sorting algorithm
* efficient, n*log(n) average time complexity
* if implemented well, can be 3 times faster than mergesort, heapsort
* a comparison sort, sorts items with a less than relationship
* relative order of equal items not necessarily preserved
* divide and conquer
* discovered in 1959

## How is it used?
* divides collection into two halves
* recursively picks a pivot element, 
* switches larger items than the pivot to the right side, smaller items to the left side
* further sub divides these collections
* happens until sub collections are 1 or 0 large