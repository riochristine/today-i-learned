# Create a Scalable NoSQL Database with DynamoDB

**Date learned:** October 4, 2026 
**Learning platform:** AWS Cloud Quest  
**Assignment:** First NoSQL Database

## Quest Overview

![First NoSQL](../assets/aws/first-nosql-database-quest-overview.png)

## Assignment

A streaming entertainment company wanted to collect viewer behavior data to improve its streaming features.

The proposed solution used Amazon DynamoDB to store information such as:

- Content watched
- Viewer activity
- Device information
- Playback behavior
- Viewing metadata

The database needed to provide flexible data storage, low-latency access, and the ability to support increasing amounts of viewer activity.

## Learning Objectives

- Create an Amazon DynamoDB table.
- Select a primary key for the table.
- Create a DynamoDB item containing metadata attributes.
- Understand how DynamoDB organizes and distributes data.
- Retrieve data using Query and Scan operations.

## What Is a NoSQL Database?

NoSQL refers to database models that do not organize all data through the traditional relational-table structure.

Instead of requiring every record to follow the same columns, many NoSQL databases support more flexible data structures.

Common NoSQL models include:

- Key-value
- Document
- Graph
- In-memory
- Search

NoSQL databases are often used for applications that need:

- Flexible data models
- High request volumes
- Low-latency access
- Horizontal scaling
- Rapidly changing application requirements

### Simple analogy

A relational database is like a collection of standardized paper forms.

Every form contains the same predefined fields:

```text
Viewer ID:
Content ID:
Device:
Watch duration:
```

A flexible NoSQL record is more like a labeled storage box. Every box needs an identifying label, but different boxes can contain different details depending on what needs to be stored.

One viewer activity item might contain:

```text
Viewer ID
Content ID
Device
Watch duration
```

Another might contain:

```text
Viewer ID
Content ID
Playback quality
Buffer count
Subtitle language
```

The items can have different non-key attributes without redefining an entire fixed table schema.

## Amazon DynamoDB

Amazon DynamoDB is a fully managed, serverless NoSQL database service that supports key-value and document data models.

AWS manages much of the underlying database infrastructure, including:

- Hardware provisioning
- Distributed storage
- Software patching
- Replication
- Scaling capabilities
- Availability across multiple Availability Zones

DynamoDB is designed for applications that need predictable, low-latency performance at scale.

### Simple analogy

DynamoDB is like a highly organized storage service.

The user decides how each item is labeled and what information it contains. AWS manages the storage buildings, distributes the items, keeps copies for availability, and retrieves items based on their identifying keys.

## DynamoDB Tables

A DynamoDB table is a collection of related items.

For this assignment, the table could store viewer behavior data:

```text
ViewerBehavior
├── Viewer activity item
├── Content consumption item
├── Device analytics item
└── Playback behavior item
```

When creating a table, two essential choices are:

- Table name
- Primary key

The primary key uniquely identifies each item in the table.

## Items and Attributes

A DynamoDB table contains **items**. Each item contains a collection of **attributes**.

These terms can be compared loosely to relational database concepts:

```text
Relational database     DynamoDB
-------------------     --------
Table                   Table
Row                     Item
Column                  Attribute
Primary key             Primary key
```

However, DynamoDB items do not need to contain all the same non-key attributes.

Example item:

```json
{
  "viewerId": "viewer-1042",
  "contentId": "movie-208",
  "deviceType": "smart-tv",
  "watchDurationMinutes": 87,
  "completed": true
}
```

Another item in the same table might contain additional attributes:

```json
{
  "viewerId": "viewer-1042",
  "contentId": "series-115-episode-03",
  "deviceType": "mobile",
  "watchDurationMinutes": 26,
  "completed": false,
  "playbackQuality": "1080p",
  "subtitleLanguage": "English",
  "bufferCount": 2
}
```

Both items can exist in the same table even though the second item contains additional metadata.

## Flexible Schema

DynamoDB has a flexible schema for attributes other than the primary key.

The table requires a defined primary key, but individual items can contain different collections of non-key attributes.

This allows an application to add new kinds of metadata without altering every existing item.

### Simple analogy

Imagine a streaming company that originally records only:

- Content watched
- Device used
- Watch duration

Later, the company decides to record:

- Subtitle language
- Playback quality
- Number of buffering events

With a flexible schema, the new attributes can be added to applicable items without requiring every older item to contain them.

### Important clarification

Flexible schema does not mean database design is unnecessary.

