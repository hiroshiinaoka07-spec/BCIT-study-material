# Week 7 — Recursion and stack frames

**Midterm depth:** the midterm had no recursion question (Q7 even said "no recursion"). The diagram skill from Q5 and Q6 applies here, now with **frames**. Expect the final to ask the same level: trace a short recursive function, and draw the frames at a marked line.

## Terms

- **Base case:** a situation you solve without calling yourself.
- **Recursive case:** a situation where you call yourself on a smaller problem, which must make progress toward a base case.
- A case is a **situation**, not a line of code. One case can make several calls.

When writing one, ask:

1. What can I answer right away?
2. What smaller problem do I hand myself?
3. If that call works, what do I do with its answer?

## Frames

- Every call gets its own frame with its own parameters and locals.
- Same names in different frames are different variables.
- Frames leave last in, first out.
- Arguments are copied into parameters. For lists, the thing copied is the arrow.
  - `items.append(...)` changes the caller's list.
  - `items = ...` only moves the local arrow.
- **Snapshot at a line:** draw the global frame plus every frame that has **not returned yet**. Leave out frames that already returned, and lists that nothing points at anymore.

## Patterns to recognise

```python
def reverse(text):
    if text == "":
        return ""
    rest = reverse(text[1:])
    return rest + text[0]           # combine after the call
# reverse("cat") -> "tac"
```

```python
def change(items):
    items.append("B")               # mutates the caller's list
    items = ["C"]                   # local arrow moves
    items.append("D")
    return items
letters = ["A"]
other = change(letters)             # letters ['A', 'B'], other ['C', 'D']
```

Worklist loops: `pending.pop()` is DFS, and `pop(0)` / `popleft()` is BFS. Say what the loop returns **and** what it computes in English.

## Midterm-style practice

**1. Trace and frames.**

```python
def tally(items):
    if items == []:
        return 0
    rest = tally(items[1:])
    # STOP HERE (the first time this line runs)
    return rest + items[0] * 2

nums = [3, 1, 4]
answer = tally(nums)
```

(a) Draw every frame and list that exists at the first `STOP HERE`. (b) What is `answer`?

**2.** After this runs, what are `a` and `b`, and how many lists exist?

```python
def grow(items, n):
    items.append(n)
    items = items + [n]
    items.append(0)
    return items

a = [1]
b = grow(a, 5)
```

<details><summary>Answers</summary>

1. (a) The frames are:
   - Global: `nums` → `[3, 1, 4]`.
   - `tally`: `items` → `[3, 1, 4]`.
   - `tally`: `items` → `[1, 4]`.
   - `tally`: `items` → `[4]`, `rest = 0`.

   The `tally([])` frame has already returned, so leave it out. `answer` doesn't exist yet.

   (b) 0 + 8 = 8, then 8 + 2 = 10, then 10 + 6 = **16**.
2. `a` is `[1, 5]`, because `append` mutated it. `b` is `[1, 5, 5, 0]`, because `items + [n]` built a new list and the local arrow moved to it. Two lists are still referenced, plus the temporary `[5]` literal, which is garbage.

</details>
