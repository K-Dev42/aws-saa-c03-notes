## Definition
SerDe is a software library that helps Amazon Athena interpret data stored in different file formats, such as CSV, JSON, Parquet, and ORC

The name SerDe combines two operations:

1. Serialization: converts structured data into a format suitable for storage and transmission

2. Deserialization: reads serialized data and reconstructs its strutured representation

### Table schema
The blueprint or structure of a table

Components:
- Column names
- Data types
- Constraints
- Relationships

> A table schema is defined by the DDL statements

### Integration
- DDL statement (create table): Defines the table's structure, including, column names, data types, and the S3 location 

- SerDe: interpret the actual data stored in S3 (CSV, JSON, etc) and maps it to the table's columns

- Athena: uses that information to execute SQL queries against the data 