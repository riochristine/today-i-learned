# Improve Database Availability with Amazon RDS

**Date learned:** October 4, 2026
**Learning platform:** AWS Cloud Quest  
**Assignment:** Databases in Practice

## Quest Overview

![Databases in practice](../assets/aws/databases-in-practice-quest-overview.png.png)

## Assignment

The insurance company wanted its database administrators to spend less time on operational tasks such as patching, backups, and database infrastructure management.

The proposed solution was to migrate the database to Amazon RDS and configure:

- Automated backups
- A Multi-AZ deployment
- A read replica

These features reduce administrative work, improve database availability, support recovery, and increase performance for read-heavy workloads.

## Learning Objectives

- Create an Amazon RDS DB instance.
- Configure automated database backups.
- Enable a Multi-AZ deployment.
- Create an Amazon RDS read replica.
- Understand the difference between high availability and read scaling.

## Amazon RDS

Amazon Relational Database Service, or Amazon RDS, is a managed service for running relational databases in AWS.

A relational database organizes structured data into related tables. Applications interact with that data using operations such as:

- Creating records
- Reading records
- Updating records
- Deleting records
- Running queries
- Processing transactions

Amazon RDS can automate or simplify administrative tasks such as:

- Infrastructure provisioning
- Database software installation
- Software patching
- Automated backups
- Failure detection
- Hardware replacement
- Recovery
- Monitoring

This allows database administrators and developers to focus more on the database design, queries, application integration, security, and data.

### Simple analogy

Running a database directly on a server is like owning and maintaining a house. The owner is responsible for the building, repairs, security, utilities, and maintenance.

Using Amazon RDS is more like renting a managed apartment. The user still takes care of personal belongings and how the space is used, but the provider handles many building-level maintenance tasks.

Amazon RDS does not manage everything. The customer is still responsible for areas such as:

- Database users and permissions
- Application queries
- Schema design
- Data classification
- Security-group configuration
- Appropriate database sizing
- Database credentials
- Application-level availability

## RDS DB Instance

An RDS DB instance is an isolated database environment running in AWS.

When creating a DB instance, important choices can include:

- Database engine
- Engine version
- DB instance class
- Storage type and capacity
- VPC and subnet configuration
- Security groups
- Backup retention
- Encryption
- Multi-AZ configuration
- Maintenance settings

The DB instance class determines the available compute and memory resources.

### Simple analogy

The database engine is the type of kitchen being used, while the DB instance class determines the size and capability of the kitchen.

A small kitchen may be enough for a few customers. A larger kitchen may be required when the database must handle more users, queries, or transactions.

## Database Engines

Amazon RDS supports several relational database engines, including options such as:

- Amazon Aurora
- MySQL
- PostgreSQL
- MariaDB
- Oracle Database
- Microsoft SQL Server

The appropriate engine depends on factors such as:

- Application compatibility
- Existing technical skills
- Licensing requirements
- Performance needs
- Availability requirements
- Features required by the application
- Migration complexity

## RDS Compared with a Database on EC2

A relational database can also be installed manually on an Amazon EC2 instance.

### Database on EC2

AWS manages the physical data center, networking foundation, and physical hardware. The customer manages more of the software environment, including:

- Guest operating system
- Database installation
- Database configuration
- Software patching
- Backups
- Recovery procedures
- High-availability configuration
- Query optimization
- Customer data

This provides more customization but creates more administrative work.

### Database on Amazon RDS

Amazon RDS manages more of the database platform, including many provisioning, patching, backup, and infrastructure-recovery tasks.

This reduces operational work but provides less operating-system-level control.

### Simple analogy

A database on EC2 is like receiving an empty computer and installing and maintaining the database personally.

Amazon RDS is like requesting a managed database that is prepared and maintained according to selected settings.

## Automated Backups

Amazon RDS automated backups help protect a database against accidental changes, corruption, and other data-loss events.

Automated backups can include:

- Database backups
- Transaction logs
- A configurable retention period
- Point-in-time recovery

Point-in-time recovery allows a new DB instance to be restored to a supported time within the retention period.

### Simple analogy

Automated backups work like a regularly updated save history.

If an important record is accidentally deleted, the database can be restored to a point before the mistake occurred, within the available recovery window.

### Important distinction

A backup is not the same as a standby database or read replica.

A backup is primarily used to restore data after a problem. Restoration takes time and creates a restored database environment.

## Manual DB Snapshots

A DB snapshot is a user-initiated backup of a DB instance.

Unlike automated backups that follow a retention policy, manual snapshots remain available until they are explicitly deleted.

Snapshots can be useful before:

- Major application changes
- Database migrations
- Version upgrades
- Risky configuration changes
- Testing and development activities

### Simple analogy

An automated backup is like a scheduled save system.

A manual snapshot is like intentionally creating a named restore point before making an important change.

## Multi-AZ Deployment

A Multi-AZ deployment improves database availability.

