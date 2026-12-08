# Week 4 — Big O

**Midterm depth:**

- Q4: annotate every line of a 5-deep loop nest and combine from the **inside out**. A bare answer earned zero.
- Q9: explain why a slicing binary search is slow, and give its real Big O.

The skill is showing the work, plus knowing what Python operations really cost.

## Rules

- Drop constants (O(3n) is O(n)) and lower terms (O(n² + n) is O(n²)).
- **Nested blocks multiply. Sequential blocks add**, and the biggest one wins.
- A counter that goes ±1 per step runs n times. A counter that halves or doubles runs log n times.
- `range(3)` is a constant, so it counts as 1.

## Costs to memorize

| O(1) | O(n) | Other |
| --- | --- | --- |
| `len(x)` (**not** linear; people lost marks on this) | `x in lst`, `lst.index(x)` | `sorted`, `.sort`: O(n log n) |
| `lst[i]`, `lst[i][j][k]` | `insert(0, x)`, `pop(0)` | slice `lst[a:b]`: O(b − a), because it copies |
| `append`, `pop()` | `max`, `min`, `sum` | |
| `x in set`, `d[key]` | | |

## The Q4 method

1. Write a cost next to **every** line: 1 for plain statements, or the repeat count next to each loop header.
2. Start at the innermost loop: its count × its body's cost.
3. Move out one loop at a time. Multiply at every level.
4. At the top level, add the sequential blocks and keep the biggest.

Do not pair up loops across the nesting (for example, combining the 2nd and 4th loops first). It has to go inside out.

```python
def f(lst):
    n = len(lst)                 # 1
    total = 0                    # 1
    for i in range(n):           # n
        j = n                    # 1
        while j > 1:             # log n
            j = j // 2           # 1
            total += lst[i]      # 1      while: log n · 1 = log n
                                 #        for:   n · log n = n log n
    for x in lst:                # n
        if x in lst:             # n      (scan!)
            total += 1           # 1      for: n · n = n²
    return total                 # 1
# 1 + 1 + n log n + n² + 1  ->  O(n²)
```

## Slices inside a loop (Q9)

Count the iterations and the work per iteration separately.

- A binary search that does `data = data[mid + 1:]` still loops about log n times. Its `count` grows by about 1 each time n doubles.
- But each slice copies half of what is left: n/2 + n/4 + … ≈ n. Total **O(n)**.
- The slices are the problem, not the number of iterations.

## Midterm-style practice

Annotate and give the worst-case Big O.

```python
def pairs_close(nums):
    nums.sort()
    n = len(nums)
    count = 0
    for i in range(n):
        for j in range(i + 1, n):
            if nums[j] - nums[i] < 3:
                count += 1
    return count
```

<details><summary>Answer</summary>

- `nums.sort()`: n log n.
- `n = len(nums)` and `count = 0`: 1 each.
- Outer loop: n.
- Inner loop: up to n − 1, which is O(n).
- `if` and `+=`: 1 each.
- Inner: n · 1 = n. Outer: n · n = n².
- Sequential: n log n + 1 + n² + 1. The biggest wins: **O(n²)**.

</details>
