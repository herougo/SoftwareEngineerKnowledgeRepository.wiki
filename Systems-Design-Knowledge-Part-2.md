## Expansions on Previous Knowledge

### What is the difference between partitioning vs sharding?

**Partitioning** - splitting up a table into subtables within one DB instance

**Sharding** - splitting up a table onto multiple DB instances (according to AWS)

From hazelcast,

- Sharding and partitioning are both about breaking up a large data set into smaller subsets. The difference is that sharding implies the data is spread across multiple computers while partitioning does not. Partitioning is about grouping subsets of data within a single database instance. In many cases, the terms sharding and partitioning are even used synonymously, especially when preceded by the terms “horizontal” and “vertical.” Thus, “horizontal sharding” and “horizontal partitioning” can mean the same thing.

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

### Storing Chunks for Processing

| Comparison | HDFS | S3 |
| ---------- | ---- | -- |
| Data Locality | Better | Worse |
| Cost (Money) | Expensive | Cheap |

### Two-Phase Commit

**Two-Phase Commit** - see the diagram

![Two-Phase Commit typical procedure](https://upload.wikimedia.org/wikipedia/commons/8/86/Two_phase_commit_seq_diagram_success_01.png)

The protocol assumes that:

1) there is stable storage at each node with a write-ahead log,
2) no node crashes forever,
3) the data in the write-ahead log is never lost or corrupted in a crash, and
4) any two nodes can communicate with each other.

Disadvantages
1) **Blocking**: The greatest disadvantage of the two-phase commit protocol is that it is a blocking protocol.
2) **Brittle WRT Co-ordinator**: If the coordinator fails permanently, some participants will never resolve their transactions: After a participant has sent an agreement message as a response to the commit-request message from the coordinator, it will block until a commit or rollback is received.
3) **Receiver Failure**: Transaction can't commit, so coordinator needs to send it messages forever until it comes back up.

### Idempotency Key

**Idempotency Key** - a unique key for each transaction, so that when a server sees a duplicate key, it can skip that transaction.

### ZooKeeper

**Coordination Service** - key-value store that allows us to store the following data in a reliable way

- IPs for servers and databases
- replication schema (who is the leader, etc)
- partition breakdown (what nodes have what partitions)

**ZooKeeper** - a popular coordination service

Example: Read replication with leader and 2 followers

- What if a follower is behind?
    1) Slow Solution: Always read from the leader
    2) Better Solution: Write SYNC keyword into the log of changes, and only return the read once the SYNC has been processed
        - Question: Doesn't this slow things down???

### Event Sourcing

**Event Sourcing** - instead of writing to the DB, send a write event which eventually gets sent to a consumer which writes to the DB.

Question: Is this not fault tolerant?

- Kafka is very fault tolerant (see the Kafka section).

Question: Won't this lead to a growing backlog of unwritten changes to the DB?

- ChatGPT:
    - Yes, if not configured correctly to scale, this can happen.
    - You an handle this problem with different approaches
        - more consumers processing in parallel
        - grouping multiple events into a single DB transaction
        - (others)

Benefits

- ???


### Message Brokers

**Event-driven architecture** - uses events to trigger and communicate between services.

We have the following

1) Producers (of events)
2) Consumers (of events)

Instead of maintaining P producers and and C Consumers (PC connections), have a message broker as a middleman between P producers and C consumers (P+C connections).

If you have > 1 consumer, the events may not be consumed in the order they are produced.

**Backpressure** - when the progress of turning that input to output is resisted in some way. In most cases that resistance is computational speed — trouble computing the output as fast as the input comes in — so that’s by far the easiest way to look at it.

Question: How exactly does a message broker receive and send events, and acknowledge that the sending was successful?

- ???

Types of message brokers

1) **In-memory message brokers**: RabbitMQ, Amazon SQS

    - use round robin to pass events along

2) **Log-based message brokers**: Kafka

    - Message queue entries stored seqentially on disk (and not deleted when done with them)
        - Also store a "consumer i pointer", which points to the current message of consumer i
        - "Consumer i  pointers" can only increment. Thus, with one consumer, you have events processed in order.

Message Broker Use Cases

1) In-Memory: Want maximum throughput, order of events doesn't matter

    - Users posting videos to YouTube and they want to encode them
    - Users posting tweets that will be sent to "news feed caches" of followers

