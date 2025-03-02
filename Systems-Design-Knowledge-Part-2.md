## Unsorted

### Pre-cache (Technique)

- When you need to say view a feed, you can pre-cache those feeds using a pre-caching service

### Hashing Collision Resolution

- **linear probing**: when inserting, we use the hash to go to an index, then sequentially scan the cells until we find the next available cell and insert the key-value pair. Similarly, to find a an element, we use the hash, then linearly scan cells until we find the matching key.
- **Chaining**: each cell has a linked list (chain) of elements, whose keys' hashes map to that cell.
  - "DBs can't implement" linked lists

### Cache Writing Policy

- **write-through**: write to cache and db sequentially
  - pros: fast retrieval, no loss of data if cache fails
  - con: extra latency
  - used for:
    - write and then re-read data frequently
    - read-focused
- **write-around**: only write to db
  - pro: no flooding cache with data that may not be re-read
  - cons: cache misses of recently written data (higher latency)
  - used for:
    - don't re-read frequently recently written data
    - write-focused
- **write-back**: Application constantly writes to the cache, and sometimes sends an async process to write from cache to backing store
  - pro: low latency of write
  - con: potential data loss (if cache fails) <- fix with duplicate writes
  - used for:
    - mixed workloads
    - balance of read and write

If the cache content is easy to calculate, use write-through, otherwise, write-around.

Cache eviction policies:

- LRU (least recently used)
- LFU (least frequently used)
- FIFO (first in first out)

### DB Index Implementations

#### B-tree

- **B-tree** - a generalization of binary search tree in which a node can have more than two children.
- optimized for READS
  - just need to find the node

![B Tree Diagram](https://tikv.org/img/deep-dive/b-tree.png)

- PostgreSQL: handles equality and range queries

#### Hash

- PostgreSQL: handles equality queries

- What does PostgreSQL implement for collision resolution in hash-based indices?
    - Answer: The equivalent of a leaf page in a hash index is referred to as a **bucket page**. When inserts mean that the bucket page becomes full, additional **overflow pages** are chained to that specific bucket page, locally expanding the storage for index tuples that match that hash value. When scanning a hash bucket during queries, we need to scan through all of the overflow pages.

#### Log-Structured Merge-tree (LSM tree)

**LSM Tree** - a data structure for storing key-value pairs for in disk- or flash-based storage systems. They are optimized for writes.

##### Memtables

Writes are first sent to an in-memory structure (usually using a balanced binary search tree) called a **memtable**, **memory tree**, or **write buffer**.

##### SSTables

When the memtable gets full, it is flushed to disk in the form of an **SSTable**, which is an immutable, sorted list of key-value pairs. 

When performing reads, the DB (after checking the memtable) sequentially check each SSTable (recent first) and use binary search on each table to find the relevant key. Once the DB finds the key, it can be sure that it is the most up-to-date change, and it can return the value. If the final change was a delete, it will be marked in the SSTable as such.

When there are too many SSTables, there is a compaction background operation, which takes 2 smaller SSTables and merges them into 1 SSTable (O(n)).

##### Optimizations/Improvements

1) **Sparse Index** - an index of keys and corresponding locations on disk, so we can check the sparse index first to narrow our scope, then do binary search on that range instead of the full SSTable.

2) **Bloom Filter**???

3) Write-Ahead Log (WAL): make sure the memtable doesn't disappear when the server crashes. 

##### Comparison

| Metric | LSM Tree | B-Tree |
| ------ | -------- | ------ |
| Writes | ✅ fast     | ❌ slow   |
| Reads  | ❌ slower   | ✅ faster |
| Range queries | ❌ slow | ✅ fast |
| Durability | High (with WAL) | High |
| Extra CPU usage | compaction | / |

##### Use Cases

DBs that use LSM trees: Cassandra, AWS DynamoDB, HBase

When to use LSM trees

1) Log Storage
2) Messaging apps
3) Time-Series
4) Metrics Collection

### Multi-leader / Leaderless Write

### CQRS

**CQRS (Command Query Responsibility Segretation)** - a design pattern that segregates read and write operations for a data store into separate data models. This approach allows each model to be optimized independently and can improve the performance, scalability, and security of an application.

### Change Data Capture