The primary key and expected access patterns must be planned carefully. Poor key design can cause inefficient queries, uneven traffic distribution, or difficulty retrieving the required data.

## Primary Keys

Every DynamoDB item must have a unique primary key.

DynamoDB supports two primary-key structures.

### Simple primary key

A simple primary key contains only a partition key.

```text
Primary key = viewerEventId
```

Example:

```json
{
  "viewerEventId": "event-0001",
  "viewerId": "viewer-1042",
  "contentId": "movie-208"
}
```

No two items in the same table can have the same partition-key value when the table uses a simple primary key.

### Composite primary key

A composite primary key contains:

- Partition key
- Sort key

Example:

```text
Partition key = viewerId
Sort key      = eventTimestamp
```

Together, both values uniquely identify an item.

```text
viewerId     eventTimestamp
---------    --------------------
viewer-1042  2026-10-04T08:15:00Z
viewer-1042  2026-10-04T09:30:00Z
viewer-2085  2026-10-04T10:10:00Z
```

This structure allows one viewer to have multiple activity records.

### Simple analogy

The partition key is like the name of a filing cabinet.

The sort key is like the label on an individual folder inside that cabinet.

```text
Filing cabinet: viewer-1042
├── Folder: 2026-10-04T08:15:00Z
├── Folder: 2026-10-04T09:30:00Z
└── Folder: 2026-10-04T11:00:00Z
```

The combination of the cabinet name and folder label identifies one specific record.

## Partition Keys

DynamoDB uses the partition-key value as input to an internal hash function.

The result helps DynamoDB determine where an item is stored internally.

```text
Partition-key value
        ↓
Internal hash function
        ↓
Storage partition
```

A well-designed partition key helps distribute requests and data effectively.

### Simple analogy

The partition key is like a sorting label used by a warehouse.

When an item arrives, the warehouse reads the label and determines the correct storage section. A good labeling system spreads items efficiently instead of sending nearly everything to the same area.

## Sort Keys

A sort key is optional. When present, it allows multiple related items to share the same partition-key value.

For viewer behavior data:

```text
Partition key: viewerId
Sort key: eventTimestamp
```

This design could make it possible to retrieve a viewer's activity and arrange the results by event time.

A sort key can support conditions such as:

- Equal to a value
- Less than a value
- Greater than a value
- Between two values
- Begins with a value

The exact design should be based on how the application needs to retrieve its data.

## Attribute Types

DynamoDB supports several attribute types.

### Scalar types

Scalar attributes store one value.

Examples include:

- String
- Number
- Binary
- Boolean
- Null

Example:

```json
{
  "deviceType": "mobile",
  "watchDurationMinutes": 26,
  "completed": false
}
```

### Document types

Document attributes contain nested data structures.

DynamoDB supports:

- Lists
- Maps

Example map:

```json
{
  "device": {
    "type": "smart-tv",
    "operatingSystem": "ExampleOS",
    "appVersion": "4.2.1"
  }
}
```

Example list:

```json
{
  "genres": [
    "science-fiction",
    "adventure",
    "drama"
  ]
}
```

### Set types

Set attributes store collections of unique values.

DynamoDB supports:

- String sets
- Number sets
- Binary sets

Example:

```text
preferredLanguages = {"English", "Filipino"}
```

Unlike a list, a set does not preserve repeated values.

## Modeling Viewer Behavior

A streaming application could record viewer events using a structure such as:

```json
{
  "viewerId": "viewer-1042",
  "eventTimestamp": "2026-10-04T08:15:00Z",
  "contentId": "movie-208",
  "eventType": "playback-ended",
  "deviceType": "smart-tv",
  "watchDurationMinutes": 87,
  "completed": true,
  "playback": {
    "quality": "1080p",
    "bufferCount": 2
  }
}
```

Possible primary key:

```text
Partition key: viewerId
Sort key: eventTimestamp
```

This is only one possible design. A production data model should be based on the application's required access patterns.

For example, the company should first ask:

- Do we need to retrieve all events for one viewer?
- Do we need activity for one piece of content?
- Do we need the latest viewing event?
- Do we need events from a specific date range?
- Do we need to group activity by device?
- Do we need to prevent duplicate events?

DynamoDB design begins with how the application will access the data.

## Query Operation

A DynamoDB Query retrieves items using primary-key values.

A Query requires:

- A partition-key attribute name
- A partition-key value

If the table or index has a sort key, an optional sort-key condition can further narrow the results.

Example request:

```text
Find viewing events where:

viewerId = viewer-1042
```

A more specific request could be:

