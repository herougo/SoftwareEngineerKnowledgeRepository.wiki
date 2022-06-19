(WIP)

- load balancer
- sharding

### Consistent Hashing

Source:

- https://www.toptal.com/big-data/consistent-hashing

Suppose you are implementing a short URL service and you need a way to lookup an actual URL given a short URL. To do this, you want to implement a load balancer and distribute calls to N servers. The traditional way is to use a hashing function on the short URL and take the remainder of the hash modulo N. These URL key-value pairs are sharded over the machines so once you find the right machine, you can look it up on that machine. However, what happens when you add or remove a server (N changes)? The hash modulo N changes in almost all cases, so you would need to migrate almost all key-value pairs to different servers.

**Initial Idea**: Consider a circular array of size M (where M is always larger than the number of servers). Compute the hash of each server id to map the servers onto the circular array. When an incoming call comes, compute the hash and find the remainder modulo M. Find the nearest server in a clockwise fashion and pass the call to that server.

**Problem with this approach**: This may lead to unbalanced server loads. 

**Solution (Consistent Hashing)**: Use k (k known as the weight) hashing functions, which are used on the keys of each server. We have kN entries on our circular array. Note that when we add or remove a server, we only need to remap a small portion of the key-value pairs and the rest remain unchanged. Furthermore, with more hashing functions, it is expected that the load is more balanced.

Note: in the case of collisions (e.g. hash function 3 Modulo M for server 1 matches hash function 4 modulo M for server 2), we can instead map hashes to an angle  floats on a circle and use a BST to organize them. We can query the BST to find the "next clockwise server".