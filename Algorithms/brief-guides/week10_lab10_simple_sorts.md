# Week 10 — Lab 10: selection, bubble, insertion sort

All three are **functions that mutate the list they get** and return nothing useful. The tester ignores your return value and checks the list you were passed. Building a new list fails the test.

They share one picture: a **zone of order** and a **zone of chaos**. Order starts empty. Each pass moves one element into it. The three sorts differ in which element moves and how.

## Selection sort

Find the minimum of the chaos zone. Swap it with the first chaos element.

```python
def selection_sort(seq):
    for i in range(len(seq)):
        min_index = i
        for j in range(i + 1, len(seq)):
            if seq[j] < seq[min_index]:
                min_index = j
        seq[i], seq[min_index] = seq[min_index], seq[i]
```

`[4, 1, 3, 2]` becomes `[1, 4, 3, 2]`, then `[1, 2, 3, 4]`, then stays the same.

It always scans the whole chaos zone: n(n − 1)/2 comparisons. **O(n²) on every input**, sorted or not.

## Bubble sort (lab version)

Sweep adjacent pairs and swap any that are out of order. The largest value in the range bubbles to the right end.

```python
def bubble_sort(seq):
    for j in range(len(seq) - 1, 0, -1):     # stop is 0, so j = 1 is included
        for i in range(0, j):
            if seq[i] > seq[i + 1]:
                seq[i], seq[i + 1] = seq[i + 1], seq[i]
```

`[4, 1, 3, 2]`: the first sweep gives `[1, 3, 2, 4]` with 4 home. The second gives `[1, 2, 3, 4]`.

There is no early-exit flag, so it always does every sweep. **O(n²) on every input.**

## Insertion sort

Take the front element of the chaos zone. Walk it left, swapping, until it fits.

```python
def insertion_sort(seq):
    for i in range(1, len(seq)):
        j = i
        while j > 0 and seq[j] < seq[j - 1]:
            seq[j], seq[j - 1] = seq[j - 1], seq[j]
            j -= 1
```

`[4, 1, 3, 2]` becomes `[1, 4, 3, 2]`, then `[1, 3, 4, 2]`, then `[1, 2, 3, 4]`.

The `while` stops early. An already-sorted list does one comparison per step, which is **O(n)**. Reverse-sorted is **O(n²)**.

## Compare

| | Moves into order | Sorted input | Worst |
| --- | --- | --- | --- |
| Selection | min of chaos (full scan) | O(n²) | O(n²) |
| Bubble (lab) | max of the unsorted prefix, by adjacent swaps | O(n²) | O(n²) |
| Insertion | next element, walked left | **O(n)** | O(n²) |

- Empty and length-1 lists fall out of the empty loops.
- A strict `<` or `>` leaves equal items where they were.
- Swap idiom: `a[i], a[j] = a[j], a[i]`.

## Quick check

1. `[4, 1, 3, 2]` after the first selection pass? After the first bubble sweep?
2. Which of the three is O(n) on sorted input, and why?

<details><summary>Answers</summary>

1. `[1, 4, 3, 2]`, then `[1, 3, 2, 4]`.
2. Insertion. Each candidate is already bigger than its left neighbour, so the `while` stops after one comparison.

</details>
