# Week 1 — Linear search, binary search, tracing

**Midterm depth:** Q1 traced a two-pointer `while` loop by hand. Q8 filled in the blanks of an unfamiliar binary search. Q9 explained why a slicing binary search is slow (see week 4). You need to be able to **trace** and to **reason about why binary search works**, not just recite it.

## Tracing method (Q1)

1. Make a table with one column per variable that changes, plus "loop runs?" and "`if` runs?".
2. Write one row per loop iteration. Check the loop condition **before** reading values.
3. When it ends, write **one** answer: exactly what `print` shows. Several candidate answers get marked as the worst one.

## Linear search (O(n))

```python
def linear_search(arr, target):
    for i in range(len(arr)):
        if arr[i] == target:
            return i
    return -1          # AFTER the loop, never in an else
```

| Variant | Trick | Missing target returns |
| --- | --- | --- |
| Last occurrence | `range(len(arr) - 1, -1, -1)` | `-1` |
| All occurrences | append each matching index | `[]` |
| Min index | start `min_idx = 0` (a real element); `<` keeps the first tie | `-1` if empty |
| Neighbour check | `for i in range(len(xs) - 1)`, compare `xs[i]` and `xs[i + 1]` | |

## Binary search: the idea, not just the code

The list must be sorted. Keep a **region** that must contain the needle if it is present at all. Look at the middle, then throw away the half that cannot contain the needle. The region halves each step, so it takes O(log n) steps.

Every version is just a different way of writing that region down:

| Version | Region | Go right | Go left | Stop |
| --- | --- | --- | --- | --- |
| Closed | `lo .. hi` inclusive | `lo = mid + 1` | `hi = mid - 1` | `lo > hi` |
| Half-open (lecture) | `lo .. hi - 1` | `lo = mid + 1` | `hi = mid` | `lo == hi` |
| Start + size (midterm Q8) | `start .. start + size - 1` | `start = mid`, `size = size - half` | `start = start`, `size = half` | `size <= 1` |

In Q8, `mid = start + half`. The test is `haystack[mid] <= needle`, so `mid` itself stays in the right half. The left half is `start .. mid - 1`, which is `half` elements long. The right half is `mid .. end`, which is `size - half` elements long. `start = start` is the do-nothing blank.

Bugs they test:

- `lo = mid` in the closed version can loop forever.
- `return -1` inside the loop.
- Running it on an unsorted list.

## Midterm-style practice

**1. Trace.** What is printed?

```python
def shift_pairs(data):
    i = 0
    while i < len(data) - 1:
        if data[i] > data[i + 1]:
            data[i], data[i + 1] = data[i + 1], data[i]
            i += 2
        else:
            i += 1

data = [5, 1, 4, 2, 8, 3]
shift_pairs(data)
print(data)
```

**2. Fill in the blanks** for the half-open version so that it runs in O(log n).

```python
def binary_search(haystack, needle):
    lo = 0
    hi = ________
    while ________:
        mid = (lo + hi) // 2
        if haystack[mid] == needle:
            return mid
        elif haystack[mid] < needle:
            lo = ________
        else:
            hi = ________
    return None
```

**3.** In midterm Q8, why is the left half `size = half` and not `half + 1`?

<details><summary>Answers</summary>

1. With `i` = 0: swap, giving `[1, 5, 4, 2, 8, 3]`. With `i` = 2: swap, giving `[1, 5, 2, 4, 8, 3]`. With `i` = 4: swap, giving `[1, 5, 2, 4, 3, 8]`. Then `i` = 6, which stops the loop. Printed: **`[1, 5, 2, 4, 3, 8]`**.
2. `len(haystack)`, `lo < hi`, `mid + 1`, `mid`.
3. Going left means `haystack[mid] > needle`, so `mid` is ruled out. The left region is `start .. mid - 1`, which is exactly `half` elements.

</details>
