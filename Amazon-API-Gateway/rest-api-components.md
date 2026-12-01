### Components
1. API: container for multiple resources 

2. Resources: represent an endpoint
Resources are nested within other resources

3. Methods: are individual methods for a specific endpoint. Methods have allow you to customize request and response 
    - Method Request
    - Integration Request
    - Method Response
    - Integration Response

4. Integration
The integration service that will be called 
- Lambda function (AWS_Proxy)
- HTTP
- Mock
- AWS Service
- VPC Link

5. Stage: version of your API (must be deployed to be accessible)