In a common Multi-AZ DB instance deployment, Amazon RDS:

1. Runs the primary DB instance in one Availability Zone.
2. Maintains a synchronized standby in another Availability Zone within the same AWS Region.
3. Replicates database changes to the standby.
4. Monitors the health of the primary database.
5. Performs failover when a qualifying failure occurs.

After failover, the standby assumes the primary role. Applications continue using the RDS endpoint, although existing connections may need to reconnect.

```text
AWS Region
├── Availability Zone A
│   └── Primary RDS DB instance
│       ├── Read operations
│       └── Write operations
│
└── Availability Zone B
    └── Synchronized standby
        └── Used for failover
```

### Simple analogy

A Multi-AZ deployment is like having a backup office prepared in another building.

If the main office becomes unavailable, operations can transfer to the prepared backup office without building a replacement from the beginning.

## What Multi-AZ Is For

Multi-AZ primarily supports:

- High availability
- Automatic failover
- Infrastructure maintenance
- Protection from certain instance or Availability Zone failures
- Improved database durability

The standby in a traditional Multi-AZ DB instance deployment is not used as a general read-scaling resource.

If the application needs additional read capacity, it can use read replicas or another database architecture designed for read scaling.

## Read Replicas

A read replica is a read-only copy of a source database that can serve read queries.

Updates made to the primary database are copied asynchronously to the read replica.

```text
Application write request
          |
          v
Primary DB instance
   |               |
   | writes        | asynchronous replication
   v               v
Primary storage    Read replica
                   |
                   v
            Application reads
```

Read replicas can help with:

- Read-heavy applications
- Reporting
- Analytics
- Separating some read workloads from the primary database
- Increasing aggregate read throughput

### Simple analogy

Imagine that a teacher has one original record book.

Students constantly asking to read the same record book could interrupt the teacher's work. The teacher creates additional reference copies so students can read the information without repeatedly using the original.

The original remains responsible for official changes, while the copies handle additional reading.

## Replication Lag

Because read replicas commonly use asynchronous replication, changes made to the primary database may not appear on the replica immediately.

This delay is called **replication lag**.

An application should not use a read replica when it must immediately read a value that was just written to the primary database unless the design accounts for possible lag.

### Example

A customer changes an address on the primary database. If the application immediately reads from a replica, the old address may briefly remain visible until replication catches up.

## Multi-AZ vs. Read Replica

### Multi-AZ deployment

Primary purpose:

- High availability and automatic failover

Replication:

- Synchronous in the traditional Multi-AZ DB instance architecture

Traffic:

- The standby is generally not used to serve ordinary application read traffic

Failure response:

- Amazon RDS can promote the standby through managed failover

### Read replica

Primary purpose:

- Read scaling and performance

Replication:

- Asynchronous

Traffic:

- Serves read-only application traffic

Failure response:

- It is not a direct replacement for the automatic high-availability behavior of a Multi-AZ standby

### Simple analogy

Multi-AZ is like having an emergency replacement worker ready to take over if the main worker becomes unavailable.

A read replica is like adding assistants who answer common information requests so the main worker can focus on updates and transactions.

## Multi-AZ and Read Replicas Together

A production database can use both features because they solve different problems.

```text
                         Read requests
                               |
                               v
                       Read replica
                              ^
                              |
                    Asynchronous replication
                              |
Application writes → Primary RDS DB instance
                              |
                    Synchronous replication
                              |
                              v
                  Multi-AZ standby instance
```

In this architecture:

- The primary instance accepts writes and can also serve reads.
- The Multi-AZ standby supports high availability.
- The read replica handles additional read traffic.
- Automated backups support recovery from data-loss events.

## Database Storage

Amazon RDS provides storage options for different database workloads.

The selected storage should match requirements such as:

- Storage capacity
- Input/output operations
- Throughput
- Latency
- Cost
- Workload consistency

General-purpose SSD storage can suit many common workloads. More demanding transactional databases may require provisioned performance options.

### Simple analogy

Database storage is like the filing system used by an office.

A general filing cabinet may be sufficient for ordinary work. A high-volume organization may need a faster and more specialized system that can retrieve and update many records consistently.

## Database Scaling

An RDS database can be scaled in different ways.

### Vertical scaling

Vertical scaling changes the DB instance class to provide more compute or memory.

```text
Smaller DB instance → Larger DB instance
```

### Storage scaling

Storage capacity can be increased according to the database engine and configuration.

### Read scaling

Read replicas add database copies that serve read-only queries.

```text
One primary database
        |
        ├── Read replica 1
        ├── Read replica 2
        └── Read replica 3
```

Read replicas improve read capacity but do not directly scale write operations for a standard single-primary RDS architecture.

## Network Security

An RDS DB instance can run inside an Amazon VPC.

Network access can be controlled using:

- VPC subnets
- DB subnet groups
- Route tables
- Security groups
- Public accessibility settings
- Private connectivity
- VPN or other supported network connections

