## Definition
Amazon Athena is an interactive query service that makes it easy to analyze data directly from S3 

Athena can do two things:

1. Athena SQL: lets you run SQL queries on S3 bucket. Athena uses Tinro SQL which is a fork of Apache Presto 

2. Apache Spark on Amazon Athena: also interactively run data analytics using Apache Spark
    - Access via Jupyter compatible notebooks with Apache Spark

Athena is serverless so you only pay for what you use

Athena integrates with the following AWS services:
- CloudFormation
- CloudFront
- CloudTrail
- DataZone
- ELB
- EMR
- AWS Glue Data Catalog
- IAM
- QuickSight
- S3 Inventory
- Step Functions
- System Manager Inventory
- VPC 