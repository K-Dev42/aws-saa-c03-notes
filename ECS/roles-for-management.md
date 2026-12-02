### Execution Role
The role used to prepare or manage the container

Common permissions:
- Access to secrets manager or SSM parameter store
- Access to download private image from ECR
- Full access to CloudWatch Logs

### Task Role
The role that is used by the running compute of the container

Common permissions: 
- Access to SSM messages for ECS exec
- CloudWatch Logs Full access so container can log
- XRay Daemon Write Access so Xray can be used for traceability 