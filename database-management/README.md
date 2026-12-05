# Database Management

## Read replicas

Read replicas means having multiple copies of the orginal database with synchronized data that used to handle the distributed read operations to handle high traffic

Examples:

```
Main database
    |
    |
    |
Replica 1
Replica 2
Replica 3
```

## Primary replica architecture / Master-Slave architecture

Primary–replica architecture is a database design where one database acts as the primary and handles writes, while one or more replicas maintain copies of its data and can handle reads. which like master-slave architecture

## Replication lag

Replication lag is the delay between primary and replica. which is not synced properly and we are trying to read from replica that is not up to date with primary

## Asynchronous replication

In asynchronous replication, the primary database doesn't wait to write the data to the replica until the replica confirms that it has received the data.

## Synchronous replication

In synchronous replication, the primary database waits to write the data to the replica until the replica confirms that it has received the data.

## Database Sharding

- Database sharding is a method that used to store the dataset in multiple databases by splitting the data based on some key.
- Shard routing logic is used to determine which data belongs to which shard.
- Without key searching we ended up searching all shards which is not efficient.

### Types of sharding

- **Range-based sharding** - like 0-100 in shard 1, 101-200 in shard 2, etc. The keys must be in sorted order but here the new user always goes to the last shard that problem is called hot spot.
- **Hash-based sharding** - like hash(user_id) % num_shards -> the same input always gives the same output. it can distribute the data.

## Horizontal partioning vs Vertical partioning

- Horizontal partinoning means splitting tables into more tables with same schema but different data we use union to combine them.
- Vertical partinoning means splitting tables into more tables with different schema but same data we use join to combine them.

## Hot partioning

Hot partioning means a specific partion is getting more traffic than others.

Examples:

```
User 1 -> Shard 1
User 2 -> Shard 2
User 3 -> Shard 3
User 4 -> Shard 1 (hot spot)
User 5 -> Shard 1 (hot spot)
```

## Shard rebalancing

To overcome the hot partioning the solution is shard rebalancing which means redistributing the data among the shards which have less workload

## Database failover

Database failover means switching to a backup database when the primary database fails.

## Backup and recovery

Backup - copying the data to another location for safekeeping when data is lost we can use the backup to serve
Recovery - restoring the data from the backup
Point-in-time recovery - restoring the data to a specific point in time like june 1st 2025 data need to be recovered

## Database migrations

Database migrations are the process of updating the database schema which means tables or datas to a new version.

## Multi region database

Multi region database means deploying the database in multiple regions to ensure high availability and disaster recovery.
