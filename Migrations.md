[<< back to table of contents](https://github.com/bare-maximum/wiki/wiki)

## Background

* management of incremental, reversible changes to relational database schemas
* performed when it is necessary to update or revert that database's schema to newer or older versions
* advantage is developers no longer need to remove the entire test database in order to update a new test database from scratch.
* makes it easier to refactor database

## How is it used?
* goal is to minimize the impact of schema changes on any existing data in the database. 
* performed programmatically by using schema migration tool to automate the successive application or reversal of schema changes until it is brought to the desired state
* tool aims to preserve the meaning of data or reorganize existing data to meet new requirements 
* in an agile software development environment source code is typically developed with an evolving database schema
* with schema migration technology, data models no longer need to be fully designed up-front 
* more capable of being adapted to changing project requirements throughout the software development lifecycle

## Tips/Gotchas
* applying schema migration to a production database is always a risk. there is always a possibility for data to be deleted when making alterations to the database.
* schema migrations should be applyied to development and test databases where there are smaller samples of data

## See also
* ORMs
* Database Transactions 
* What does "ACID compliant" mean?
