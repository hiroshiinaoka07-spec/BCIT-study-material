# Week 6 — Stacks, queues, trees, traversals

## Stack and queue

| | Stack | Queue |
| --- | --- | --- |
| Order | LIFO (last in, first out) | FIFO (first in, first out) |
| Ops | `push`, `pop`, `peek` | `enqueue`, `dequeue`, `front` |
| Python | list `append` + `pop()` | `collections.deque`: `append` + `popleft()` |
| Traversal | DFS | BFS |

All ops are O(1), except a list used as a queue: `pop(0)` is O(n) because everything shifts. Use `deque`.

Trace quizzes: write the container after every operation, and keep a note of which end is the top or the front.

```text
push 1, push 2, push 3, pop -> 3, push 4, pop -> 4, pop -> 2     left: [1]
```

## Tree words

| Word | Meaning |
| --- | --- |
| Root | No parent |
| Leaf | No children |
| Depth of a node | Edges **up** to the root. Root is 0 |
| Height of a node | Edges **down** to its furthest leaf. A leaf is 0 |
| Height of the tree | Height of the root, which is also the max depth |

A node's height is about that node's subtree, not the whole tree.

## Traversals

| Name | Order |
| --- | --- |
| Pre-order | node, then children (left to right) |
| In-order (binary only) | left, node, right |
| Post-order | children, then node |
| BFS / level order | level by level, left to right |

Every traversal is O(N).

Iterative DFS uses a stack. **Push children in reverse** so the leftmost child pops first. For a binary tree that means pushing right, then left.

BFS uses a queue. `popleft`, then append the children left to right.

## The lab tree

```text
            A
         /  |  \
        B   C   D
       / \      |
      E   F     G
         / \   / \
        H   I J   K
```

- DFS (pre-order): **A B E F H I C D G J K**
- BFS: **A B C D E F G H I J K**
- Height of A: 3. Leaves: E, H, I, C, J, K (6).

## Lab methods (no recursion)

```python
def valuesDFS(self):
    result, stack = [], [self]
    while stack:
        node = stack.pop()
        result.append(node.val)
        for child in reversed(node.children):
            stack.append(child)
    return result

def valuesBFS(self):
    result, queue = [], deque([self])
    while queue:
        node = queue.popleft()
        result.append(node.val)
        queue.extend(node.children)
    return result
```

- Carry `(node, depth)` pairs for `height`, `valuesAtDepth`, and `countAtEachDepth`.
- Carry `(node, path)` for `pathTo`.
- `findShallowest` must be BFS. The first match BFS hits is the closest to the root. In an unweighted graph, the first time BFS reaches a node it has used the fewest edges.

## Practice (from the self-test page)

Write out the tree words from memory, then check. Make a tree with 10 to 20 nodes and uneven branching, then write all five traversals. Pick nodes and find their depth and height.

## Quick check

1. In the lab tree, what are F's depth and height?
2. Why is `pop(0)` a bad dequeue?

<details><summary>Answers</summary>

1. Depth 2, height 1.
2. It shifts every element, so it costs O(n). `deque.popleft()` is O(1).

</details>
