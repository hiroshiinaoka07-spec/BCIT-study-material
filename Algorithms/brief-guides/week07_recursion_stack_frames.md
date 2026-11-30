# Week 7 — Recursion and stack frames

## Terms

- **Base case**: a situation solved without calling yourself.
- **Recursive case**: a situation where you call yourself on a smaller problem. It must make progress toward a base case, or you get a `RecursionError`.
- A case is a **situation**, not a line of code. You need at least one of each. More is fine.
- A recursive **call** is not a recursive **case**. One case can make several calls.

Three questions when you write one:

1. What can I answer right away?
2. What smaller problem can I hand to myself?
3. Suppose that call works. What do I do with its answer?

## Examples

```python
def countdown(n):
    message = "Counting down from " + str(n)
    if n == 0:
        return            # before the print, so 0 never prints
    print(message)
    countdown(n - 1)
```

```python
def reverse(text):
    if text == "":
        return ""
    rest = reverse(text[1:])
    return rest + text[0]     # you still have to combine
```

`reverse("cat")`: `""` gives `"t"`, then `"ta"`, then `"tac"`.

```python
def mystery(n):
    if n <= 0:
        return "!"
    if n % 2 == 0:
        return mystery(n - 1)
    return str(n) + mystery(n - 2)
# mystery(8) -> "1357!"
```

## Stack frames

- The global frame holds top-level names.
- **Every call gets its own frame** with its own parameters and locals. Same names in different frames are different variables.
- A frame disappears when the call returns, last in, first out.
- Arguments are copied into parameters. Assigning a parameter (`n = n + n`) never changes the caller's variable.
- With lists, the copy is an arrow. `items.append(...)` changes the caller's list. `items = [...]` only moves the local arrow.

```python
def change(items):
    items.append("B")     # mutates the shared list
    items = ["C"]         # local arrow moves
    items.append("D")
    return items

letters = ["A"]
other = change(letters)   # letters ['A', 'B'], other ['C', 'D']
```

## Snapshot questions ("draw it at this line")

Draw the global frame plus every frame that is **still running**. Leave out frames that already returned.

`first(3)` calls `second(5)`, which calls `third(15)`. `third` returns 44, `second` returns 39, and `first` returns 44. At a print inside `second` after `third` returned, draw global, `first`, and `second` only.

Methods are calls too. `red.move_to(blue, 4)` gets a frame where `self` is red. Its call to `other.receive` gets another frame where `self` is blue.

Draw dicts like objects, with keys as the slots.

## Worklist loops (quiz)

- `pending.pop()` is a stack, so DFS. Appending children left to right means the **rightmost** child is visited first.
- `pop(0)` or `popleft()` is a queue, so BFS.
- `(node, depth)` pairs let you act only at a given depth.

Say what the loop returns and what it computes in English. For example: "counts nodes with 2+ children."

## Quick check

1. `reverse("hi")`. Give `rest` and `result` in each frame.
2. When `third` is running, how many function frames exist?

<details><summary>Answers</summary>

1. `""` returns `""`. Then `text = "i"`, `rest = ""`, result `"i"`. Then `text = "hi"`, `rest = "i"`, result `"ih"`.
2. Three (`first`, `second`, `third`), plus the global frame.

</details>
