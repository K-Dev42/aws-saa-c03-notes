## Definition
RDS Optimized Reads and Writes allow database operations to maximize performance, efficiency, and throughput:
- Writes 0.5x faster
- Reads 2x faster

> RDS Optimized Reads and Writes utilizes NVMe-based SSD block storage instead of AWS EBS for temporary tables for greater performance

Queries that use temporary tables:
- sorts, hash aggregations, high-load joins, and Common Table Expression (CTEs)

RDS Optimized Reads and Writes are available for specific combination of instance Classes and Engine Versions 