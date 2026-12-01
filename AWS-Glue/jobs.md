## Definition
AWS Glue Jobs are automated data-processing tasks that extract, transform, and load data (ETL) using AWS-managed computing resources

*Note*: An ETL pipeline is an automated workflow that collects data from a source, transform it into a usable format, and loads it into a destination.

Or in other words it is an automated data processing service that auto prep that data for you for future analysis 

There are three engines for AWS Glue Jobs:
- Python Shell Engine
- Ray Job
- Spark Job

AWS Glue jobs can be create in:
- Visual ELT (AWS Glue Studio)
- Jupyter Notebooks
- Script Editor (Within AWS)

### Pricing
AWS Glue ETL jobs are charged based on the number of data processing units (DPUs)
- AWS Glue allocates 10 DPUs to each Spark job
- 2 DPUs to each Spark Streaming job
- AWS Glue allocates 6 M-DPUs to each Ray job