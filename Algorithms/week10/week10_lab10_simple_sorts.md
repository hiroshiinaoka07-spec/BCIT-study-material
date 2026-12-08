# Week 10 — Lab 10: selection, bubble, insertion sort

**Midterm depth:** this came after the midterm. At the midterm's level, sorting questions look like:

- Trace the list after each pass (Q1).
- Fill in the missing lines (Q8).
- Annotate and give the Big O (Q4).
- Explain which input makes it fast or slow (Q9).

All three sorts **mutate the list** they get and return nothing useful. The tester checks the list you passed in.

## The shared picture

There is a zone of **order** and a zone of **chaos**. Each pass moves one element from chaos into order.

```python
def selection_sort(seq):                # move the MIN of chaos to its front
    for i in range(len(seq)):
        min_index = i
        for j in range(i + 1, len(seq)):
            if seq[j] < seq[min_index]:
                min_index = j
        seq[i], seq[min_index] = seq[min_index], seq[i]

def bubble_sort(seq):                   # adjacent swaps push the MAX right
    for j in range(len(seq) - 1, 0, -1):
        for i in range(0, j):
            if seq[i] > seq[i + 1]:
                seq[i], seq[i + 1] = seq[i + 1], seq[i]

def insertion_sort(seq):                # walk the next element LEFT until it fits
    for i in range(1, len(seq)):
        j = i
        while j > 0 and seq[j] < seq[j - 1]:
            seq[j], seq[j - 1] = seq[j - 1], seq[j]
            j -= 1
```

| | Sorted input | Worst | Why |
| --- | --- | --- | --- |
| Selection | O(n²) | O(n²) | always scans all of chaos |
| Bubble (lab) | O(n²) | O(n²) | no early exit |
| Insertion | **O(n)** | O(n²) | the `while` stops at once when the element is already in place |

Big O work for selection sort:

- The inner loop runs n − 1, then n − 2, …, then 0 times.
- That totals n(n − 1)/2 comparisons, each O(1).
- So it is **O(n²)**.

## Midterm-style practice

**1. Trace.** Give the list after each outer pass of `selection_sort([4, 3, 1, 2])`. Then do the same for `insertion_sort([5, 2, 4, 1])`, and count the insertion-sort swaps.

**2. Fill in the blanks.**

```python
def insertion_sort(seq):
    for i in range(________, len(seq)):
        j = i
        while ________ and seq[j] < seq[j - 1]:
            seq[j], seq[j - 1] = seq[j - 1], seq[j]
            j = ________
```

**3.** Which input makes insertion sort do the most swaps? How many swaps does that take for n items?

<details><summary>Answers</summary>

1. Selection: `[1, 3, 4, 2]`, then `[1, 2, 4, 3]`, then `[1, 2, 3, 4]`, then no change. Insertion: `[2, 5, 4, 1]`, then `[2, 4, 5, 1]`, then `[1, 2, 4, 5]`. That is 1 + 1 + 3 = **5** swaps.
2. `1`, `j > 0`, `j - 1`.
3. Reverse-sorted input. Element i walks i steps, so 1 + 2 + … + (n − 1) = n(n − 1)/2 swaps, which is O(n²).

</details>
