# Week 2 — Timing (benchmarking)

## The recipe

1. Read the clock.
2. Do the thing.
3. Read the clock.
4. `after - before`.

Use `time.perf_counter()`. Memorize the name. It takes no arguments, and the difference is in **seconds** (a float). Sleep time counts. `time.time()` works but can be less accurate. A `perf_counter` reading by itself is meaningless. Only the difference means anything.

## The template

```python
import statistics, time

data = make_input(n)              # setup: NOT timed

times = []
for _ in range(num_trials):
    before = time.perf_counter()  # inside the loop
    actual_race(data)             # only the thing you care about
    after = time.perf_counter()
    times.append(after - before)  # after - before, not before - after

print(statistics.mean(times), statistics.median(times))
```

## Mistakes they quiz

| Mistake | What goes wrong | Fix |
| --- | --- | --- |
| Timing the setup (build and sort the list, then search) | You measured the sort, not the search | Build first, start the clock right before the call |
| One `before` above the trial loop | Each entry is cumulative time since the start, not one run | Put `before =` inside the loop |
| One trial | Noise dominates | Many trials. Mean and median (and maybe 10th and 90th percentile) |
| One input | Some inputs are faster | Try several. Worst case for search is an absent target |

## Linear vs binary timing

`data = list(range(n))` is sorted. `target = -77` is absent, so both searches hit the worst case.

| n | Linear checks | Binary checks |
| --- | --- | --- |
| 10 | about the same | about the same |
| 1,000,000 | up to 1,000,000 | about 20 |

A stopwatch time describes one machine, one input, one run. How cost grows with n is Big O (week 4).

## Binary search quiz traces

The week 2 quiz uses the half-open version (`lo < hi`, `hi = mid`, returns `None`). Write one row per loop run: `lo`, `hi`, `mid`, `haystack[mid]`. See week 1.

## Quick check

1. Which `linear_search` is faster, target 2 or target 3, on a list that starts with 2 and has no 3?
2. What unit is `perf_counter()` difference in, and does it include `sleep`?

<details><summary>Answers</summary>

1. Target 2. It is found at index 0. Target 3 scans the whole list.
2. Seconds. Yes.

</details>
