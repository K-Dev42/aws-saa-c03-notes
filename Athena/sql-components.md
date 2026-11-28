## Athena SQL components
- Workgroup: saved queries which you can grant permission to other users to access 

- Data source: a group of databases (sometimes refers to as catalog)

- Database: a group of tables (sometimes called a schema)

- Table: data organized as a group of rows or columns

- Dataset: the raw data of the table 

### Data Definition Language (DDL)
A subset of SQL to define schema
eg CREATE, ALTER, DROP


### Data Manipulation Language (DML)
A subset of SQL to manipulate datasets
eg INSERT, UPDATE, DELETE

### Data Query Language (DQL)
A subset of SQL to select datasets
eg SELECT 

> The workflow of Athena is often to dump the query results to the destination S3 bucket. 