**Change Data Capture** - a method used in databases to track and record changes made to data. It captures modifications like inserts, updates, and deletes, and stores them for analysis or replication.

Naive CDC Implementations (Extra work for DB)

1) Pull-based: each sink polls DB on an interval to get new changes

    - Question: Does this use a log? Why is it extra work???

2) Trigger-based: DB triggers run after each operation to push it somewhere

**Debezium** - a technology that implements CDC and supports many different source and sink databases

- open-sourced in 2016 by RedHat
- log-based CDC
    - hooks into a write-ahead/replication log
    - converts it into a database-agnostic format
- built on Apache Kafka

Debezium Message Delivery Components

1) Source
2) (Debezium) Source connector: reads log and sends to Kafka
3) Kafka: connected to both conncetors via Kafka connect
4) (Debezium) Sink Connector: takes Kafka event and writes to sink DB
5) Sink

Why use Kafka

1) At least once message delivery (events should be handled idempotently, which means duplicate messages have no effect beyond the first)
2) Asynchronous, so easy delivery to many consumers

Some Supported Source DBs

- MongoDB
- MySQL
- PostgreSQL
- Cassandra

Supported Sink DBs: Any DB that works with JDBC (Java Database Connectivity)

- e.g. MySQL, PostgreSQL, Cassandra, HBase (via Apache Phoenix), MongoDB

**Derived Data** - new information created by processing and combining existing raw data sets.

Use Cases

1) Move data from write-heavy DB to read-heavy DB for efficient retrieval (e.g. derived data)
2) Cache consistency
3) Streaming queries for data windows
4) CQRS (e.g. transfer changes from write DB partitioned by field x to read DB partitioned by field y)
5) Avoiding the client writing to multiple DBs (which need to be kept in sync)

    - what if DB 2 fails?
    - with CDC, if a sink DB fails, the sink connector goes back to Kafka and replay the idempotent message

6) Microservice migration (i.e. start with microservice handling reads, set up CDC from monolith to microservice, switch writes to be handled by microservice eventually)

Question: by using Kafka with CDC and multiple writes to a particular row, how do we ensure that the sink gets the most recent change?

-  I'm assuming there is functionality which handles this to guarantee proper ordering???

### DB Technologies

| Technology | Uses LSM Tree | Uses B-Tree | Database Type | Write Type       | Consistency |
| ---------- | ------------- | ----------- | ------------- | ---------------- | ----------- |
| PostgreSQL | ❌            | ✅         | SQL           |                  |             |
| MongoDB    | ❌            | ✅         | Document Store   |               |             |
| Cassandra  | ✅            | ❌         | Wide Column Store |              |             |
| HBase      | ✅            | ❌         | Wide Column Store |              |             |
| DynamoDB   | ✅            | ❌         | Key-Value Store   |              |             |

### Techniques for Improving Performance

1) Pre-cache service
2) Cache
3) Write-back cache
4) Multi-leader / leaderless write

## Questions to Answer

- What is single leader / multi-leader / leaderless write?
- Difference between partition vs sharding?
- Predicate locks
- log-based message broker example
- hdfs + spark vs flink vs spark streaming
- idempotency key vs 2-phase commit
- write-ahead log
- What is Flink?
- Cassandra uses leaderless write?
- 2 types of graph DB: native vs non-native??
- Orchestrator?
- AWS Steps for Orchestration?
- CDC with DB triggers?
- SNS Notification?
- OLAP?
- AWS SQS or SNS
- AWS DMS for CDC?
- table for
    - rows: DB technology
    - columns: LSM, B-tree, DB type, replication type, consistency (and why) etc
- key-value store vs document-store
- why use a wide column store vs document store
- CQRS

## Sources

1) https://shahriar.svbtle.com/Understanding-writethrough-writearound-and-writeback-caching-with-python
2) https://www.postgresql.org/docs/current/indexes-types.html
3) https://www.reddit.com/r/databasedevelopment/comments/187cp1g/write_throughput_differences_in_btree_vs_lsmtree/
4) LSM Tree - Jordan has no life: https://www.youtube.com/watch?v=ciGAVER_erw
5) https://www.postgresql.org/docs/current/hash-index.html?utm_source=chatgpt.com
6) Debezium - Jordan Has No Life: https://www.youtube.com/watch?v=6VbRlQ0rL3I