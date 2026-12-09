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

A frame is a box of names. The newest call is the bottom box. This is `second`, just after `third` has returned, so `third`'s frame is gone:

```python
def first(n):
    value = n + 2
    result = second(value)
    return value + result

def second(n):
    value = n * 3
    result = third(value)
    # SNAPSHOT: third has returned
    return result - n

def third(n):
    return (n + 7) * 2

answer = first(3)
```

```mermaid
flowchart TB
  subgraph Global
    g["answer not assigned yet"]
  end
  subgraph first["first — still waiting"]
    f["n = 3<br/>value = 5"]
  end
  subgraph second["second — running"]
    s["n = 5<br/>value = 15<br/>result = 44"]
  end
  Global --> first --> second
```

`third(15)` returned 44 and its frame is not in the picture. `second` will return `44 - 5 = 39`, then `first` returns `5 + 39 = 44`.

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

`append("B")` edits the one list both names share. `items = ["C"]` then moves only the arrow inside the `change` frame, so `"D"` never lands on `letters`.

```mermaid
flowchart LR
  letters --> old["list<br/>0: A<br/>1: B"]
  other --> neu["list<br/>0: C<br/>1: D"]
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

   `nums` and the oldest `items` are two arrows to **one** list. Each `items[1:]` made a new list. The empty list died with the frame that returned.

```mermaid
flowchart TB
  subgraph Global
    nums["nums"]
  end
  subgraph t1["tally — waiting on the call"]
    i1["items"]
  end
  subgraph t2["tally — waiting"]
    i2["items"]
  end
  subgraph t3["tally — stopped here"]
    i3["items"]
    r3["rest = 0"]
  end
  nums --> L1["[3, 1, 4]"]
  i1 --> L1
  i2 --> L2["[1, 4]"]
  i3 --> L3["[4]"]
  Global --> t1 --> t2 --> t3
```

   (b) 0 + 8 = 8, then 8 + 2 = 10, then 10 + 6 = **16**.

2. `a` is `[1, 5]`, because `append` mutated it. `b` is `[1, 5, 5, 0]`, because `items + [n]` built a new list and the local arrow moved to it. Two lists are still referenced. The temporary `[5]` from `[n]` is garbage, so leave it out.

```mermaid
flowchart LR
  a --> A["list<br/>0: 1<br/>1: 5"]
  b --> B["list<br/>0: 1<br/>1: 5<br/>2: 5<br/>3: 0"]
```

</details>