A database normally should not allow direct access from every internet address.

For example, a database security group could allow its database port only from the application server's security group.

```text
Internet
   |
Web or application server
   |
Application security group
   |
Database port
   |
RDS database security group
```

### Simple analogy

The database is like a secure records room.

Customers do not enter the records room directly. They send requests through an authorized employee or application, which is allowed to communicate with the records system.

## Database Credentials

Production database credentials should not be placed directly in application source code or committed to a Git repository.

AWS Secrets Manager can be used to store and manage sensitive values such as:

- Database usernames
- Database passwords
- API keys
- Other application secrets

Applications can retrieve authorized secrets when required.

### Simple analogy

Hard-coding a password is like writing the key combination on the outside of a safe.

A secrets-management service stores the combination in a protected location and releases it only to authorized users or applications.

## Encryption

Amazon RDS supports security features for protecting data.

### Encryption at rest

Encryption at rest protects stored database data and related storage resources according to the selected engine and configuration.

This can include data stored on:

- Database storage
- Automated backups
- Snapshots
- Read replicas created from an encrypted source

### Encryption in transit

Encryption in transit protects supported network communication between an application and the database, commonly using TLS.

### Simple analogy

Encryption at rest is like locking documents inside a secure cabinet.

Encryption in transit is like placing the documents inside a locked container before transporting them.

## Parameter Groups

A DB parameter group contains configuration values for an RDS database engine.

It allows supported database behavior to be configured without manually editing configuration files on an underlying server.

Some parameter changes take effect immediately, while others may require a database restart.

### Simple analogy

A parameter group is like a saved settings profile that can be applied to one or more compatible databases.

## AWS Database Migration Service

AWS Database Migration Service, or AWS DMS, helps migrate or replicate data between supported data stores.

It can support:

- Migrations between similar database engines
- Migrations between different database engines
- Ongoing data replication
- Migration with reduced application downtime

AWS DMS can keep a source database operating while data is copied, depending on the migration design and supported configuration.

### Simple analogy

AWS DMS is like moving a business into a new office while the original office remains open.

Most items are moved first, and newer changes can continue to be transferred until the business is ready to switch locations.

## Other AWS Database Services

Different applications require different database models.

### Amazon RDS

Designed for relational data, SQL queries, relationships, and transactions.

Example uses:

- Insurance records
- Financial systems
- Customer accounts
- Order management

### Amazon DynamoDB

A serverless NoSQL database designed for key-value and document workloads that need scalable, low-latency access.

Example uses:

- Shopping carts
- Session data
- Large-scale application state

### Amazon MemoryDB

An in-memory database service designed for workloads that require very fast access and Redis-compatible capabilities.

Example uses:

- Real-time applications
- Leaderboards
- Low-latency application state

The database service should be chosen according to the application's data structure, consistency requirements, query patterns, scale, and performance needs.

## How the Concepts Work Together

The insurance company's database architecture can combine several RDS capabilities:

1. Amazon RDS reduces routine administrative work.
2. Automated backups provide recovery points.
3. Manual snapshots preserve backups until they are intentionally deleted.
4. Multi-AZ provides a standby database for high availability and failover.
5. Read replicas distribute read-heavy traffic.
6. Security groups control network access.
7. Encryption protects stored data and database connections.
8. Secrets Manager protects database credentials.
9. AWS DMS can help migrate the existing database to AWS.

```text
Existing database
       |
       | AWS DMS migration
       v
Primary RDS DB instance
       |
       ├── Automated backups → Recovery
       |
       ├── Multi-AZ standby → High availability
       |
       └── Read replica → Read performance
```

## Key Takeaways

- Amazon RDS is a managed service for relational databases.
- It reduces work associated with provisioning, patching, backups, and infrastructure maintenance.
- Automated backups support point-in-time recovery within the configured retention period.
- Manual snapshots remain available until they are deleted.
- Multi-AZ deployments improve availability through a standby in another Availability Zone.
- Multi-AZ and backups solve different problems.
- Read replicas serve read-only traffic and improve read scalability.
- Multi-AZ standby instances and read replicas are not interchangeable.
- Read replicas can experience replication lag because replication is asynchronous.
- RDS DB instance classes determine available compute and memory.
- Security groups and VPC configuration control network access.
- Credentials should be protected with a service such as AWS Secrets Manager.
- Encryption at rest and in transit helps protect database data.
- AWS DMS can help migrate databases while minimizing downtime.

## Questions to Explore

- What events can trigger an RDS Multi-AZ failover?
- How should an application handle database reconnection after failover?
- How can an application direct read queries to a read replica?
- How is replication lag monitored?
- What is the difference between automated backups and manual snapshots?
- When should Amazon Aurora be chosen instead of another RDS engine?
- How does RDS Proxy improve database connection management?
- How can database credentials be rotated through AWS Secrets Manager?
- Which CloudWatch metrics are useful for monitoring an RDS database?