## Coin-Tree Problem (Google)

source: https://www.careercup.com/question?id=5684991594332160

Given a tree with n nodes. Each node has k coins, where 0 <= k <= n . There are total n coins on the tree. The goal is to move the coins such that each node has exactly one coin. What's the minimum moves required? Each move can only move one coin to an adjacent node.

## Solution

### Observations

Note the following:

- since we have a tree, any path between 2 nodes is unique and any cut creates 2 connected components
- any abundance in one child tree must pass through the current node to make it to a child with a deficit

### Solution Idea 1

- we can separate the child trees into 2 groups abundance and deficit
- we look through the abundance child trees first, then carry down the abundance to the deficit trees
- this was my first solution, but ends up being long and complicated

### Solution Idea 2

- key insight: what if we pass negative coins up the tree for deficits?
  - All coins must pass through the current node to make it to a deficit child tree
  - A negative coin passed up to the current node, would behave the same as passing down regular coins from the current node to where they are needed
- at the end, when we recurse, we return the deficit/abundance of coins (with respect to the node count)
  - this value represents the number of regular/negative coins that need to be passed between the current node and the child tree we already looked at
  - the moves this takes corresponds to the absolute value of this value

### Example

```python
tree = TreeNode(0, [TreeNode(3), TreeNode(0)])
```
recursion return results

- left child: return 2 (abundance)
- right child: return -1 (deficit)
- root node: return (2 + -1) + (0 - 1) = 0 (expected 0 since this is the root)
  - we add 0 (root value) and subtract 1 because the node needs a coin

### Solution

```python
class TreeNode:
    def __init__(self, val, children=None, metadata=None):
        self.val = val
        self.children = children or []
        self.metadata = metadata or {}

tree = TreeNode(
    0,
    [
        TreeNode(3, []),
        TreeNode(0, [])
    ]
)

MOVES = 0

def min_coin_moves(tree):
    global MOVES
    MOVES= 0
    traverse(tree)
    return MOVES

def traverse(tmp):
    global MOVES
    ret = 0
    for n in tmp.children:
        t = traverse(n)
        ret += t
        MOVES += abs(t)
    ret += tmp.val - 1
    return ret

```
