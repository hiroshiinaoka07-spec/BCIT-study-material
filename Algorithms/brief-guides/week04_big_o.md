# Week 4 — Big O

Big O is an upper bound on how cost grows with n. Usually the worst case. It ignores the machine.

## Two rules

1. Drop constants: O(3n) is O(n).
2. Drop lower terms: O(n² + n + 7) is O(n²).

## Combining

- **Sequential blocks add**, then keep the biggest. O(n) followed by O(n²) is O(n²).
- **Nested blocks multiply**. A loop over n with an O(n) body is O(n²).
- A counter that goes up or down by 1 gives O(n). A counter that doubles or halves gives O(log n).
- `for i in range(3)` is constant, not n.

## Ladder (fast to slow)

O(1), then O(log n), then O(n), then O(n log n), then O(n²), then O(2ⁿ), then O(n!).

If n gets k times bigger, linear work goes up k times, quadratic k² times, and log adds about one step per doubling.

## Python costs to memorize

| O(1) | O(n) | Other |
| --- | --- | --- |
| `lst[i]`, `len(lst)` | `x in lst`, `lst.index(x)`, `lst.count(x)` | `sort` / `sorted`: O(n log n) |
| `append`, `pop()` | `insert(0, x)`, `pop(0)` | slice `lst[a:b]`: O(b − a) |
| `x in set`, `d[key]` | `max`, `min`, `sum` | `s += c` in a loop: O(n²) total |
| deque `appendleft` / `popleft` | | |

Traps:

- `lst[i]` is O(1). `lst.index(x)` is O(n). Same word, opposite cost.
- `x in lst` inside a loop is O(n²). Switch to a set and it is O(n).
- `insert(0, x)` in a loop is O(n²), even if the rest of the function is O(n).
- Build strings with `"".join(parts)`, not `+=`.

## How to answer a quiz question

1. Find n.
2. Write the cost next to every line, including hidden scans (`in`, slicing, `sorted`).
3. Multiply nested loops. Add sequential ones.
4. Drop constants and lower terms. Circle the answer.

The sheet says the final answer alone is not enough. Show the line costs.

```python
def f(lst):
    total = 0                  # O(1)
    for x in lst:              # n times
        total += x             # O(1)       -> O(n)
    for i in range(len(lst)):  # n times
        lst.insert(0, i)       # O(n) each  -> O(n²)
    return total               # total: O(n + n²) = O(n²)
```

## Quick check

1. n becomes 8 times bigger. How much more work for an O(n²) algorithm?
2. Two loops over `data`, one after the other. Big O?
3. `for x in lst: sorted(lst)`. Big O?

<details><summary>Answers</summary>

1. 64 times.
2. O(n).
3. O(n² log n).

</details>