```text
Find viewing events where:

viewerId = viewer-1042
and
eventTimestamp is between two dates
```

### Simple analogy

A Query is like going directly to the filing cabinet labeled `viewer-1042` and reviewing the folders inside it.

The database knows which grouping to examine because the partition-key value was provided.

## Scan Operation

A Scan reads every item in a table or secondary index before applying an optional filter to the results.

This can consume more read resources and take longer than a well-designed Query, particularly as the table grows.

### Simple analogy

A Scan is like opening every filing cabinet in the building and checking each folder to find matching records.

A filter may reduce what is returned to the user, but the database still had to inspect the items during the Scan operation.

## Query vs. Scan

### Query

- Requires a partition-key value.
- Can optionally use a sort-key condition.
- Targets items associated with a specific key.
- Is generally preferred when the data model supports the required access pattern.
- Returns results ordered by the sort key when a sort key is involved.

### Scan

- Reads every item in the table or index.
- Can apply a filter after reading the items.
- Can consume significant read capacity on large tables.
- May require pagination when results exceed the response limit.
- Is useful for some administrative or infrequent operations but should not replace appropriate key design.

## Filters Do Not Reduce the Initial Read Work

A filter expression determines which scanned or queried items are returned after DynamoDB performs the underlying read operation.

This means a filter can reduce the data returned to the application, but it generally does not reduce the read work performed before filtering.

### Simple analogy

Suppose a librarian checks 1,000 books and then hands over only the 10 books matching a requested color.

The requester receives only 10 books, but the librarian still inspected all 1,000 books.

## Pagination

A single Query or Scan response has a size limit.

When DynamoDB has more data to return, the response can include a `LastEvaluatedKey`. The application uses that value to continue reading the next page.

```text
First request
    ↓
Items + LastEvaluatedKey
    ↓
Next request using LastEvaluatedKey
    ↓
More items
```

### Simple analogy

Pagination is like reading a long book in sections.

A bookmark records where the previous reading session stopped so the next session can continue from the correct place.

## Capacity Modes

DynamoDB provides capacity modes for managing read and write throughput.

### On-demand capacity

On-demand mode automatically accommodates changing request traffic and charges according to the requests performed under the applicable pricing model.

It can be useful for:

- New applications
- Unpredictable traffic
- Workloads with irregular spikes
- Teams that do not want to plan read and write capacity in advance

### Provisioned capacity

Provisioned mode allows the application owner to specify read and write capacity.

It can be useful for:

- More predictable workloads
- Applications whose throughput can be planned
- Situations where provisioned capacity offers suitable cost control

Auto Scaling can adjust provisioned capacity within configured limits.

### Simple analogy

On-demand capacity is like paying for transportation whenever a ride is needed.

Provisioned capacity is like arranging a regular transportation plan based on expected daily demand.

## Horizontal Scaling

DynamoDB is designed to distribute data across partitions.

As the database grows, DynamoDB can use distributed storage and processing rather than relying only on a single increasingly powerful server.

This is called horizontal scaling.

```text
Scaling up:
One server → More powerful server

Scaling out:
One storage partition → Multiple distributed partitions
```

### Simple analogy

Scaling up is like replacing one cashier with a faster cashier.

Scaling out is like opening more checkout counters so multiple customers can be served simultaneously.

## Encryption and Availability

DynamoDB encrypts table data at rest using encryption keys managed through AWS Key Management Service options.

DynamoDB also replicates table data across multiple Availability Zones within an AWS Region to support availability and durability.

Security still requires appropriate access control. Applications and users should receive only the permissions needed to perform their tasks.

## IAM Access Control

AWS Identity and Access Management policies can control who or what may perform DynamoDB actions.

Examples include permission to:

- Create a table
- Read an item
- Write an item
- Update an item
- Delete an item
- Query a table
- Scan a table

### Simple analogy

DynamoDB stores the records, while IAM acts like the access-control desk.

One application may be allowed to add and read viewer events. Another user may only be allowed to view selected records. Administrative actions can be reserved for authorized personnel.

## Point-in-Time Recovery

Point-in-time recovery provides continuous backups for a DynamoDB table when enabled.

It helps recover a table from accidental writes or deletions by restoring table data to a supported point within the available recovery period.

A restore creates a new table rather than rewinding the existing table in place.

### Simple analogy

Point-in-time recovery is like having a timeline of saved versions.

If records are accidentally deleted, a new copy of the database can be created from a point before the mistake.

## On-Demand Backups

