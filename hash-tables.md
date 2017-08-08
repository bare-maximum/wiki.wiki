[<< back to table of contents](https://github.com/bare-maximum/wiki/wiki)

## Basics
* structure that maps keys to values
* a key goes into a hashing algorithm, and a bucket position comes out
* hashses store information in buckets in an array
* once bucket location is found, the key value pair is stored as a tuple in this bucket
* there can be collisions, more than one key will have the same position, in which case the bucket will need to be an array of tuples
* when the number of key value pairs gets too large, the number of buckets must be increased to avoid collisions
* when that happens all key value pairs must be re-hashed, getting new positions
* same for if the hash table removes too many key value pairs, to save memory
* 

## Time complexity
* insert - best case -constant, worst linear
* delete - best case - constant, worst linear
* search - best case - constant, worst linear
* resize - linear

## Pros
* in many situations, they are more efficient than search trees, or other table look ups

## Cons
* resizing is an intensive process, as all key value pairs must be taken out and put back into the hash table
