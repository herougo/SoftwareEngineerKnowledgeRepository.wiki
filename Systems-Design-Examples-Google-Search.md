Source:

- https://www.youtube.com/watch?v=0LTXCcVRQi0

Requirements

- user enters a search query and receives title-descriptions-url triples of relevant sites
- need to query by
  - url
  - hash
  - word

Database math

- 2 trillion pages
- 2 MB page size on average
- updated every 10 days
- (calculation)

Search Engine Notes

- use BLOB for html
  - 200 PB of storage for html
  - including the data in the DB could compromise performance
- use index for hash

Crawler Side Notes

- robots.txt cache
- URL frontier
  - implement priority and politeness (not spamming one website)
  - priority solution: queue for each priority, then choose a random queue to get from weighted by priority
