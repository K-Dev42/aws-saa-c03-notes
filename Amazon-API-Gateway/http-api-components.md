### Components
1. API: container for multiple routes

2. Routes: represent an endpoint
routes are nested within other routes
- You choose the method
- You defined your endpoint 

3. Integration
The integration service that will be called
- Lambda function (AWS_PROXY)
- HTTP
- AWS Service (limited to specific services)
    - EventBridge, SQS, AppConfig, Kinesis Data Stream, Step Functions
- VPC Link

4. Stage: version of your API (must be deployed to be accessible)
API Gateway has a special stage called $default
All changes that you make to your API are autodeployed to that stage