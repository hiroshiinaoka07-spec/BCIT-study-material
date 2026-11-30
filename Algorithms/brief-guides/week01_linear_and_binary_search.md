# Week 1 — Linear search, binary search, tracing

## Linear search (O(n))

```python
def linear_search(arr, target):
    for i in range(len(arr)):
        if arr[i] == target:
            return i
    return -1          # AFTER the loop, never in an else
```

An `else: return -1` inside the loop quits on the first mismatch.

| Variant | Trick | Missing target returns |
| --- | --- | --- |
| First occurrence | return on first match | `-1` |
| Last occurrence | `range(len(arr) - 1, -1, -1)`, or walk forward and overwrite a tracker | `-1` |
| All occurrences | append each matching index | `[]` |
| Min / max index | start `min_idx = 0`; `<` keeps the first tie | `-1` if empty |
| Dict / object | `student["grade"] >= 60` | `None` |
| 2D grid | nested row, then column: O(R × C) | `None` |

Never start a min at a made-up value like `0` or `999999`. It breaks on all-negative or huge lists. Start at a real element.

## Neighbour loops and trace tables

```python
for i in range(len(xs) - 1):      # stop one early so xs[i + 1] exists
    if xs[i + 1] > xs[i]:
        count += 1
    print(i, xs[i], xs[i + 1], count)
```

Trace questions: one row per loop run, exactly what `print` shows, then the return value.

## Binary search (O(log n), list must be sorted)

Two versions. Know both. Do not mix them.

| | Closed (midterm notes) | Half-open (class quiz) |
| --- | --- | --- |
| Start | `lo, hi = 0, len - 1` | `lo, hi = 0, len` |
| Loop | `while lo <= hi` | `while lo < hi` |
| Go right | `lo = mid + 1` | `lo = mid + 1` |
| Go left | `hi = mid - 1` | `hi = mid` |
| Not found | `-1` | `None` |

`mid = (lo + hi) // 2` in both.

Closed version on `[3, 8, 12, 19, 25, 31, 40, 47]` looking for 10:

| lo | hi | mid | arr[mid] | move |
| --- | --- | --- | --- | --- |
| 0 | 7 | 3 | 19 | `hi = 2` |
| 0 | 2 | 1 | 8 | `lo = 2` |
| 2 | 2 | 2 | 12 | `hi = 1` |
| 2 | 1 | | | stop, `-1` |

Bugs they test:

- `lo = mid` with no `+ 1` can loop forever.
- `return -1` inside the loop.
- Running it on an unsorted list.

## Quick check

1. `find_all_occurrences([2, 5, 2, 7, 2], 2)` returns what? And for target 9?
2. Closed binary search on `[10, 20, 30, 40, 50]` for 25. Result?
3. `find_min_index([4, 1, 7, 1])` with `<`?

<details><summary>Answers</summary>

1. `[0, 2, 4]`, then `[]`.
2. `-1`.
3. Index `1`. With `<=` it would move to `3`.

</details>
