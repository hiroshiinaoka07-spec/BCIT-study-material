# Week 9 — More recursion

Same theory as week 7. Two things are new:

1. More than one recursive call in one case.
2. You have to **use the return values**.

## Two calls: the ruler

```python
def ruler(n):
    if n == 0:
        return
    ruler(n - 1)
    print('-' * n)
    ruler(n - 1)
```

`ruler(3)` prints these dash counts: `1 2 1 3 1 2 1`. A ruler of n is the ruler of n − 1, then a line of n dashes, then the ruler of n − 1 again.

## A variable number of calls: tree DFS

```python
def dfs_pre_order(self):
    print(self.value)               # self first
    for child in self.children:
        child.dfs_pre_order()

def dfs_post_order(self):
    for child in self.children:
        child.dfs_post_order()
    print(self.value)               # self last
```

There is no `if`, but there is still a base case. A leaf's loop runs zero times. Make sure the loop calls the **same** method it is inside.

Example tree:

```text
        8
    3       10
  1   6       14
     4  7    13
```

| Order | Visit order |
| --- | --- |
| Pre-order | 8 3 1 6 4 7 10 14 13 |
| Post-order | 1 4 7 6 3 13 14 10 8 |

Recursive post-order is the one that is actually easier than the loop version.

## Use the return value

```python
def size(self):
    total = 1
    for child in self.children:
        total += child.size()      # child.size() on its own line returns 1 for the whole tree
    return total
```

`root.size()` is 9. A leaf returns 1. A parent returns 1 plus the sizes of its children.

Lab methods have the same shape. A leaf answers right away. A parent asks each child and combines:

| Method | Combine |
| --- | --- |
| `count_leaves` | add the children's counts (a leaf returns 1) |
| `height` | max of the children's heights, + 1 (a leaf returns 0) |
| `postorder_values` | concatenate the children's lists, then add self |
| `find_path` | return the first child's result that is not `None` |

## Lists: divide and conquer

```python
def list_sum_d_and_c(lst):
    if lst == []:
        return 0
    if len(lst) == 1:
        return lst[0]
    mid = len(lst) // 2
    return list_sum_d_and_c(lst[:mid]) + list_sum_d_and_c(lst[mid:])
```

1. Pick the smaller problems (on a list you choose the split; on a tree you are given the children).
2. Recurse.
3. Combine.

`list_length_d_and_c` has the same shape. Slicing makes a new list every time.

Other split patterns: `values[1:]` is "everything after the first item." `is_sorted_split` checks that both halves are sorted **and** that the left half's last item is no bigger than the right half's first item.

## Likely quiz items

- A stack-frame trace of a recursive call.
- Ruler output.
- Pre-order vs post-order on a tree.
- A "use the return value" function, possibly a new one.

## Quick check

1. On the example tree, what are the leaf count and the height?
2. What does the broken `size` (return value ignored) return for the root?

<details><summary>Answers</summary>

1. 4 leaves (1, 4, 7, 13). Height 3.
2. 1.

</details>
