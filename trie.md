[<< back to table of contents](https://github.com/bare-maximum/wiki/wiki)

## Basics
* also known as prefix
* stores data in steps (nodes) in a tree
* each depth level adds a letter
* root node is null, has no letter
* in a tri that has the words apple ant and tree the first depth would have an a node and a t node
* the second depth would have ap, an, and tr
* the third would have app, ant, and tre, 
* etc
* to add a word to a trie you'd go down the nodes assuming the next letter exists, or if not, you'd make it at whatever level
* the end of a word has a flag or number associated with it, so the words ten and tennet could exist in the same trie


## Pros
* Look up to see if a word exists in thousands that exist only takes as many operations as there are letters in the word, if having to look up against a dictionary instead you'd have to check against ever word in the dictionary
* worst possible time complexity is better than an imperfect hash

## Cons
* setting up can take a while compared to just putting words in a list
