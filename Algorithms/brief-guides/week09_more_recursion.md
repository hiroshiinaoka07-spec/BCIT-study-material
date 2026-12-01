# Week 9 — More recursion

**Midterm depth:** this came after the midterm. Expect the final to ask about it the way the midterm asked about loops. That means a short trace, a "design a tree method" question (Q7, but recursive), and "use the return value" correctly.

Two things are new since week 7:

- More than one recursive call in a case.
- **Combining the return values.**

## Several calls: the ruler

```python
def ruler(n):
    if n == 0:
        return
    ruler(n - 1)
    print('-' * n)
    ruler(n - 1)
```

`ruler(3)` prints these dash counts: `1 2 1 3 1 2 1`.

## A variable number of calls: trees

```python
def dfs_pre_order(self):
    print(self.value)               # node first
    for child in self.children:
        child.dfs_pre_order()

def dfs_post_order(self):
    for child in self.children:
        child.dfs_post_order()
    print(self.value)               # node last
```

The base case is "this node is a leaf." The loop runs zero times, so you don't need an `if`.

## Use the return value

```python
def size(self):
    total = 1
    for child in self.children:
        total += child.size()       # calling child.size() and ignoring it -> returns 1
    return total
```

| Method | Leaf returns | Parent combines |
| --- | --- | --- |
| `size` | 1 | 1 + the sum of the children |
| `count_leaves` | 1 | the sum of the children |
| `height` | 0 | 1 + the max of the children |
| `postorder_values` | `[value]` | the children's lists joined, + `[value]` |
| `find_*` | match or `None` | the first child result that is not `None` |

Lists (divide and conquer): split with slices, recurse on both halves, combine. `list_sum(lst[:mid]) + list_sum(lst[mid:])`.

## Midterm-style practice

Use the week 6 practice tree:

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

**1. Design (recursive).** Write `find_parent(self, targetNode)` recursively. It returns the parent, or `None` if `targetNode` is `self` or is not in the tree.

**2. Design.** Write `count_one_child(self)`, which counts the nodes that have exactly one child. What does it return for R?

**3. Trace.** What does `list_max([3, 9, 2, 7])` return? How many calls are made in total?

```python
def list_max(lst):
    if len(lst) == 1:
        return lst[0]
    mid = len(lst) // 2
    left = list_max(lst[:mid])
    right = list_max(lst[mid:])
    return left if left >= right else right
```

<details><summary>Answers</summary>

1.

```python
def find_parent(self, targetNode):
    for child in self.children:
        if child == targetNode:
            return self
        found = child.find_parent(targetNode)
        if found is not None:
            return found
    return None
```

The `if found is not None` check is the "use the return value" part. Returning `child.find_parent(...)` directly would stop after the first child.

2.

```python
def count_one_child(self):
    total = 1 if len(self.children) == 1 else 0
    for child in self.children:
        total += child.count_one_child()
    return total
```

It returns 3 for R (W, Y, and U).

3. It returns 9. There are 7 calls: `[3, 9, 2, 7]`, `[3, 9]`, `[2, 7]`, and four single-element calls.

</details>