DynamoDB also supports manually initiated backups.

An on-demand backup can be created before:

- Major application changes
- Data migrations
- Large updates
- Testing activities
- Risky administrative operations

Backups and point-in-time recovery support data protection, but they serve different operational workflows.

## DynamoDB Accelerator

DynamoDB Accelerator, or DAX, is a managed in-memory cache for DynamoDB.

DAX can improve read performance for suitable applications by serving frequently requested information from memory.

### Simple analogy

Without a cache, a worker repeatedly retrieves the same document from a storage room.

With a cache, a frequently requested copy is kept at the worker's desk for faster access.

DAX is useful only when its caching behavior matches the application's access and consistency requirements.

## DynamoDB Streams

DynamoDB Streams can capture a time-ordered record of item-level changes in a table.

A stream can record events such as:

- Item creation
- Item modification
- Item deletion

Streams can integrate with services such as AWS Lambda to trigger actions when data changes.

Example:

```text
Viewer behavior item added
          ↓
DynamoDB Stream records the change
          ↓
AWS Lambda function runs
          ↓
Analytics or recommendation workflow begins
```

### Simple analogy

A DynamoDB stream is like an activity log that records whenever a document is added, changed, or removed.

Another system can watch the log and respond to each change.

## Global Tables

DynamoDB global tables replicate table data across selected AWS Regions.

They can support globally distributed applications that need regional access to replicated data.

Global-table design requires consideration of:

- Data replication
- Application routing
- Conflict handling
- Regional failure scenarios
- Cost
- Compliance and data residency

A simple or regional application does not automatically need a global table.

## SQL and NoSQL

SQL and NoSQL databases are not simply opposites where one is always better than the other. They are designed for different data models and access requirements.

### Relational databases

Often suitable for:

- Complex relationships
- Structured schemas
- Joins
- Transactional systems
- Referential integrity
- Flexible ad hoc SQL queries

### DynamoDB

Often suitable for:

- Known access patterns
- Key-based retrieval
- High request volumes
- Low-latency applications
- Horizontal scaling
- Flexible item attributes

### Simple analogy

A relational database is like an organized collection of connected spreadsheets whose relationships are formally defined.

DynamoDB is more like a distributed record system designed to retrieve information efficiently through carefully selected labels and keys.

The correct choice depends on how the application stores, relates, and retrieves its data.

## How the Concepts Work Together

For the streaming company:

1. A DynamoDB table stores viewer behavior items.
2. A primary key uniquely identifies each item.
3. The partition key helps DynamoDB distribute and retrieve data.
4. A sort key can organize related events for the same viewer.
5. Flexible attributes store different types of device and playback metadata.
6. Query retrieves records through primary-key values.
7. Scan reads the complete table or index and should be used carefully.
8. Capacity mode determines how throughput is managed and billed.
9. Encryption and IAM help protect the data.
10. Backups and point-in-time recovery protect against accidental data loss.
11. Streams can trigger analytics or processing workflows when records change.

```text
Viewer activity
      ↓
Application
      ↓
DynamoDB table
      ↓
Partition key and optional sort key
      ↓
Distributed storage
      ↓
Query, analytics, or event processing
```

## Key Takeaways

- DynamoDB is a managed NoSQL database supporting key-value and document data.
- A DynamoDB table contains items, and items contain attributes.
- Each item must have a unique primary key.
- A partition key is required.
- A sort key is optional and can organize related items.
- DynamoDB uses the partition-key value to determine item placement.
- Non-key attributes can vary between items.
- Flexible schema does not eliminate the need for careful data modeling.
- DynamoDB design should begin with application access patterns.
- Query uses primary-key values to find items.
- Scan reads every item in a table or index and can be less efficient.
- Filter expressions do not necessarily reduce the read work performed.
- `LastEvaluatedKey` is used to continue paginated results.
- On-demand and provisioned capacity support different traffic patterns.
- IAM controls access to tables and operations.
- Encryption, backups, and point-in-time recovery help protect data.
- DynamoDB Streams can trigger workflows when items change.

## Questions to Explore

- How should partition keys be selected to distribute traffic evenly?
- What is a hot partition?
- When should a table use a composite primary key?
- How do global secondary indexes support additional access patterns?
- What is the difference between strongly consistent and eventually consistent reads?
- How does DynamoDB pricing differ between on-demand and provisioned capacity?
- When should Query be preferred over Scan?
- How can DynamoDB Streams and AWS Lambda process viewer events?
- When would Amazon RDS be more suitable than DynamoDB?