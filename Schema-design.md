[<< back to table of contents](https://github.com/bare-maximum/wiki/wiki)

## Design Process
Determine the purpose of the database - This helps prepare for the remaining steps.
Find and organize the information required - Gather all of the types of information to record in the database, such as product name and order number.
Divide the information into tables - Divide information items into major entities or subjects, such as Products or Orders. Each subject then becomes a table.
Turn information items into columns - Decide what information needs to be stored in each table. Each item becomes a field, and is displayed as a column in the table. For example, an Employees table might include fields such as Last Name and Hire Date.
Specify primary keys - Choose each table’s primary key. The primary key is a column, or a set of columns, that is used to uniquely identify each row. An example might be Product ID or Order ID.
Set up the table relationships - Look at each table and decide how the data in one table is related to the data in other tables. Add fields to tables or create new tables to clarify the relationships, as necessary.
Refine the design - Analyze the design for errors. Create tables and add a few records of sample data. Check if results come from the tables as expected. Make adjustments to the design, as needed.
Apply the normalization rules - Apply the data normalization rules to see if tables are structured correctly. Make adjustments to the tables, as needed.

## Usage patterns 
* Unnormalized : when a database has not yet been broken apart by business entities or separate tables
* Normalized: when a database has been broken down into several tables so column values don't repeat
* Denormalized: When a database was first normalized, then for strategic reasons, carefully modified to violate Normalization rules to increase reporting speed

## See also
* denormalization
* basic select statements
* joins
* sub-selects
* grouping