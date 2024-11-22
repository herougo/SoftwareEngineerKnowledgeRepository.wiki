## Unsorted

### Pre-cache (Technique)

- When you need to say view a feed, you can pre-cache those feeds using a pre-caching service

### Hashing Collision Resolution

- **linear probing**: when inserting, we use the hash to go to an index, then sequentially scan the cells until we find the next available cell and insert the key-value pair. Similarly, to find a an element, we use the hash, then linearly scan cells until we find the matching key.
  - Cons
    - ???
- **Chaining**: each cell has a linked list (chain) of elements, whose key's hash maps to that cell.
  - "DBs can't implement" linked lists

