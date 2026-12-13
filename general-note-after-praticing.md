aws waf is a web application firewall that lets you monitor the HTTPS request and operate at layer 7 this is to guard agaist SQL injection attacks

AWS shield is for DDoS attack

Fsx is for Windows server, Lustre (machine learning), NetApp ONTAP (migration), OpenZFS (snapshot)

EFS is for storage if you want to share acress multiple EC2 instance

A pilot light disaster recovery (DR) strategy involves keeping only the essential components of an application running or ready in a recovery environment --> the thing that we want here is low cost and fast disaster recovery 


Operational overhead refers to the ongoing responsibilities associated with running and maintaining a system

Macie is a data security service that can operate in S3 and not RDS

Amazon DocumentDB requires traditional database access and that is a username and password 

general purpose SSD provide 3000 IOPS at no additional costs 

When it comes to EC2 instances, there are many types:
- On-demand: pay for compute usage without a long-term commitment. This is best for workloads that cannot tolerate interruption
- Reserved: receive a discount in exchange for 1 year or 3 year commitment. This is best for predictable, long-term workload
- Dedicated: run instances on physical hardware isolated from other aws accounts. This is best for security, regulatory compliance requirement
- Spot: Use spare EC2 capacity at discounts of up to 90% but AWS can interupt the instances. This is best for batch processing, video transcoding and fault-tolerance workloads 

Each EC2 instance have a primary ENI and we can augment more ENI. So we can create one ENI have configure DNS to map the ENI's ip address to the resource and then we can swap it between instances 
Hibernation mode can not be toggled and must be enable during creation 

For cloudfront, we can create something called Origin Access Control (OAC) and then we can grant access resource to that OAC in cloudfront 

STS is not suitable for RDS

Throttle exceptions occur when an application sends more requests to an AWS service than the service is permitted to handle within a given period

Transit VPC is for connecting multiple VPCs 
Transit gateway is used to connect multiple VPC and on premises networks through a central hub

Normal metrics from cloudwatch for RDS: CPU utiliztion, database connections, freeable memory
Enhanced monitoring metrics: RDS processes, OS processes 

There is also AWS User Notification as well, have the same functionality with SNS but SNS require more overhead 

VPC peering is good for connecting 2 VPC however we also need to route taffic as well 

The four types of load balancers (they just operate on different OSI layer):
- Application (layer 7): HTTP, HTTPS, gRPC primarilly used for traffic routing
- Network (layer 4): high-performance network traffic
- Gateway (layer 3): virtual firewall and security appliances 

AWS global accelerator is a networking service that acclerate network traffic (protocol TCP, UDP)

Slow compute performance + overutilized or underutilized resources + right-sizing recommendations to resolve the issue → AWS Compute Optimizer

DynamoDB + uneven WCU consumption + even workload distribution → High-cardinality partition keys

AWS control tower with drift notification: Multi-account governance, and with drift notification for detecting changes in organizational hierarchy 

AWS config is for resource configuration changes 

minimize cold start and cost optimization: lambda snapstart

ECS is an orchestation service for containers

API gateway can automatically scales to meet demand but if the backend can't keep up then we need to limit the API gateway

event-driven architecture = eventbridge 

If the organization want to have greater control over encryption key they have to store them in CloudHSM. 
Keys that manages by AWS: AWS owned keys, AWS managed keys
Keys that we have more control: Customer managed key

AWS data lake formation: builds, manage and govern data lakes 
Amazon data firehose: deliver streaming data to destination 

Hot storage: access frequenly and fast typically for faster workloads
Cold storage: access rarely, may have retrival delay, for archiving purposes

HTTP 504 error: occurs when when a gateway or proxy does not receive timely response from an upstream server. Basically when cloudfront forward a response, if the origin is taking too long to response then user will get this message. Therefore, we can creata another origin for cloudfront to fall back into. 

Caching is good but increase cache time may involve risk but when it comes to login request, it is better to try to bring the request closer to user hence Lambda@Edge

Both Canary Release and Blue-Green Deployment are deployment strategies designed to reduce downtime and minimize customer disruption:
- Canary release: gradually expose a small percentage of users to the new applications versions. If everything works correctly, progressively increase the percentage
- Blue-Green deployment: maintain two separate application environments
    - Blue: current production environment
    - Green: new application environment 

SSL/TLS: encryption in transit and secure network communication

KMS + encryption helpers: deal with environment variable

AWS secrets manager: database credentials, API keys + secret management and rotation 

S3 has lifecyle policy whereas EFS can only move between different storage class 