## Definition
Elastic Container Service (ECS) EC2 is a container orchestration service to run containers across multiple EC2 machines manged in a cluster 

> Fargate is marketed as its own separate service but appears under ECS and most of the concepts that apple to ECS EC2 applies to Fargate

### Components
1. Cluster
Multiple EC2 instances which will house the docker container 

2. Task Definition
A JSON file that defines the configuration of (up to 10) containers you want to run 

3. Task
Launches containers defined in task definition
Tasks do not remain running once workload is complete 

4. Service
Ensures tasks remain running 

5. Container Agent
Binary on each EC2 instance which monitors, start and stops tasks

6. ECS controller / scheduler 