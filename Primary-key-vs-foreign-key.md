[<< back to table of contents](https://github.com/bare-maximum/wiki/wiki)

## Background
* Primary key and foreign keys are two types of constraints that can be used to enforce data integrity.
* Constraints make it possible to furthur restrict the domain of an attribute. Constraints provide one method of implementing business rules in the database and support subsequent data use within the application layer. 
* Constrains are usually defined using expressions that reuslt in a boolean value, indicating whether or not the data satisfies the constrint. It can apply to a single attribute, to a tuple, or to an entire relation. 

## How is it used?
*  Unique key constraint is used to prevent the duplication of key values within the rows of a table.
* PRIMARY KEY acts exactly like a unique index except that it is always named 'PRIMARY' and there may only be one of a table. It is intended as a way to uniquely identify any row in the table so it should be on any columns which allow NULL values. 
* Your primary index should always be on the smallest number of columns that are sufficient to uniquely identify a row. 
* It is typically just one column containing a unique auto-incremented number, but if there is anything else that can uniquely identify a row such as a 'country code' in a list of countries, you can use that instead.

* FOREIGN KEY creates a relationship between two tables. You typically take the primary key field from one table and insert it into the other table where it becomes the foreign key. (It remains the primary key in the original table)
* A foreign key is a field or collection of fields in a table whose value is required to match the value of the primary key for a second table.
* it is a link between two tables

## Tips/Gotchas
* Primary key is used to uniquely identify a record in a table while a foreign key is a set of attributes from a relation scheme which can be used to uniquely identify a record from another table/schema. 
* The same key can exists as a primary key in its table of origin and as a foreign key in an external table.
* Foreign key columns are frequently used in join criteria when the data from related tables is combined in queries by matching the column or columns in the foreign key constraint of one table with the primary or unique key columns in the other table.
* Changes to primary key constraints are checked with foreign key constraints in related tables 

## See also
* what is a relational database
* what's a B-Tree, and why does it matter for a database
* Schema design
* normalization 
* denormalization
