## Definition
ECS Fargate is serverless orchestration container service
AWS manages the underlying server, so you don't have to scale or upgrade the EC2 server

- You can create an empty ECS cluster (no EC2's provisioned) and then launch Tasks as Fargate
- You no longer have to provision, configure, and scale clusters of EC2 instances to run containers
- You are charged for at least one minute, then it's by the second
- You pay based on duration and consumption
- Fargate must use awslogs networking mode, and will have an ENI in the VPC per task group
- When using RLB to point to Fargate you have to use IP addresses since Fargate tasks do not have a hostname 