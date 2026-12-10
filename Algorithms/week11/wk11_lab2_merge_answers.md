# Answer Key: Week 11 Lab 11B, Merge

Worksheet: `Algorithms/week11/wk11_lab2_merge.md`. The function below passes every example in the worksheet. It was also checked against `sorted(left + right)` on 2,000 random pairs of sorted lists, including empty lists and duplicates. Neither input list was ever changed.

> The worksheet strongly suggests figuring this one out yourself first. If you haven't tried yet, take a few examples on paper before reading on.

---

## The idea, on paper

Both lists are sorted, so the smallest element left in each list is always at its **front**. The smallest element overall has to be one of those two fronts.

So repeat this: compare the two fronts, take the smaller one, and move along in that list. When one list runs out, everything left in the other list is already sorted and bigger than what you've taken, so copy it onto the end.

## The code

```python
def merge(left, right):
    result = []
    i = 0
    j = 0
    while i < len(left) and j < len(right):
        if left[i] <= right[j]:
            result.append(left[i])
            i += 1
        else:
            result.append(right[j])
            j += 1
    result.extend(left[i:])
    result.extend(right[j:])
    return result
```

- `i` and `j` are "fingers" pointing at the current front of `left` and `right`. Everything before them has already been copied into `result`.
- The `while` runs as long as **both** lists still have elements, because a comparison needs two fronts.
- Whichever front is smaller gets appended, and only that finger moves forward.
- After the loop, at least one list is used up. Its slice (`left[i:]` or `right[j:]`) is `[]`, so extending with it does nothing. The other slice is the leftover tail, which is already in order. The code doesn't need to work out which list ran out. It just extends with both.
- `result` is a brand new list, and `left` and `right` are only read, never changed. That's what the worksheet asks for: unlike the sorts, `merge` **returns** a new list.

## Trace: `merge([1, 4, 7], [2, 3, 8])`

| `left[i]` | `right[j]` | Take | `result` after |
| --- | --- | --- | --- |
| 1 | 2 | 1 from left | `[1]` |
| 4 | 2 | 2 from right | `[1, 2]` |
| 4 | 3 | 3 from right | `[1, 2, 3]` |
| 4 | 8 | 4 from left | `[1, 2, 3, 4]` |
| 7 | 8 | 7 from left | `[1, 2, 3, 4, 7]` |
| (empty) | 8 | loop ends, extend with `right[2:]`, which is `[8]` | `[1, 2, 3, 4, 7, 8]` |

## The worksheet's edge cases

| Call | What happens | Result |
| --- | --- | --- |
| `merge([], [])` | the loop never runs, both extends add nothing | `[]` |
| `merge([], [2, 4, 6])` | the loop never runs, `right[0:]` is copied in | `[2, 4, 6]` |
| `merge([1, 3, 5], [])` | the loop never runs, `left[0:]` is copied in | `[1, 3, 5]` |
| `merge([1, 2, 2, 7], [2, 4, 7])` | see below | `[1, 2, 2, 2, 4, 7, 7]` |

**Duplicates:** every pass of the loop appends exactly one element and moves exactly one finger. Nothing is skipped, so no copies of a value can be lost. When the fronts are equal, `<=` takes from `left` first. Either choice gives a correct list, but taking from the left keeps equal values in their original left-then-right order. That makes mergesort **stable** next week.

## Why it's O(n + m)

Each pass of the `while` adds one element to `result`, and so does each element copied by the two `extend`s. Every element of both lists is added exactly once, so there are n + m steps of O(1) work each, which is **O(n + m)**.

Two tempting shortcuts would make it slower:

- `left.pop(0)` to take the front: removing from the front of a Python list shifts every other element over, so it's O(n) each time. That makes the whole merge O(n²). It also changes the input lists, which the worksheet doesn't allow.
- `sorted(left + right)`: this is banned, and it would be O((n + m) log(n + m)) anyway, because it ignores that the inputs are already sorted.

## Where this goes next

Mergesort (week 12) splits a list in half, sorts each half recursively, and then calls exactly this `merge` to combine them. The split is the same "cut at `len // 2`" from the week 9 `min_max_split` exercise.
