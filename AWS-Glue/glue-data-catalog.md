## Definition
AWS Glue Data Catalog is a centralized metadata repository that stores information describing your dataset, including their names, formats, and locations. 

Data Catalog is serverless, so it's pay what you use
AWS Glue Data Catalog integrates with:
- Amazon S3
- Amazon RDS
- Amazon Redshift 
- Amazon Athena
- AWS Glue ETL Amazon EMR 

AWS Glue database is a container for multiple AWS Glue tables 

AWS Glue table is the metadata definition that represents your data, including its schema. A table can be used as a source or target in a job definition. 

AWS Glue Crawler can discover schema formats to define your AWS Glue tables. 

There are two table formats:
1. standard AWS Glue table:
    - You must specifci the data format:
        - Avro, CSV, json, XML, Parquet, ORC
    - Data can be sourced from:
        - Amazon S3, Kinesis, Kafka
2. Apache Iceberg table
    - Uses its own expressive SQL data format 
