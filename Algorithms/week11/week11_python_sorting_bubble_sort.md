# Week 11 — Sorting in Python, and bubble sort three ways

**Midterm depth:** this came after the midterm. At the midterm's level, expect:

- Predict `sorted` / `.sort` output and return values.
- Trace bubble-sort sweeps.
- Spot an off-by-one in a `range`.
- Explain why a speedup does or doesn't change the Big O (the Q9 style of reasoning).

## Built-in sorting

| | `sorted(seq)` | `seq.sort()` |
| --- | --- | --- |
| Returns | a **new** list | `None` |
| Original | unchanged | mutated |

- `key=` is a function called once on each element. Python sorts by what it returns.
- `reverse=True` flips the order.
- The sort is **stable**: equal keys keep their original order.
- `key` and `reverse` must be passed by name.
- Mixing `str` and `int` raises `TypeError`. Lists compare item by item.

## Bubble sort

One left-to-right sweep of adjacent swaps puts the **max** at the end. After k sweeps, the k largest items are in place.

| Version | Inner loop | Comparisons | Big O |
| --- | --- | --- | --- |
| 1 | the whole list every sweep | (n − 1)² | O(n²) |
| 2 | stop before the finished tail: `range(n - 1, 0, -1)` | n(n − 1)/2 | O(n²) |
| 3 | v2 + `did_swap` flag; return after a sweep with no swaps | sorted input: n − 1 | best Θ(n), worst Θ(n²) |

- v2 halves the work, but a constant factor doesn't change the Big O.
- v3 is only faster when the list becomes sorted early. On reverse-sorted input it does the same work as v2, plus the flag.
- The video's v2 used `range(n - 1, 1, -1)`. That stop value skips the last pass, so the first pair may never get fixed.

## Midterm-style practice

**1.** What does each line give?

```python
words = ['pear', 'fig', 'apple', 'kiwi']
sorted(words, key=len)
x = words.sort()
```

**2. Trace v3** on `[2, 1, 3, 5, 4]`. How many sweeps and how many comparisons happen before it returns?

**3. Off-by-one.** What does v2 with `range(len(seq) - 1, 1, -1)` leave `[3, 2, 1]` as? Why?

<details><summary>Answers</summary>

1.
   - `sorted(words, key=len)` gives `['fig', 'pear', 'kiwi', 'apple']`. `pear` stays before `kiwi` because the sort is stable.
   - `x` is `None`, and `words` is now sorted alphabetically.
2. Sweep 1 swaps (2, 1) and (5, 4), giving `[1, 2, 3, 4, 5]`, with 4 comparisons. Sweep 2 makes no swaps and returns, after 3 comparisons. That is **2 sweeps and 7 comparisons**.
3. `[2, 1, 3]`. The range only produces `j = 2`, so the pass that would compare the first pair by itself (`j = 1`) never runs.

</details>
