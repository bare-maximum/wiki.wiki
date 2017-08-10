[<< back to table of contents](https://github.com/bare-maximum/wiki/wiki)

## How is it used?
* a strategy used on a previously normalized database to increase performance in computing.
* used to improve performance or scalability in relational database software by adding redundant copies of data 
* we can use extra attributes in an existing table, add new tables, or create instances of an existing tables
* goal is to decrease the running time of select queries by making data more accessible to the queries or by generating summarized reports in seperate tables

## Tips/Gotchas
* be sure you know why you want to apply denormalization and be sure that your reason outweighs any harm
situations
* you don't need to denormalize if there are no performance issues in the application

## Advantages
* biggest advantage is increased performance 
situations when you should think of denormalization:
- maintaining history: data can change for example someone first name can change and if you are interested in recreating their past data, you can add a history table so you can share past data quickly
- improving query performance: there may be a situation where you have to join 10 tables to return necessary data to the client name in table outside of its original table to make it easier to query and reduce the number of joins
- computing commonly-needed values up front so we don't have to generate them in real time
- speed up reporting

## Disadvantages 
- disk space due to duplicate data 
- data anomolies. we now have to be aware that data can be changed in more than one place
- slowing other operations. it may slow down data inserts, modifications, and deletion operations

## See also
* denormalization
* basic select statements
* joins
* sub-selects
* grouping