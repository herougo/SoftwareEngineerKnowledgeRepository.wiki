## Table of Contents

(checkbox indicates whether the video learnings have been translated into notes)

- [x] [Exponent Video: Design Tiktok](https://github.com/herougo/SoftwareEngineerKnowledgeRepository/wiki/Systems-Design-Article-Video-Notes#exponent-video-design-tiktok)
- [ ] [1: Design TinyURL + Pastebin - Jordan Has No Life](https://github.com/herougo/SoftwareEngineerKnowledgeRepository/wiki/Systems-Design-Article-Video-Notes#1-design-tinyurl--pastebin---jordan-has-no-life)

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

