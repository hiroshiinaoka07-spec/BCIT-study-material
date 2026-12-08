# Week 6 — Stacks, queues, trees, traversals

**Midterm depth:**

- Q2: six vocabulary questions on one tree.
- Q7: design an **iterative** tree search (`find_parent`).
- Q10: add up to two attributes per node so that `findLeaves()` runs in O(k), where k is the number of leaves.

All three are "write a traversal you can do in your sleep, then add one idea."

## Stack and queue

| | Stack | Queue |
| --- | --- | --- |
| Order | LIFO | FIFO |
| Python | list `append` + `pop()` | `deque`: `append` + `popleft()` |
| Traversal | DFS | BFS |

`list.pop(0)` works as a dequeue but costs O(n). Use `deque.popleft()`, which is O(1).

## Tree vocabulary (Q2)

| Word | Meaning |
| --- | --- |
| Root / leaf | No parent / no children |
| Parent, child, sibling | Siblings share a parent. A node is not its own sibling |
| Ancestors | Parent, grandparent, … up to the root (he accepted with or without the node itself) |
| Descendants / subtree | The node plus everything below it. The subtree size counts the node |
| Depth of a node | Edges **up** to the root. The root is 0 |
| Height of a node (or subtree) | Edges on the longest path **down** to a leaf. A leaf is 0 |
| Height of the tree | Height of the root |

## Traversals

Every node is visited once, so it is O(N).

- **Pre-order DFS:** stack. Pop, visit, push children **reversed** so the leftmost child is popped next.
- **BFS:** queue. Popleft, visit, append children left to right.

Leaves in BFS order are not "left to right across the bottom." They come out level by level. The midterm tree's BFS leaves are `E H J P Q O M`.

```python
def preorder(self):
    out, stack = [], [self]
    while stack:
        node = stack.pop()
        out.append(node.value)
        for child in reversed(node.children):
            stack.append(child)
    return out
```

## Design patterns from the midterm

- **Find something about a node, given the node itself (Q7).** Traverse, and test each **child** against the target (`child == targetNode`). When it matches, the current node is the parent. Compare nodes, not `.value`.
- **Need extra info per node?** Push pairs, such as `(node, depth)` or `(node, path)`.
- **Make a repeated query fast (Q10).** During one O(n) traversal, thread a **linked list** through the nodes you care about, using new attributes (`first_leaf`, `next_leaf`). Later queries just walk that chain. Full solution in week 8.

## Midterm-style practice

```text
            R
         /  |  \
        S   T   U
       / \      |
      V   W     X
          |    / \
          Y   P   Q
          |
          Z
```

**1.** Give the leaves, depth of Y, height of the subtree at S, ancestors of Z, size of the subtree at U, siblings of S, and the BFS order.

**2. Design (iterative).** Write `depth_of(self, targetNode)`. It returns the depth of `targetNode` measured from `self`, or `None` if `targetNode` is not in the tree.

<details><summary>Answers</summary>

1. Leaves V, Z, T, P, Q. Depth of Y: 3. Height at S: 3 (S, W, Y, Z). Ancestors of Z: R, S, W, Y. Subtree at U: 4. Siblings of S: T, U. BFS: R S T U V W X Y P Q Z.

2.

```python
def depth_of(self, targetNode):
    stack = [(self, 0)]
    while stack:
        node, depth = stack.pop()
        if node == targetNode:
            return depth
        for child in node.children:
            stack.append((child, depth + 1))
    return None
```

</details>
