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

#### Log-Structured Merge-tree (LSM tree)

- primarily used in NoSQL (e.g. Apache Cassandra, MongoDB)
- optimized for WRITES
  - Why???

### DB Technologies

#### NoSQL: Apache Cassandra

- Wide column store (i.e. nested column structure)

#### NoSQL: MongoDB

- document store (json objects)

### Techniques for Improving Performance

1) Pre-cache service
2) Cache
3) Write-back cache
4) Multi-leader / leaderless write

## Questions to Answer

- What is an LSM tree?
- Why is it good for WRITES?
- What does PostgreSQL implement for collision resolution in hash-based indices?
- What is multi-leader / leaderless write?
- Difference between partition vs sharding?
- Predicate locks
- log-based message broker example
- hdfs + spark vs flink vs spark streaming
- idempotency key vs 2-phase commit
- write-ahead log
- What is "derived data change data capture"?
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

## Sources

1) https://shahriar.svbtle.com/Understanding-writethrough-writearound-and-writeback-caching-with-python
2) https://www.postgresql.org/docs/current/indexes-types.html
3) https://www.reddit.com/r/databasedevelopment/comments/187cp1g/write_throughput_differences_in_btree_vs_lsmtree/