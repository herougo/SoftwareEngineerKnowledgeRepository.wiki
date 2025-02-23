## Table of Contents

(checkbox indicates whether the video learnings have been translated into questions in notes)

- [x] [Exponent Video: Design Tiktok](https://github.com/herougo/SoftwareEngineerKnowledgeRepository/wiki/Systems-Design-Article-Video-Notes#exponent-video-design-tiktok)
- [x] [1: Design TinyURL + Pastebin - Jordan Has No Life](https://github.com/herougo/SoftwareEngineerKnowledgeRepository/wiki/Systems-Design-Article-Video-Notes#1-design-tinyurl--pastebin---jordan-has-no-life)
- [x] [2: Instagram + Twitter + Facebook + Reddit - Jordan Has No Life](https://github.com/herougo/SoftwareEngineerKnowledgeRepository/wiki/Systems-Design-Article-Video-Notes#2-instagram--twitter--facebook--reddit---jordan-has-no-life)
- [x] [Exponent Video: Design a Distributed LRU Cache](https://github.com/herougo/SoftwareEngineerKnowledgeRepository/wiki/Systems-Design-Article-Video-Notes#exponent-video-design-a-distributed-lru-cache)

## Exponent Video: Design Tiktok

- source: https://www.youtube.com/watch?v=Z-0g_aJL5Fw

### Rough

- precache
- read-only db for get requests
- 10x traffic
- CDN
- load balancer
- db sharding

Update: these notes were kind of useless lol

## 1: Design TinyURL + Pastebin - Jordan Has No Life

- source: https://www.youtube.com/watch?v=5V6Lam8GZo4

### Rough

- hashing
  - probing vs chaining
- hash table db???
- multi-leader / leaderless write???
- speed up writes with a write back cache???
- partition vs sharding
- consistent hshing
- predicate locks - how???
- write to DB
- LSM tree ???
- B-tree ???
- write back, through, around???
- analytics
    - 10k clicks per minute -> simple increment is slow
    - log based vs in-memory message broker
    - hdfs + spark vs flink vs spark streaming
    - idempotency key vs 2-phase commit???

## 2: Instagram + Twitter + Facebook + Reddit - Jordan Has No Life

source: https://www.youtube.com/watch?v=S2y9_XYOZsg

### Rough

- 2 tables followers and following
- derived data change data capture
  - instead of two-phase commit
- Kafka is fault tolerant because it's replicated
- Flink???
- (how to write to 2 tables)
- Cassandra uses leaderless write???
- partition based on userid
- hash range partitioning
- (how does the news feed work??)
- some users have millions of followers
  - too many caches to update per post
    - hybrid solution: use popular posts caches
- (how does the hybrid solution finally work?? 25:30)
- 2 types of graph DB: native vs non-native??
- DFS: implement with SQL indexed dfs column (aa, aaa, ab, etc)

## Exponent Video: Design a Distributed LRU Cache

source: https://www.youtube.com/watch?v=lZ5QuFLCVn0

Functional Requirements

- users can insert/retrieve data

Non-functional Requirements

- High Availability
- Highly Scalable
- High Performance

API Design

- insert(key, value)
- retrieve(key)

Assuming 1 machine

- implement a doubly linked list
- (implement LRU)

Scale to distributed

- shard caching services based on key
- use Zookeeper so calling service knows which cache machine to call
- read replication to help with availability