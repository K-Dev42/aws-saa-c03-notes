## Definition
DB subnet group is a collection of subnets (usually private subnets) that you create in a VPC and that you then designate for your DB instances 

Each DB subnet group should have subnets in at least two Availability Zones in a given AWS Region

RDS will choose a subnet from your subnet group to deploy your RDS Instance

Subnets in a DB subnet group are either public or private

For a DB instance to be publicly accessible, all of the subnets in its DB subnet group must be public 