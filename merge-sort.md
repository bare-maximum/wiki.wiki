[<< back to table of contents](https://github.com/bare-maximum/wiki/wiki)

## Basics
* sorting algorithm
* not too bad time complexity, n*log(n)
* divide and conquer algorithm invented in 1945


## How is it used?
* divides collection into sublists, each containing one element
* repeadedly merges these sublists into sorted lists, until theres only one left
* top down implementation - recursively splits the list at first until to size of one, then merges
* bottom up implementation - treats collection as an array of sublists of size one to begin with, 