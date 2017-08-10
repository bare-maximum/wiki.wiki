[<< back to table of contents](https://github.com/bare-maximum/wiki/wiki)

## Background
* much work in database-systems has aimed at efficient implementation for joins
* there are a number of ways to join tables together depending on your application


## How is it used?
* A SQL join is a Structure Query Language instruction to combine data from two sets of data. 
* A SQL join clause combines columns from one or more tables in a relational database. It is a means for combining columns from on (self-table) or more tables by using values common to each. 
* a programmer declares a join statement to identify rows for joining. If the evaluated predicate is true, the combined row is then produced in the expected format, a row set or a temporary table.
* relationships are typically specified by primary and foreign keys
* There are different types of JOINs in SQL:
-(Inner) join: returns records that have matching values in both tables; most common
-Left (Outer) Join: return all records from the left table and the matched records from the right table
-Right (Outer) Join: return all records from the right table, and the matched records from the left table
-Full (Outer) Join: return all records when there is a match in either left or right table

## See also
* what is a relational database
* what's a B-Tree, and why does it matter for a database
* Schema design
* normalization 
* denormalization