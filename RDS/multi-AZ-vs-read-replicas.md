The key difference between the two is the reason of replication
- Multi-AZ = high availability
- Read replicas = read scalability 

## Synchronous replication (traditional Multi-AZ)
The primary coordinates with the standby during the write process before confirming the transaction.

## Asynchronus replication (read replicas)
The primary can complete a transaction without waiting for the replica to apply the change. 