2) Log-based: Want all items in queue to be handled by 1 consumer, in order, ability to replay

    - sensor metrics (i.e. average over last 20)
    - each write from a database that we will put in a search index
        - Why is this better for log-based?
            - prevent event deletion

What has higher throughput? RabbitMQ or Kafka? AWS says Kafka is faster, so why would we want RabbitMQ?

- Kafka has better throughput because it was designed for throughput.
- RabbitMQ is designed for complex message distributions (i.e. rule-based message distribution to consumers)
- RabbitMQ has low latency because of it's in-memory

#### RabbitMQ

???

#### Kafka

How Fault Tolerant is Kafka in practice?

| Failure Type | Fault Tolerance Mechanism | Outcome |
| ------------ | ------------------------- | ------- |
| Broker Crash | Replication + Leader Election | Zero data loss (with acks=all) |
| Consumer Crash | Offsets stored in Kafka | Consumers resume where they left off |
| Disk Failure | Replication | Zero data loss |

???

#### Kafka vs RabbitMQ Comparison

| Feature | RabbitMQ | Kafka |
| ------- | ----- | -------- |
| Horizontal Scaling | ??? | ✅ Yes |
Data Retention | Only while consumers are online | Configurable (days, weeks, forever) |
Message Ordering | Per queue | Per partition |
Throughput | Low-Medium | Very High 🔥 |
Exactly-Once Guarantees | No (only at-least-once) | Yes |
Replay Messages | ❌ | ✅ Built-in |
Operational Complexity | Simple | Complex (Zookeeper, partitions, etc.) |

### Stream Processing

**Stream processing** - a continuous method of ingesting, analyzing, and processing data as it is generated (as opposed to batch processing). 

Unlike traditional batch processing, where data is collected and processed in chunks, stream processing works on the data as it is produced in real time. Actionable insights are readily available within seconds or even milliseconds of data generation.

Stream Processing Use Cases

1) Metric/log time grouping and bucketing
2) Change Data Capture (CDC)
3) Event Sourcing

**Exactly Once Messaging Processing** - means

- event is processed at least once (fault tolerant brokers, some disk persistence and replication, consumer acknowledgements)
- event is not processed more than once: two-phase commit (bad) OR idempotence (preferred ASSUMING only 1 consumer sees the duplicate messages)

#### Stream-Stream Joins

Example

1) 2 producers
    - search term producer -> (user 22, phone case)
    - link clicked producer -> (user 22, "amazon.com")
2) 1 consumer for joining (keeps track of user data for a specified amount of time)

##### Stream-Table Joins

Example

1) 1 search term producer
2) demographics DB (producing via CDC)
3) In-Memory version of DB for consumer
4) Consumer

##### Table-Table Joins

Why do this?

- Let's say you have analytics which is based on a join and you want it to be up-to-date every minute. Simply re-running the query repeatedly would be slow.

Example

1) 2 Tables
2) 2 CDC (1 per table)
3) In-memory copies of each table

To partition, partition by the partition key.

##### Stream Joining Conclusions

In order to maximize performance, cache derived state in memory on the consumer.

BUT, this has issues.

1) Memory space issues

    - less space per consumer
    - we may need lots of partitioning and consumers

2) Fault tolerancy

    - consumer state is not fault tolerant (it's in memory)
    - A write ahead log isn't enough because other consumers can process more messages (while the failed consumer comes back) leading to inconsistency
        - What does this mean???

Solution: Apache Flink!

### Apache Flink

**Apache Flink** - a stream processing framework which allows for stateful processing of streams (e.g. handle data joins of streams of data and put results in a sink queue)

- guarantees each message only affects state once
- declarative
- fault tolerant

Example

- producer (P), 2 middle consumers (M1, M2), 1 final consumer (C)
- P sends messages to M1 and M2, which each send messages to C
- What if M2 dies after passing a message? It could be sent twice to C.

**Barrier Messages** - input messages that signal the consumer to back up its state (e.g. to S3) and pass the barrier message along to its output queue. 

Checkpointing only occurs when all input queue barrier messages are received (called **barrier alignment**).

- Why? 
    - Consistent snapshot across all streams

How is message duplication solved with Flink?

    - Kafka idempotency and barrier alignment?

### DB Concurrency

**Phantom Read** - occurs when a transaction retrieves a set of rows twice and new rows are inserted into or removed from that set by another transaction that is committed in between                        

** Predicate Lock** - a concurrency lock preventing writing to all objects that satisfy a particular search condition (i.e. a SELECT statement).

### Write-ahead Log (WAL)

**write-ahead log** - append-only auxiliary disk-resident structure used for crash and transaction recovery. The changes are first recorded in the log, which must be written to stable storage, before the changes are written to the database.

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

### Multi-leader / Leaderless Replication

#### Multi-leader Replication

**Multi-leader Replication** - can write to 1 of multiple leaders, and the leaders propogate their changes to each other

- e.g. writes to North American leader DB, which propogates writes to Europe and Asia leaders

Topology Attempts

1) Circle (e.g. counterclockwise only propogation)

    - problem: if a machine dies

