[<< back to table of contents](https://github.com/bare-maximum/wiki/wiki)

## Background
* process of organizing columns(attributes) and tables(relations) of a relational database to reduce data redundancy and improve data integrity.
* first proposed by Dr. Edgar F. Codd as an integral part of a relational model.
* the first basic objectives of the first normal form in 1970 was to permit data to be queried and manipulated using a 'universal data sub-language' grounded in first-order logic.
* the following are objectives of normalization as stated by it's founder Codd: 
- free the collection of relations from undesirable insertion, update, and delete dependencies
- reduce need for restructuring the collection of relation as new types of data are introduced and increase the life span of application programs
- make the relational model more informative to users
- make the collection of relations neutral to the query statistics where these statistics are liable to change as time goes by

## How is it used?
* process of simplifying the design of a database so that it achieves the optimal structuree.
* arranging attributes in relations based on dependencies between attributes ensuring that the dependencies are properly enforced by database integrity constraints.
* the idea is that a table shoud be about a specific topic and that only those columns which support the topic are included
* by limiting a table to one purpose you reduce the number of duplicate data that is contained within your database which helps eliminate issues steming from database modifications

## Tips/Gotchas
*there are 3 main reasons to normalize a dtabase
1. minimize duplicate data
2. minimize data modification issues
3. simplify queries


## See also
* denormalization
* basic select statements
* joins
* sub-selects
* grouping

