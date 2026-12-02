## Definition
When data needs to be updated, it has to write updates to all copies

Data can be inconsistent when reading from a copy that has yet to be updated

You can choose the read consistency in DynamoDB to meet your needs

There are two configurations
1. Eventual Consistent Reads (DEFAULT)
    - When copies are being updated, it is possible for you to read and be returned an inconsistent copy
    - Reads are fast, but there is no guarantee of consistent
    - All copies of data eventually become generally consistent within a second

2. Strongly Consistent Reads
- When copies are being updated, and you attempt to read, it will not return until all copies are consistent
- You have a guarantee of consistency, but the trade-off is higher latency (slower reads)
- All copies of data will be consistent within a second 