2) Star (i.e. middle propogates changes from itself and others to others)

    - problem: if the middle dies

3) All to All

    - problem: causal messages may be propogated out of order (e.g. leader 1 receives write A, leader 2 receives write B dependent on A, leader 3 receives B then A)

Problems

1) Keeping track of who needs to see what

    - solution: replication log

2) Writing Conflicts

    - solution attempt 1: send certain writes to a certain leader
    - solution attempt 2: last write wins based on
        - sender timestamp (BAD)
        - receiver timestamp (computer clocks may differ)
    - there isn't really a good solution for this!

#### Version Vectors

Example: Implementing a Counter

- 3 leaders in all to all leader topology
- use version vectors -> e.g. [2, 5, 4] which means 2 increments from leader 0, 5 increments from counter 1, etc
- version vectors v1 and v2 are not concurrent if `np.all(v1 >= v2) or np.all(v1 <= v2)`

We can use **version vectors** to determine concurrent changes!

Ways to store overlapping changes.

1) Store both: known as **store siblings** and user can decide which to keep later
2) Conflict-Free Replicated Data Types (CRDTs)

#### Conflict-Free Replicated Data Types (CRDTs)

Used in Redis caching

**Operational CRDT** - instead of sending the whole vector, just send the operation (e.g. increment, write user name is "James")

**State-Based CRDT** - send the CRDT and use a merge function that is

    - commutative: f(a,b) = f(b,a)
    - associative: f(a,f(b,c)) = f(f(a,b),c) -> means order does not matter
    - idempotent: f(a,b) = f(f(a,b),b)

**Gossip protocol** - nodes propogate to neighbours, who propogate to their neighbours, until eventually all nodes see the message

    - uses state-based CRDT

CRDT operation examples

- increment
- increment, decrement -> store increments and decrements version vectors
- set add & remove -> store adds and removes
    - caveat: how re-add an element after it is removed?
        - store tags with removes so if an (element, tag) pair is in the add but not the remove, it is not in the set

#### Leaderless Replication

Used in Cassandra

Example

- 3 servers
- write to server 1 and 2
- read from server 2 and 3
    - server 2 has a later version number, so it is chosen and server 3 is updated (read repair)

**Read repair** - process of updating a stale read

**Anti-Entropy** - writes propogating to other nodes

How can we QUICKLY tell which writes to send?

##### Merkle Tree

**Merkle tree** - "mostly" binary tree with leaves as the changes (and their hashes), and inner nodes being the hash of the children (see diagram).

![Merkle Tree Diagram](https://upload.wikimedia.org/wikipedia/commons/9/95/Hash_Tree.svg)

##### Quorum

**Quorum** - denotes the minimum number of nodes or processes required to reach a consensus on a specific action or decision to validate it (i.e. when W + R > N).

Problems

1) If you have 2 concurrent writes to say 3 servers, servers may disagree on which writes are the latest (i.e. version numbers).

2) If write to one server succeeds, but the other fails.

#### Questions

Isn't leaderless writing more work for the client to do since you're writing to multiple servers at once instead of 1?

| Strategy | Write Coordination | Write Throughput |
| -------- | ------------------ | ----------------------- |
| Single Leader | Minimal (writes to one server) | Moderate |
| Leaderless (Eventually Consistent) | Client sends to multiple nodes independently | High |
| Leaderless (Quorum-Based) | Client sends to N nodes and waits for W acknowledgments | Moderate |

- Leaderless systems trade simplicity on the server side for complexity on the client side.
- They only outperform leader-based systems when availability and partition tolerance are more important than consistency.
- You can tune the write quorum value (W) to be smaller and trade read performance for higher write performance


#### Replication Comparison

