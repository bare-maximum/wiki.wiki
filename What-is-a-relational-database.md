[<< back to table of contents](https://github.com/bare-maximum/wiki/wiki)

## Background
* a relational database management system (RDBMS) is a database management system that is based on the relational model.
* RDBs use Structured Query Language which is a standard user application that provides an easy programming interface for database interaction.
* RDB is derived from the mathematical function concept of mapping data sets and was developed by Edgar F. Codd
* most widely used systems are Oracle, MySQL, PostgreSQL, SQLite 


## How is it used?
* Summarized below are some of the most important relational database terms 
- Record/ Tuple (Row) : data set representing a single item
- Field (Column) : labeled element of a record ex: Address/Name
- Table (Relation) : a set of columns and rows
- View or result set (Derived relvar) : a data report from the RDMBS in response to a query
* Every row or record should be unique
* One or more data or record characteristics relate to one or many records to form functional dependencies. These are classified as follows:
- One to One: One table record relates to another record in another table
- One to Many: One table record relates to many records in another table
- Many to One: More than one table record relates to another record in another table record
- Many to Many: More than one table record relates to more than one record in another table 
* RDB performs select, project, and join database operations where select is used for data retrieval, project idesntifies data attributes, and join combines relations

## Tips/Gotchas
* Advantages : new data may be added without modifying existing records, known as scalability. 
* New technology performance, power, and flexibility with multiple data requirement capabilities
* Data security, which is critical when data sharing is based on privacy

## See also
* mySQL
* PostgreSQL
* Oracle
* SQLite
