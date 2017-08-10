[<< back to table of contents](https://github.com/bare-maximum/wiki/wiki)

## Background
* a B-tree is a self-balancing tree data structure that keeps data sorted and allows searches, sequential access, insertions, and deletions in logarithmic time. 
* it is a generalization of a binary search tree in that a node can have more than two children
* B-tree is optimized for systems that read and write large blocks of data

## How is it used?
* B-tree is a method of placing and locating files (called records or keys) in a database. 
* It minimizes the number of times a medium must be accessed to locate a desired record thereby speeding up the process. 
* It is preferred when decision points, called nodes, are on hard disk rather than RAM. It takes thousands of times longer to access a data element from hard disk as compared with accessing it from RAM because a disk drive has mechanical parts which read and write data slower than purely electronic media. 
* B-trees save time by using nodes with many branches called children, compared with binary trees, in which each node has only two children. 
* When there are many children per node, a record can be found by passing through fewer nodes than if there are two children per node. 


## Tips/Gotchas
* the following are advantages of using B-tree for databases:
-B-tree keeps keys in sorter order for sequential traversing and uses a hierarchial index to minimize the number of disk reads
-uses partially full blocks to speed insertions and deletions 
-keeps the index balanced with a recursive algorithm
-B-tree minimizes waste by making sure the interior nodes are at least half full and handle an arbitrary number of insertions and deletions
* the tradeoff is that the decision process at each node is more complicated in a B-tree as compared with a binary tree. A sophisticated program is required to excute the operations in a B-tree. 

## See also
* what is a relational database
* what's a B-Tree, and why does it matter for a database
* Schema design
* normalization 
* denormalization
