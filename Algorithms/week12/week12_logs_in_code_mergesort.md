# Week 12 — Logs in code, mergesort, merge (Lab 11B)

**Midterm depth:** midterm Q9 is the model here. It asked you to count iterations and work per iteration separately, then explain what the real cost is. Expect the same for recursive binary search, `find_min`, mergesort, and merge.

## Is it really log n?

Halving is only a hint. You get O(log n) when **both** hold:

- There is **one** recursive call per step, so the calls form a single chain.
- The work per step is O(1).

| | Binary search (recursive) | `find_min` (recursive) |
| --- | --- | --- |
| Calls per step | one half | **both** halves |
| Shape | a chain of log n calls | a full tree, about 2n calls |
| Slices pretended free | O(log n) | O(n) |
| Slices charged (they copy) | n/2 + n/4 + … = **O(n)** | O(n) per level × log n levels = **O(n log n)** |

The recursive binary search on screen had a bug. A match found on the **right** returns an index into the slice, not into the original list. Fix it by adding `half + 1` to a result that isn't `None`.

When there's a log inside a loop, multiply. (log n passes) × O(n) and n passes × O(log n) are both O(n log n).

## Mergesort

```python
def merge_sort(seq):
    if len(seq) <= 1:
        return list(seq)
    half = len(seq) // 2
    left = merge_sort(seq[:half])
    right = merge_sort(seq[half:])
    return merge(left, right)
```

There are log n levels of splitting. The merges on each level touch all n elements together, so each level is O(n). Total **O(n log n)**.

With `merge = sorted(left + right)` the output is still correct, but each merge costs a full sort. That is the "cheating" version.

## Merge in O(n + m) (Lab 11B)

```python
def merge(left, right):
    result, i, j = [], 0, 0
    while i < len(left) and j < len(right):
        if left[i] <= right[j]:          # on a tie take the left; keeps every duplicate
            result.append(left[i]); i += 1
        else:
            result.append(right[j]); j += 1
    result.extend(left[i:])
    result.extend(right[j:])
    return result
```

- It returns a **new** list and leaves both inputs unchanged. Using a sort is not allowed.
- Each element is appended once, so it is O(n + m).

## Midterm-style practice

**1. Trace.** `merge([1, 5, 6], [2, 5, 9])`. List the appends in order, and say which list each 5 comes from.

**2. Explain the slowdown** (Q9-style). This merge returns correct results but is slow on big inputs. Why, and what is its worst-case Big O? Name one other rule from the lab that it breaks.

```python
def merge_slow(left, right):
    result = []
    while left and right:
        if left[0] <= right[0]:
            result.append(left.pop(0))
        else:
            result.append(right.pop(0))
    return result + left + right
```

**3.** `merge_sort` on 16 elements. How many levels of merges are there, and what does each level cost?

<details><summary>Answers</summary>

1. 1, 2, 5 (from the left, because of the tie rule), 5 (from the right), 6, then 9 from the tail. Result `[1, 2, 5, 5, 6, 9]`.
2. The loop runs n + m times, which is fine. But each `pop(0)` shifts the whole remaining list, which is O(n). So the total is **O((n + m)²)**. It also **mutates** its inputs, and the lab says both inputs must stay unchanged. Use index fingers instead of `pop(0)`.
3. Four levels (log₂ 16). Each level is O(16), because its merges together touch every element once.

</details>
