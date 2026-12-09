# Week 3 — Logs, math words, memory diagrams

**Midterm depth:** Q5 was a full memory diagram: nested lists, aliases, index assignment, `append`, and 5 lists. About 40% of the class scored 75% or more, and he called it a gimme. This is the topic to drill. Logs only appeared as "O(log n)" in Q8 and Q9.

## Logs and math words (short)

- \(\log_b n = x\) means \(b^x = n\). It counts how many times you divide n by b to reach 1. In computing, the default base is 2.
- If a fraction \(1/k\) survives each round, the number of rounds is \(\log_k n\).
- Pick the most specific word: constant, logarithmic, linear, quadratic, polynomial (n is the base, e.g. \(n^5\)), exponential (n is the exponent, e.g. \(3^n\)).

## Memory diagram rules

1. **Count list literals that run.** Each `[...]` in the code that executes is one new list. `x = y`, `x = y[i]`, and `x[i] = y` never create a list.
2. **Names are arrows.** Draw each variable once, with an arrow to its object.
3. **Each list is drawn once.** Two arrows to the same list both point at that one box.
4. **Numbers live inside the slot.** A slot holding a list holds an **arrow** to that list.
5. **Mutation** (`x.append`, `x[i] = ...`) changes the box. Everyone who points at it sees the change.
6. **Reassignment** (`x = ...`) only moves x's arrow.

He gives zero for any of these:

- A list drawn inside a list.
- An arrow to *part* of a list.
- Two arrows leaving one slot.
- A slot holding both a number and an arrow.
- An arrow pointing at a variable.

When you change a slot, **erase** the old arrow.

## What the picture looks like

Numbers sit **inside** the box. A slot that holds another list has an **arrow** out of that slot. Two names can point at one box. This is `b = a` then `a.append(9)`: one list, and both names see the 9.

```mermaid
flowchart LR
  a --> L["list<br/>0: 1<br/>1: 2<br/>2: 9"]
  b --> L
```

`a = [7]` afterwards only moves `a`. `b` stays on the old list. That is reassignment, not a change to the box.

```mermaid
flowchart LR
  a --> N["new list<br/>0: 7"]
  b --> L["old list<br/>0: 1<br/>1: 2<br/>2: 9"]
```

## How to work a Q5-style problem

1. Read the lines that create lists. Draw each list once, and name it for yourself (L1, L2, …).
2. For each later line, evaluate the **right side first**: follow the arrows to find the value or the list.
3. Then find the target slot by following the arrows on the left side, and overwrite that slot.
4. Re-count the lists at the end. The count must equal your step-1 count, plus any new literals that ran.

Midterm Q5 ends with 5 lists. `data[1]` and `data[2]` both point at `[14, 27, 27]`. The worked answer is in week 8.

## Midterm-style practice

Draw the final diagram, then give what `print(a, b, c)` shows.

```python
a = [1, 2]
b = [a, [3]]
c = b[1]
b[0][1] = c
c.append(a[0])
a = [7]
b[1] = a
```

<details><summary>Answer</summary>

There are 4 lists:

- L1 is the original `[1, 2]`.
- L2 is `[3]`.
- L3 is `b`'s outer list.
- L4 is `[7]`.

Step by step:

1. `c` → L2.
2. `b[0][1] = c` sets L1 to `[1, →L2]`.
3. `c.append(a[0])` appends 1, so L2 is `[3, 1]`.
4. `a = [7]` moves `a` to L4.
5. `b[1] = a` sets L3 to `[→L1, →L4]`.

Final:

- `a` → L4 `[7]`
- `b` → L3 `[→L1, →L4]`
- L1 is `[1, →L2]`
- `c` → L2 `[3, 1]`

Printed: `[7] [[1, [3, 1]], [7]] [3, 1]`.

`b`'s box is not drawn inside another box. Slot 0 and slot 1 are arrows. `a` and `b`'s slot 1 share L4. `c` and L1's slot 1 share L2.

```mermaid
flowchart LR
  a --> L4["L4<br/>0: 7"]
  b --> L3["L3"]
  c --> L2["L2<br/>0: 3<br/>1: 1"]
  L3 -->|"slot 0"| L1["L1<br/>0: 1"]
  L3 -->|"slot 1"| L4
  L1 -->|"slot 1"| L2
```

</details>

## Midterm Q5, drawn

Five lists, and no sixth. `data[1]` and `data[2]` are the same arrow.

```python
data = [[2, 5], [9], [14, 20, 27]]
left = [data[2], data[0]]
right = data[1]
left[1][0] = right[0]
data[1] = left[0]
right.append(left[0][2])
data[2][1] = right[1]
```

```mermaid
flowchart LR
  data --> D["data's list"]
  left --> LF["left's list"]
  right --> R["R<br/>0: 9<br/>1: 27"]
  D -->|"0"| X["X<br/>0: 9<br/>1: 5"]
  D -->|"1"| Y["Y<br/>0: 14<br/>1: 27<br/>2: 27"]
  D -->|"2"| Y
  LF -->|"0"| Y
  LF -->|"1"| X
```
