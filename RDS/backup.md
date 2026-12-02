## Definition
RDS databases can be backup in a few ways: 
1. Automated Backups
- Choose a Retention Period between 0 and 35 days
    - 0 days would mean automatic backups is turned off
    - You can use Point-in-time recovery (PITR) to restore at any 5 min interval within your retention period
- Stores transaction logs throughout the day
- Automated backups are enabled by default
- All data is stored inside S3 
- You define your backup window
- Storage I/O may be suspeneded during backup 
- There is no additional charge for automated backups 

2. Manual Snapshots
- Taken manually by the user 
- Backups persist even if you delete the original RDS instance
- Copied: you can copy snapshots across regions
- Share: you can share snapshots to other AWS accounts
- Exports: manual snapshot can be exported to S3 
- There are additional storage charge for manual snapshots 

> To backup a database your database has to be in the "available" state