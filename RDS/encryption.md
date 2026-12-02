### Facts
- You can turn on encryption-at-rest for all RDS engines
- You may not be able to turn encryption on for older versions of some engines
- It will also encrypt the automated backups, snapshots, and read replicas 
- Encryption is handled using the AWS Key Management Service (KMS)
- You can only turn encryption on during creation
    - You can take snapshots and launch new instances with encryption turned on 

> Encryption-in-Transit is provided by default via the databases DNS Endpoint