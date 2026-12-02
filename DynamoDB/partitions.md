## Definition
A partition is an allocation of storage for a table, backed by solid state drives (SSDs) and automatically replicated across multiple Availability Zones within an AWS Region. 

Or in other words, a partition is when you slice your table into smaller chunk of data (a partition). It speeds up reads for very large tables by logically grouping similar data together. 

> DynamoDB automatically creates partitions for you as your data grows. DynamoDB starts off with a single partition

There are two cases where DynamoDB will create new partitions:
1. For every 10GB of data
2. When you exceed the RCUs or WCUs for a single partition 

Each partition has a maximum of 3000 RCUs and 1000 WCUs 

RCU: read capacity unit
WCU: write capacity unit 