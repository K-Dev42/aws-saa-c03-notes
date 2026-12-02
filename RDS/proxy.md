## Definition
RDS Proxy create a connection pooler so that short-lived AWS Lambda function connecting to RDS does not quickly exhaust all connections. 

The problem that proxy solve:
Whenever a Lambda function is invoke, it need connection to the database to make its query. However, RDS can only handle so many simultaneous connections. Furthermore, connections are being open and close at the same time as well. 

What proxy offers here is a pool of reusable connection that help with coordinating operations from lambda function 