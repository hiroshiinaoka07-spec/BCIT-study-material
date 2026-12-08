# Week 2 — Timing (benchmarking)

**Midterm depth:** no midterm question was on timing. Class quizzes asked you to name the timer and to spot bad timing code. Know the template and the four mistakes. That is enough.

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

`time.perf_counter()`:

- Memorize the name. It takes no arguments.
- The difference is in seconds (a float), and sleep time counts.
- Only the **difference** between two readings means anything.
- Prefer it over `time.time()`.

## The four mistakes

| Mistake | Fix |
| --- | --- |
| Timing the setup (building or sorting the list) | Build first, then start the clock right before the call |
| One `before` above the trial loop, so each entry is cumulative | Put `before =` inside the loop |
| One trial | Many trials. Report mean and median |
| One input | Try several. Worst case for search is an absent target |

A stopwatch time describes one machine and one run. How the cost grows is Big O (week 4).

## Midterm-style practice

**1.** Name every problem with this code.

```python
times = []
before = time.perf_counter()
for trial in range(100):
    data = sorted(random_list(10000))
    binary_search(data, -1)
    after = time.perf_counter()
    times.append(after - before)
```

**2.** Linear vs binary search on `list(range(1_000_000))` with target `-77`. About how many checks does each make?

<details><summary>Answers</summary>

1. `before` is outside the loop, so the times are cumulative. Building and sorting the list are inside the timed region, so you are mostly timing the sort.
2. Linear: about 1,000,000 (the target is absent, so it scans everything). Binary: about 20 (log₂ of a million).

</details>
