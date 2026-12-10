# Answer Key: Week 10 Lab, Selection Sort and Insertion Sort

Worksheet: `Algorithms/week10/202330-acit3896-lab10.md`. The finished code is in `Algorithms/week10/sort_implementations.py`. Running `python tester.py` from `Algorithms/week10` prints:

```text
✅  bubble_sort passed tests
✅  selection_sort passed tests
✅  insertion_sort passed tests
```

As the lab says, each function **changes the list it's given** and returns nothing. The tester sorts a copy of the input in place, then compares it with `sorted(case)`.

---

## Selection sort

```python
def selection_sort(seq):
    for i in range(len(seq) - 1):
        min_index = i
        for j in range(i + 1, len(seq)):
            if seq[j] < seq[min_index]:
                min_index = j
        seq[i], seq[min_index] = seq[min_index], seq[i]
```

- `i` is the boundary. `seq[:i]` is the zone of order, and `seq[i:]` is the zone of chaos.
- The inner loop finds the **index** of the smallest element in the zone of chaos. It has to remember the index, not just the value, because the next step is a swap.
- The swap moves that minimum to `seq[i]`, the first spot in chaos. Now the zone of order is one longer.
- The outer loop stops at `len(seq) - 1`, not `len(seq)`. Once everything but the last element is in place, the last element has to be the largest one. Using `range(len(seq))` also works, it just does one useless pass.
- An empty list or a one-item list gives `range(-1)` or `range(0)`, which run zero times. Nothing breaks.

Trace of `[5, 2, 4, 1, 3]` (order | chaos):

| Pass `i` | Min of chaos | Swap | List after |
| --- | --- | --- | --- |
| 0 | 1, at index 3 | `seq[0]` with `seq[3]` | `[1 \| 2, 4, 5, 3]` |
| 1 | 2, at index 1 | with itself | `[1, 2 \| 4, 5, 3]` |
| 2 | 3, at index 4 | `seq[2]` with `seq[4]` | `[1, 2, 3 \| 5, 4]` |
| 3 | 4, at index 4 | `seq[3]` with `seq[4]` | `[1, 2, 3, 4 \| 5]` |

**Big O:** the inner loop runs (n − 1) + (n − 2) + … + 1 = n(n − 1)/2 times, **no matter what the input looks like**. Even an already sorted list gets fully scanned. So the best, average, and worst cases are all **O(n²)**. The one good thing: it does at most n − 1 swaps.

---

## Insertion sort

```python
def insertion_sort(seq):
    for i in range(1, len(seq)):
        candidate = seq[i]
        j = i
        while j > 0 and seq[j - 1] > candidate:
            seq[j] = seq[j - 1]
            j -= 1
        seq[j] = candidate
```

- The outer loop starts at 1. A one-element zone of order (`seq[:1]`) is already sorted.
- `candidate` is the first element of the zone of chaos. It's saved in a variable because its slot is about to be written over.
- The `while` loop walks left through the zone of order. Every element bigger than `candidate` moves one slot to the right. This is the "making room as you go" part of the worksheet.
- The walk stops at the left end (`j > 0` fails) or at an element that is `<=` the candidate. Then `candidate` is dropped into the gap at `seq[j]`.
- `j > 0` has to come **first** in the `while` condition. When `j` is 0, `and` stops right there, so `seq[j - 1]` (which would be `seq[-1]`, the last element) is never checked.

Trace of `[5, 2, 4, 1, 3]`:

| `i` | Candidate | Shifted right | Lands at | List after |
| --- | --- | --- | --- | --- |
| 1 | 2 | 5 | index 0 | `[2, 5 \| 4, 1, 3]` |
| 2 | 4 | 5 | index 1 | `[2, 4, 5 \| 1, 3]` |
| 3 | 1 | 5, 4, 2 | index 0 | `[1, 2, 4, 5 \| 3]` |
| 4 | 3 | 5, 4 | index 2 | `[1, 2, 3, 4, 5]` |

**Shift or swap?** The week 10 notes (`week10_lab10_simple_sorts.md`) write the inner loop with swaps instead:

```python
while j > 0 and seq[j] < seq[j - 1]:
    seq[j], seq[j - 1] = seq[j - 1], seq[j]
    j -= 1
```

Both versions produce the same result after every pass. The shifting version does one write per step instead of a full swap, and it matches the worksheet's description: remove the candidate, make room, insert it.

**Big O:**

| Input | What the `while` does | Total |
| --- | --- | --- |
| Already sorted | stops at once, every time | **O(n)** |
| Reverse sorted | element `i` walks all `i` steps, so 1 + 2 + … + (n − 1) = n(n − 1)/2 | **O(n²)** |
| Random | walks about halfway on average | O(n²) |

This is the big difference from selection sort. Insertion sort is quick on lists that are already nearly sorted. Selection sort takes the same time no matter what.

---

## The three sorts side by side

| | Each pass does | Sorted input | Worst case | Stable? |
| --- | --- | --- | --- | --- |
| Bubble (as given) | adjacent swaps push the max to the right end | O(n²) | O(n²) | yes |
| Selection | finds the min of chaos and swaps it to the front of chaos | O(n²) | O(n²) | no |
| Insertion | slides the next element left until it fits | O(n) | O(n²) | yes |

"Stable" means equal values stay in their original order. Selection sort's long-distance swap can jump an element over an equal one. For example, in `[2a, 2b, 1]`, the first pass swaps `2a` with `1`, which gives `[1, 2b, 2a]`. Insertion sort uses `>` (not `>=`), so it never slides an element past an equal one, and it stays stable.
