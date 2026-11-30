# Week 12 — Logs in code, mergesort, merge (Lab 11B)

## Spotting a log

\(\log_b x\) counts how many times you multiply by b to get from 1 to x, or divide by b to get from x down to 1. \(\log_2 32768 = 15\).

Halving (or thirding, or doubling) down to about 1 is a **hint** of a log, not proof. You also need:

- a **single chain** of calls (one recursive call per step), and
- constant work per step.

## Binary search (recursive): the real log

```python
def binary_search(needle, haystack):
    if len(haystack) == 0:
        return None
    half = len(haystack) // 2
    if haystack[half] == needle:
        return half
    elif haystack[half] > needle:
        return binary_search(needle, haystack[:half])
    else:
        found = binary_search(needle, haystack[half + 1:])
        return None if found is None else found + half + 1   # the fix
```

- One call per level, O(1) work besides the slices: **O(log n)** if you pretend slices are free (the instructor does).
- Slices actually copy, so they cost n/2 + n/4 + … = O(n).
- Bug in the on-screen version: a hit found by going right returns an index into the **slice**. `binary_search(7, [1, 3, 5, 7])` returns 0 when it should be 3. Fix: add `half + 1`.
- `len()` is O(1).

## The trap: recursive `find_min`

It splits in half and calls **both** halves. That is a full tree of calls, not a chain, and every element ends up in its own base case.

| | Binary search | `find_min` |
| --- | --- | --- |
| Calls per step | one | both |
| Slices free | O(log n) | O(n) |
| Slices charged | O(n) | O(n log n) |

"It's recursive and it halves, so it's log n" is wrong as a method.

Multiply a loop by its body:

- log n passes × O(n) body = O(n log n)
- n passes × O(log n) body = O(n log n)

## Mergesort

Divide and conquer: split, solve the pieces recursively, combine.

```python
def merge_sort(seq):
    if len(seq) <= 1:
        return list(seq)          # copy
    half = len(seq) // 2
    left = merge_sort(seq[:half])
    right = merge_sort(seq[half:])
    return merge(left, right)
```

`[4, 1, 3, 2]`: `[4]` and `[1]` merge to `[1, 4]`, `[3]` and `[2]` merge to `[2, 3]`, and those merge to `[1, 2, 3, 4]`.

Cost:

- Each level of merges touches all n elements: O(n) per level.
- There are log n levels.
- Total **O(n log n)**, which beats the O(n²) simple sorts.

`merge(left, right)` with `sorted(left + right)` gives correct output, but it is the "cheating" version. It throws away the speedup.

## Lab 11B: merge in O(n + m)

Both inputs are already sorted. Return a **new** list and leave the inputs alone. No `sorted`, `.sort`, or any other sort.

```python
def merge(left, right):
    result, i, j = [], 0, 0
    while i < len(left) and j < len(right):
        if left[i] <= right[j]:       # tie -> take left; keeps every duplicate
            result.append(left[i]); i += 1
        else:
            result.append(right[j]); j += 1
    result.extend(left[i:])           # one of these is empty
    result.extend(right[j:])
    return result
```

Two fingers. Take the smaller front, advance that finger only. When one list runs out, append the other's tail.

Every element is appended exactly once, so it is **O(n + m)**.

The cases the lab checks:

- `merge([], [])` gives `[]`.
- One empty side gives the other list.
- Duplicates are kept: `merge([1, 2, 2, 7], [2, 4, 7])` gives `[1, 2, 2, 2, 4, 7, 7]`.

## Quick check

1. `merge([2, 5, 9], [1, 3, 6, 10])`?
2. `merge_sort` on 8 elements: how many merge levels, and what is the cost per level?
3. Why is `find_min` not O(log n)?

<details><summary>Answers</summary>

1. `[1, 2, 3, 5, 6, 9, 10]`.
2. Three levels (log₂ 8), O(8) each.
3. It recurses on both halves, so every element is visited.

</details>
