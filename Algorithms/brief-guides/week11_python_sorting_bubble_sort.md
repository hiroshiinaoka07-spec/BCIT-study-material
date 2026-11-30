# Week 11 — Sorting in Python, and bubble sort three ways

## In real code, use the built-in

| | `sorted(seq)` | `seq.sort()` |
| --- | --- | --- |
| Kind | function | method |
| Returns | a **new** list | `None` |
| Original | unchanged | mutated |

`x = my_list.sort()` sets `x` to `None`.

What Python can compare:

- Numbers (ints and floats mix fine).
- Strings, in lexicographic order.
- Lists of lists, item by item.

A mixed `str` and `int` list raises `TypeError: '<' not supported`. So do dicts and modules.

Making custom things sortable:

- Define `__lt__` on the class. That fixes one order forever.
- Better: pass a `key` function. Python calls it once per element and sorts by the results.

```python
sorted(words, key=len)                 # shortest first
sorted(words, key=len, reverse=True)   # longest first
sorted(words, key=lambda s: -len(s))   # also longest first
```

`key` and `reverse` must be passed by name (that's the `*` in `help(sorted)`). Python's sort is **stable**: equal items keep their original order.

Course convention: the sorts you write are **functions that mutate the list** and return `None`.

## Bubble sort

The move: if an adjacent pair is out of order, swap it.

```python
seq[i], seq[i + 1] = seq[i + 1], seq[i]
```

One left-to-right sweep guarantees the **maximum** ends at the right end. After k sweeps, the k largest are in place. n − 1 sweeps finish the job.

### Version 1: every sweep walks the whole list

```python
for j in range(len(seq) - 1):
    for i in range(len(seq) - 1):
        swap_if_needed(seq, i, i + 1)
```

That is (n − 1)² comparisons, so O(n²).

### Version 2: each sweep stops before the finished tail

```python
for j in range(len(seq) - 1, 0, -1):    # the video wrote 1 as the stop; that skips the last pair
    for i in range(0, j):
        swap_if_needed(seq, i, i + 1)
```

That is n(n − 1)/2 comparisons, about half of version 1. It is **still O(n²)**. A constant-factor speedup does not change the Big O.

With the video's `range(n - 1, 1, -1)`, `[4, 3, 2, 1, 0]` ends as `[1, 0, 2, 3, 4]`.

### Version 3: stop when a sweep makes no swaps

```python
for j in range(len(seq) - 1, 0, -1):
    did_swap = False
    for i in range(0, j):
        if swap_if_needed(seq, i, i + 1):   # returns True if it swapped
            did_swap = True
    if not did_swap:
        return
```

A clean sweep proves the list is sorted. You still have to run that confirming sweep.

| Input | Version 3 cost |
| --- | --- |
| Already sorted | one sweep, then return: **Θ(n)** |
| Reverse sorted | every sweep swaps: **Θ(n²)** |
| Is it always faster than version 2? | No. When every sweep swaps, it does the same work plus the flag |

"Faster on this example" is not the same claim as "better Big O."

## Quick check

1. What do `sorted([3, 1, 2])` and `[3, 1, 2].sort()` return?
2. After one sweep, which value is guaranteed final?
3. Version 1 vs version 2 comparison counts. Is the Big O different?

<details><summary>Answers</summary>

1. `[1, 2, 3]`, and `None` (the list becomes sorted).
2. The maximum.
3. (n − 1)² vs n(n − 1)/2. Both are O(n²).

</details>