Replication Benefits

1) Durability
2) Throughput (multi-leader / leaderless spreads load among different servers)
3) Geography (write to your own data centre)

| Metric | Single Leader | Multi-Leader | Leaderless |
| ------ | ------------- | ------------ | ---------- |
| Write Conflicts | None | ⚠️ High     | ⚠️ High    |
| Write Throughput | Low | High         | Moderate   |
| Read Throughput | Higher | Higher     | Lower   |

### Graph Databases

**Native Graph DB** - a DB built from the ground up to handle graph-based data operations

**Non-Native Graph DB** - a wrapper built on an existing DB (e.g. SQL, NoSQL, etc) to implement graph operations (e.g. node neighbours, etc)

Examples of Native Graph DBs: Neo4j

Examples Where a Native Graph DB is Recommended:

- LinkedIn 2nd/3rd-degree connections
- Shortest path

### CQRS

**CQRS (Command Query Responsibility Segregation)** - a design pattern that segregates read and write operations for a data store into separate data models. This approach allows each model to be optimized independently and can improve the performance, scalability, and security of an application.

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

Debezium Supported Source DBs

- MongoDB
- MySQL
- PostgreSQL
- Cassandra

Debezium Supported Sink DBs: Any DB that works with JDBC (Java Database Connectivity)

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

### Column-Oriented Storage

**Column-Oriented Storage** - store each column together on disk (as opposed to row data together on disk)

The closer the data is on disk, the faster the retrieval

Advantages

- faster retrieval in some cases
- column compression
    - less data to send over the network
    - can store more data in cache

Disadvantages

- every column must have the same sort order
- each write needs to go to many places on disk (except for an LSM tree)

Use Cases

- analytics over a particular column

**Predicate Pushdown** - using data group-level metadata to optimize queries (e.g. skip sections of data if we want to filter grater than 50 and the maximum in the section is 45).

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
5) Sharding
6) Batching data together (e.g. send multiple shortURLs at a time to app from key generation service)

## Questions to Answer

- hdfs + spark vs flink vs spark streaming
- native graph database
    - What is an explicit example where graph DBs are needed?
    - index-free adjacency
- Orchestrator?
- AWS Steps for Orchestration?
- OLAP?
- AWS DMS for CDC?
- table for
    - rows: DB technology
    - columns: LSM, B-tree, DB type, replication type, consistency (and why) etc
- key-value store vs document-store
- can you horizontally scale RabbitMQ?

## Sources

1) https://shahriar.svbtle.com/Understanding-writethrough-writearound-and-writeback-caching-with-python
2) https://www.postgresql.org/docs/current/indexes-types.html
3) https://www.reddit.com/r/databasedevelopment/comments/187cp1g/write_throughput_differences_in_btree_vs_lsmtree/
4) LSM Tree - Jordan has no life: https://www.youtube.com/watch?v=ciGAVER_erw
5) https://www.postgresql.org/docs/current/hash-index.html?utm_source=chatgpt.com
6) Debezium - Jordan Has No Life: https://www.youtube.com/watch?v=6VbRlQ0rL3I
7) Stream Processing - Jordan Has No Life: https://www.youtube.com/watch?v=7PjPhgCoT9c
8) Kafka vs RabbitMQ - Jordan Has No Life: https://www.youtube.com/watch?v=_5mu7lZz5X4
9) https://www.openlogic.com/blog/kafka-vs-rabbitmq
10) https://aws.amazon.com/compare/the-difference-between-rabbitmq-and-kafka/
11) ZooKeeper - Jordan Has No Life: https://www.youtube.com/watch?v=F06tdYgcz_A
12) https://aws.amazon.com/blogs/database/sharding-with-amazon-relational-database-service/
13) https://hazelcast.com/foundations/distributed-computing/sharding/
14) (Replication videos by Jordan Has No Life)
15) https://en.wikipedia.org/wiki/Write-ahead_logging
16) https://medium.com/@jayphelps/backpressure-explained-the-flow-of-data-through-software-2350b3e77ce7
17) Graph DBs - Jordan Has No Life: https://www.youtube.com/watch?v=Sdw_D-Gllac
18) Youtube/Netflix - Jordan Has No Life: https://www.youtube.com/watch?v=43bB7oSn190
19) Column-Oriented Storage - Jordan Has No Life: https://www.youtube.com/watch?v=Zt7rqtJ3uWA