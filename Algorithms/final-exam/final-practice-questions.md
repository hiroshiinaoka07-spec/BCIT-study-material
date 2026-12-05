# Final exam practice questions — every week, in the style of the practice final and quizzes

These are new questions, modelled on the question types in [`../algorithms_practice_final_exam.pdf`](../algorithms_practice_final_exam.pdf) and [`../final_four_quizzes.pdf`](../final_four_quizzes.pdf):

- code ↔ memory diagrams
- linked-list rewiring and in-place methods
- frame snapshots at `# STOP HERE`
- worklist tree "mysteries"
- recursion traces
- recursive tree design
- sorting traces
- best/worst-case Big O

Worked solutions to the original questions are in [`final-study-guide.md`](final-study-guide.md).

Every answer here was checked by running the code in Python. Try each week before opening its answers. Give **one** final answer per question, because he marks the worst one if you write several.

Trees are written like this: `A → (B, C)` means A's children are B then C, left to right.

---

## Week 1 — Searching and tracing

**1.1 Trace.** What is printed?

```python
def squeeze(data):
    lo = 0
    hi = len(data) - 1
    count = 0
    while lo < hi:
        if data[lo] + data[hi] > 10:
            hi -= 1
        else:
            lo += 1
        count += 1
    return count, lo, hi

print(squeeze([1, 3, 5, 7, 9, 11]))
```

**1.2 Fill in the blanks** so this closed-interval binary search runs in O(log n).

```python
def binary_search(haystack, needle):
    lo = 0
    hi = ________
    while ________:
        mid = (lo + hi) // 2
        if haystack[mid] == needle:
            return mid
        elif haystack[mid] < needle:
            lo = ________
        else:
            hi = ________
    return None
```

**1.3 Trace.** Using your completed function on `[2, 5, 8, 12, 16, 23, 38, 56, 72, 91]`, list the values of `haystack[mid]` it checks when searching for **23**, then when searching for **60**.

**1.4 Best and worst case.** Give the best and worst case of `linear_search(arr, target)` in Big O, with a short justification for each.

<details><summary>Week 1 answers</summary>

**1.1** **`(5, 2, 2)`**. Trace:

| `lo` | `hi` | Sum | Action |
| --- | --- | --- | --- |
| 0 | 5 | 1 + 11 = 12 | `hi` → 4 |
| 0 | 4 | 1 + 9 = 10 | `lo` → 1 |
| 1 | 4 | 3 + 9 = 12 | `hi` → 3 |
| 1 | 3 | 3 + 7 = 10 | `lo` → 2 |
| 2 | 3 | 5 + 7 = 12 | `hi` → 2 |

Then `lo` equals `hi`, so the loop stops after 5 passes.

**1.2** `len(haystack) - 1`, `lo <= hi`, `mid + 1`, `mid - 1`.

**1.3** For 23 it checks 16, 56, 23 (found at index 5). For 60 it checks 16, 56, 72, then returns `None`.

**1.4**

- **Best case: O(1).** The target is the first element.
- **Worst case: O(n).** The target is last or absent, so every element is checked.

</details>

---

## Week 2 — Timing

**2.1** Name every problem with this benchmark.

```python
import time

before = time.perf_counter()
for trial in range(50):
    data = make_list(100000)
    linear_search(data, 5)
after = time.perf_counter()
print(after - before)
```

**2.2** What does `time.perf_counter()` return, what unit is the difference in, and why is a single reading meaningless?

**2.3** Searching `list(range(1024))` for **2000**: about how many elements does linear search check? About how many does binary search check?

<details><summary>Week 2 answers</summary>

**2.1** There are three problems:

- Building the list (`make_list`) is **inside the timed region**, so you mostly time the setup.
- There is **one total time** for 50 trials instead of a time per trial, so you can't report a mean or median.
- Target 5 may be found almost immediately. For the worst case, use an **absent** target, and try several input sizes.

**2.2** It returns a float of seconds from an arbitrary starting point. The difference `after - before` is in **seconds**. Only the difference between two readings means anything, because the starting point is arbitrary.

**2.3** Linear: all **1024**, because 2000 is absent. Binary: about **10–11** (log₂ 1024 = 10).

</details>

---

## Week 3 — Memory diagrams and logs

**3.1 Code from a diagram** (PF Q1 style). Write code that produces this diagram using **exactly three** lists.

```text
Global frame          Objects
  x ────────────────► L1 [ 5 | 6 ]
  y ────────────────► L2 [ • | • ]     (both slots → L1)
  z ────────────────► L3 [ 5 | 6 ]
```

**3.2 Code from a diagram.** Write code that produces this diagram using **exactly two** lists.

```text
  p ──► L1 [ 1 | • ]──► L2
  q ──► L2 [ 2 | • ]──► L1
```

**3.3 Trace and draw.** Draw the final diagram, say how many lists exist in total, and give the exact output.

```python
m = [[0], [1, 2]]
n = m[1]
m[0].append(5)
n[0] = m[0]
m = [n, m[0]]
n.append(3)
print(m, n)
```

**3.4** How many times can you halve 1000 (integer division) before reaching 1? Name the growth class of each: \(n^3\), \(2^n\), \(\log n\), \(5n\).

<details><summary>Week 3 answers</summary>

**3.1**

```python
x = [5, 6]
y = [x, x]
z = [5, 6]
```

`z = x` would be wrong: it would point at L1 instead of a separate box.

**3.2**

```python
p = [1, None]
q = [2, p]
p[1] = q
```

The cycle has to be closed **after** both lists exist.

**3.3** Four lists exist in total: L1 `[0]`, L2 `[1, 2]`, L3 (the original outer `m`), and L4 `[n, m[0]]`. L3 is unreachable at the end, so leave it off your diagram.

Final state:

- L1 = `[0, 5]`.
- `n` → L2 = `[→L1, 2, 3]`.
- `m` → L4 = `[→L2, →L1]`.

Printed: **`[[[0, 5], 2, 3], [0, 5]] [[0, 5], 2, 3]`**.

**3.4** **9** halvings: 1000 → 500 → 250 → 125 → 62 → 31 → 15 → 7 → 3 → 1. The growth classes are:

- \(n^3\) is polynomial (cubic).
- \(2^n\) is exponential.
- \(\log n\) is logarithmic.
- \(5n\) is linear.

</details>

---

## Week 4 — Big O

**4.1 Best and worst case** (W12 Q1 style). Give both, with a short justification. It looks quadratic, so be careful.

```python
def first_negative_pair(a):
    for i in range(len(a)):
        if a[i] < 0:
            for j in range(len(a)):
                if a[j] < 0 and j != i:
                    return (i, j)
    return None
```

**4.2 Annotate every line and combine** (midterm Q4 style).

```python
def g(lst):
    n = len(lst)
    for i in range(n):
        k = 1
        while k < n:
            k = k * 2
    for i in range(10):
        lst.append(i)
    return 0 in lst
```

**4.3** Give the Big O of each function, with a short justification.

```python
def countdown(n):
    if n <= 0:
        return 0
    return 1 + countdown(n - 3)

def digits(n):
    if n < 10:
        return 1
    return 1 + digits(n // 10)
```

<details><summary>Week 4 answers</summary>

**4.1**

- **Best case: O(1).** `a[0]` and `a[1]` are both negative. Then `i = 0` enters the inner loop and returns at `j = 1`.
- **Worst case: O(n).** The inner loop runs at most **once**:
  - With two or more negatives, the first negative's inner loop finds a pair and returns.
  - With zero or one negative, the inner loop runs at most one time.

  So the total is n + n = 2n, which is O(n). Measured: 200 steps for n = 100.

**4.2**

```python
def g(lst):
    n = len(lst)             # 1  (len is O(1))
    for i in range(n):       # n
        k = 1                # 1
        while k < n:         # log n   (k doubles)
            k = k * 2        # 1       while: log n
                             #         for: n · log n
    for i in range(10):      # 10 → constant
        lst.append(i)        # 1       for: 10 → O(1)
    return 0 in lst          # n   (scan)
# 1 + n log n + 1 + n  →  O(n log n)
```

**4.3**

- `countdown` is **O(n)**. n drops by a **constant** (3), so there are about n/3 calls, and dropping the constant gives n.
- `digits` is **O(log n)**. There is one call, n is **divided** by 10 each time, and the work per call is O(1). That's log₁₀ n calls.

</details>

---

## Week 5 — OO, nodes and linked lists

**5.1 Rewire and draw** (PF Q2 style). Initially `a → 1 → 2 → 3 → None` and `b → 7 → 8 → 9 → None`. Draw the final state: all variables, and every node still reachable.

```python
p = a.next
a.next = b.next
b.next = p.next
p.next = b
a = p
```

**5.2 Design** (PF Q3 style). Write `duplicate_each(self)` for the `Node` class. It inserts a copy of every original node right after it, so `4 → 7 → 2` becomes `4 → 4 → 7 → 7 → 2 → 2`. Do not replace the original nodes.

**5.3 Design.** Write `remove_adjacent_duplicates(self)`. It removes any node whose value equals the node **just before it**, so `3 → 3 → 5 → 5 → 5 → 3` becomes `3 → 5 → 3`. Assume `self` is the head.

**5.4 Trace.** What is printed?

```python
class Counter:
    def __init__(self, name):
        self.name = name
        self.count = 0
        self.partner = None

    def tick(self):
        self.count += 1
        if self.partner is not None:
            self.partner.count += 10

a = Counter("a")
b = Counter("b")
a.partner = b
b.partner = a
a.tick()
a.tick()
b.tick()
print(a.count, b.count)
```

<details><summary>Week 5 answers</summary>

**5.1**

| Line | Change |
| --- | --- |
| `p = a.next` | `p` → N2 |
| `a.next = b.next` | N1.next → N8 |
| `b.next = p.next` | N7.next → N3 |
| `p.next = b` | N2.next → N7 |
| `a = p` | `a` → N2 |

```text
a ──┐
p ──┴──► [2 | •]──► [7 | •]──► [3 | None]
                      ▲
b ────────────────────┘
```

`a` and `p` → the 2 node, which leads to 7 → 3 → None, and `b` → the 7 node. Nodes 1, 8 and 9 are unreachable (only node 1 points at 8), so leave them out.

**5.2**

```python
def duplicate_each(self):
    curr = self
    while curr is not None:
        copy = Node(curr.value)
        copy.next = curr.next
        curr.next = copy
        curr = copy.next         # skip over the copy
```

**5.3**

```python
def remove_adjacent_duplicates(self):
    curr = self
    while curr.next is not None:
        if curr.next.value == curr.value:
            curr.next = curr.next.next    # remove, but DON'T move: the new next may also match
        else:
            curr = curr.next
```

Moving `curr` forward after every removal would leave `3 → 5 → 5 → 3`.

**5.4** **`12 21`**:

- The first `a.tick()` makes a = 1, b = 10.
- The second makes a = 2, b = 20.
- `b.tick()` makes b = 21, a = 12.

</details>

---

## Week 6 — Stacks, queues and iterative tree code

All questions use this tree: `P → (Q, R, S)`, `Q → (T, U)`, `S → (V)`, `T → (W, X, Y)`, `V → (Z)`.

```text
            P
        /   |   \
       Q    R    S
      / \        |
     T   U       V
   / | \         |
  W  X  Y        Z
```

**6.1 Mystery** (W7 Q1 style). What does `mystery(P)` return? Describe in plain English what it computes for any tree.

```python
def mystery(root):
    pending = [root]
    best = 0
    while pending:
        node = pending.pop()
        best = max(best, len(node.children))
        pending.extend(node.children)
    return best
```

**6.2 Mystery** (W7 Q2 style). What list does `mystery(P)` return?

```python
def mystery(root):
    pending = [(root, 0)]
    out = []
    while pending:
        node, d = pending.pop()
        if len(node.children) == 0:
            out.append(d)
        for child in node.children:
            pending.append((child, d + 1))
    return out
```

**6.3** In 6.2, `pending.pop()` is changed to `pending.pop(0)`. What list is returned now, and what kind of traversal is it?

**6.4 Vocabulary.** Give the leaves, the depth of Z, the height of the tree, the ancestors of X, the size of the subtree at Q, and the siblings of T.

**6.5 Design (iterative, no recursion).** Write `count_at_depth(self, k)`, which returns how many nodes are exactly `k` edges below `self`. What does `P.count_at_depth(3)` return?

<details><summary>Week 6 answers</summary>

**6.1** It returns **3**. It computes the **largest number of children any single node has**. P and T both have 3.

**6.2** **`[3, 1, 2, 3, 3, 3]`**. It records the depth of each leaf in **stack (DFS) order**, and children come out right to left: Z (3), R (1), U (2), Y (3), X (3), W (3).

**6.3** **`[1, 2, 3, 3, 3, 3]`**. With a **queue** it's a **BFS**, so leaves come out level by level: R, U, W, X, Y, Z.

**6.4**

| Question | Answer |
| --- | --- |
| Leaves | W, X, Y, U, R, Z |
| Depth of Z | 3 |
| Height of the tree | 3 |
| Ancestors of X | T, Q, P |
| Size of the subtree at Q | 6 (Q, T, U, W, X, Y) |
| Siblings of T | U |

**6.5**

```python
def count_at_depth(self, k):
    stack = [(self, 0)]
    count = 0
    while stack:
        node, d = stack.pop()
        if d == k:
            count += 1
        for child in node.children:
            stack.append((child, d + 1))
    return count
```

`P.count_at_depth(3)` returns **4** (W, X, Y, Z).

</details>

---

## Week 7 — Recursion and stack frames

**7.1 Frame snapshot** (W7 Q3 style). Draw ONE diagram at `# STOP HERE`: the global frame and every active frame, with every variable assigned so far.

```python
base = 4

def first(a):
    b = a * 3
    c = second(b - 2, a)
    return c + b

def second(a, b):
    total = a + b
    # STOP HERE
    return total * 2

result = first(base)
```

**7.2 Trace** (W7 Q4 style). What is printed?

```python
def mystery(n):
    if n <= 0:
        return "."
    if n % 3 == 0:
        return mystery(n - 1) + "*"
    return str(n) + mystery(n - 2)

print(mystery(7))
```

**7.3 Frame snapshot with two calls** (PF Q4 style). Draw the frames the **first** time execution reaches `# STOP HERE`, then again the **second** time. What is `total` at the end?

```python
def count(n):
    if n <= 1:
        # STOP HERE
        return n
    left = count(n - 1)
    right = count(n - 2)
    return left + right + 1

total = count(3)
```

**7.4** After this runs, what are `a` and `b`, is `a is b` true, and how many lists exist?

```python
def build(items, n):
    if n == 0:
        return items
    items.append(n)
    return build(items, n - 1)

a = []
b = build(a, 3)
```

<details><summary>Week 7 answers</summary>

**7.1**

```text
Global frame
  base     4
  first    → function first(a)
  second   → function second(a, b)
           (result not assigned yet)

first
  a        4
  b        12
           (c not assigned yet)

second
  a        10
  b        4
  total    14
```

`result` ends up as 28 + 12 = 40, but it isn't assigned at the snapshot.

**7.2** **`752.*`**:

- `mystery(7)` = "7" + `mystery(5)`.
- `mystery(5)` = "5" + `mystery(3)`.
- `mystery(3)` (divisible by 3) = `mystery(2)` + "*".
- `mystery(2)` = "2" + `mystery(0)` = "2.".

**7.3** First STOP:

```text
Global frame   (total not assigned yet)
count   n 3
count   n 2
count   n 1
```

Second STOP. `count(1)` has returned 1 into `left`:

```text
Global frame   (total not assigned yet)
count   n 3
count   n 2   left 1
count   n 0
```

At the end, `count(2)` = 1 + 0 + 1 = 2 and `count(3)` = 2 + 1 + 1 = 4, so **`total` is 4**.

**7.4** `a` and `b` are both **`[3, 2, 1]`**, and **`a is b` is `True`**. There is only **one** list: every call appends to the same list and finally returns it.

</details>

---

## Week 8 — Midterm skills, again

**8.1 Trace** (midterm Q1 style). What is printed?

```python
def rearrange(data):
    left = 0
    right = len(data) - 1
    while left < right:
        if data[left] < data[right]:
            data[left], data[right] = data[right], data[left]
        left += 2
        right -= 1

data = [3, 9, 1, 8, 2, 7, 4]
rearrange(data)
print(data)
```

**8.2 Linked-list design** (midterm Q3 style). Write `max_gap(head)`, which returns the largest absolute difference between two **adjacent** values. Assume at least two nodes. Do not convert to a Python list. What does it return for `4 → 9 → 7 → 1 → 3`?

<details><summary>Week 8 answers</summary>

**8.1** **`[4, 9, 7, 8, 2, 1, 3]`**:

- `left` 0, `right` 6: 3 < 4, so swap.
- `left` 2, `right` 5: 1 < 7, so swap.
- `left` 4, `right` 4: the loop stops.

**8.2**

```python
def max_gap(head):
    best = 0
    while head.next is not None:
        best = max(best, abs(head.value - head.next.value))
        head = head.next
    return best
```

It returns **6** (the gap between 7 and 1).

</details>

---

## Week 9 — More recursion

**9.1 Trace** (W9 Q1 style). What does `mystery([5, 3, 4, 1])` return?

```python
def mystery(values):
    if len(values) == 1:
        return values[0]
    return values[0] * 2 - mystery(values[1:])
```

**9.2 Exact output** (W9 Q2 style). What does `wave("PLANET")` print? Then `wave("ROBOT")`?

```python
def wave(s):
    if len(s) <= 1:
        print("[" + s + "]")
        return
    print(s[0] + s[-1])
    wave(s[1:-1])
    print(s[-1])
```

**9.3 Tree trace** (W9 Q4 style). Tree: `1 → (2, 3)`, `2 → (4)`, `3 → (5, 6)`. What does `weigh(root, 1)` return?

```python
def weigh(node, depth):
    total = node.value * depth
    for child in node.children:
        total += weigh(child, depth + 1)
    return total
```

**9.4 Pre vs post** (W9 Q3 style). Tree: `K → (L, M)`, `L → (N, O)`, `M → (P)`. Give the pre-order and post-order outputs. Is post-order the reverse of pre-order here?

**9.5 Design (recursive).** Write `max_value(self)`, which returns the largest value in the subtree, and `height(self)`, where a leaf has height 0.

**9.6** What does `stars(3)` print?

```python
def stars(n):
    if n <= 0:
        return
    stars(n - 1)
    print("*" * n)
    stars(n - 2)
```

<details><summary>Week 9 answers</summary>

**9.1** **11**. Bottom up:

- `[1]` → 1.
- `[4, 1]` → 8 − 1 = 7.
- `[3, 4, 1]` → 6 − 7 = −1.
- `[5, 3, 4, 1]` → 10 − (−1) = 11.

**9.2** `wave("PLANET")` prints these lines:

```text
PT
LE
AN
[]
N
E
T
```

`wave("ROBOT")` prints:

```text
RT
OO
[B]
O
T
```

The lines before the call print outside-in. The lines after the call print the **last** letters in reverse order as the calls return.

**9.3** **56**: 1·1 + 2·2 + 3·2 + 4·3 + 5·3 + 6·3.

**9.4**

- Pre-order: K L N O M P.
- Post-order: N O L P M K.

**No.** The reverse of pre-order is P M O N L K. Post-order still visits children left to right.

**9.5**

```python
def max_value(self):
    best = self.value
    for child in self.children:
        best = max(best, child.max_value())
    return best

def height(self):
    h = 0
    for child in self.children:
        h = max(h, 1 + child.height())
    return h
```

**9.6** Four lines: `*`, `**`, `***`, `*`. `stars(2)` prints `*` then `**`. Then `***` prints. Then `stars(1)` prints `*`.

</details>

---

## Week 10 — Selection, bubble and insertion sort

**10.1** Give the list after each outer pass of selection sort on `[6, 2, 8, 1, 5]`.

**10.2** Give the list after each outer pass of insertion sort on `[3, 7, 4, 9, 1]`, and the total number of swaps.

**10.3 Fill in the blanks.**

```python
def selection_sort(seq):
    for i in range(len(seq)):
        min_index = ________
        for j in range(________, len(seq)):
            if seq[j] < seq[min_index]:
                ________
        seq[i], seq[min_index] = seq[min_index], seq[i]
```

**10.4 Best and worst case** (W12 Q1 style). Give them for insertion sort and for selection sort, with a short justification.

**10.5** What does `[5, 1, 4, 2, 8, 0]` become after **one** left-to-right bubble pass?

<details><summary>Week 10 answers</summary>

**10.1** After each pass:

1. `[1, 2, 8, 6, 5]`
2. `[1, 2, 8, 6, 5]` (2 is already the minimum)
3. `[1, 2, 5, 6, 8]`
4. no change
5. no change

**10.2** After each pass:

1. `[3, 7, 4, 9, 1]` (0 swaps)
2. `[3, 4, 7, 9, 1]` (1 swap)
3. no change (0 swaps)
4. `[1, 3, 4, 7, 9]` (4 swaps)

That's **5 swaps** in total.

**10.3** `i`, `i + 1`, `min_index = j`.

**10.4**

- **Insertion sort:** best **O(n)** on sorted input, because the `while` stops at once on every pass. Worst **O(n²)** on reverse-sorted input, n(n − 1)/2 swaps.
- **Selection sort:** best and worst are both **O(n²)**, because it always scans all of the unsorted part.

**10.5** **`[1, 4, 2, 5, 0, 8]`**. The 8 ends up at the end.

</details>

---

## Week 11 — Python sorting and bubble sort

**11.1** Give each result.

```python
w = ["dog", "Cat", "ant", "Bee"]
sorted(w)                                                     # (a)
sorted(w, key=str.lower)                                      # (b)
sorted(["banana", "ox", "pear", "elephant"], key=lambda s: s[-1])   # (c)
sorted(["bb", "a", "cc", "d"], key=len, reverse=True)         # (d)
r = [3, 1, 2]
res = r.sort()                                                # (e) res and r?
```

**11.2** What does `[6, 3, 8, 2, 7, 1]` look like after **two** complete bubble passes?

**11.3 Tree method** (W11 Q3 style). Tree: `A → (B, C)`, `B → (D, E)`, `C → (F)`. What does `A.mystery()` return? Describe it in plain English.

```python
def mystery(self):
    result = [self.value]
    for child in self.children:
        result = child.mystery() + result
    return result
```

**11.4 Design (recursive)** (W11 Q4 style). Write `count_branching(self)`, which counts the nodes with **two or more** children. This is the recursive version of W7 Q1. What does it return on the Week 6 tree (P)?

<details><summary>Week 11 answers</summary>

**11.1**

- (a) `['Bee', 'Cat', 'ant', 'dog']`. Uppercase letters sort before lowercase.
- (b) `['ant', 'Bee', 'Cat', 'dog']`.
- (c) `['banana', 'pear', 'elephant', 'ox']`. The last letters are a, r, t, x.
- (d) `['bb', 'cc', 'a', 'd']`. The sort is stable even with `reverse=True`, so equal lengths keep their original order.
- (e) `res` is `None` and `r` is `[1, 2, 3]`.

**11.2** After pass 1: `[3, 6, 2, 7, 1, 8]`. After pass 2: **`[3, 2, 6, 1, 7, 8]`**.

**11.3** It returns **`['F', 'C', 'E', 'D', 'B', 'A']`**. That is the **pre-order reversed**: each child's list is put in **front** of everything collected so far. Pre-order is A B D E C F.

**11.4**

```python
def count_branching(self):
    total = 1 if len(self.children) >= 2 else 0
    for child in self.children:
        total += child.count_branching()
    return total
```

On the Week 6 tree it returns **3** (P, Q and T).

</details>

---

## Week 12 — Logs in code and mergesort

**12.1 Best and worst case** (W12 Q1 style). Give both for each function, with a short justification.

```python
def is_sorted(a):
    for i in range(len(a) - 1):
        if a[i] > a[i + 1]:
            return False
    return True

def count_equal_pairs(a):
    count = 0
    for i in range(len(a)):
        for j in range(i + 1, len(a)):
            if a[i] == a[j]:
                count += 1
    return count
```

**12.2 Big O** (W12 Q3 style). Give the time complexity of each, with a short justification.

```python
def f(n):
    if n <= 1:
        return 0
    return f(n // 2) + f(n // 2)

def h(lst):
    if len(lst) <= 1:
        return 0
    return 1 + h(lst[:len(lst) // 2])
```

**12.3 Mergesort** (W12 Q4 style). For `merge_sort([8, 3, 5, 1, 9, 2, 7])` (splitting with `half = len // 2`), what two lists are passed to the **final** call to `merge`? What two lists are passed to the **first** call to `merge`? How many calls to `merge` happen in total?

**12.4 Merge trace.** For `merge([2, 4, 4, 10], [1, 4, 6])` using the Lab 11B merge (`<=` takes from the left), list each value in the order it is appended, and which list it came from.

<details><summary>Week 12 answers</summary>

**12.1** For `is_sorted`:

- **Best case: O(1).** The first pair is out of order.
- **Worst case: O(n).** The list is sorted, so it checks all n − 1 pairs.

For `count_equal_pairs`:

- Best and worst are **both O(n²)**. There is no early exit, so it always checks all n(n − 1)/2 pairs.
- Compare `has_duplicate` in W12 Q1, which returns early.

**12.2**

- `f` is **O(n)**. There are **two** calls on half the size, so the calls form a full tree with about 2n calls (2047 calls for n = 1024). Halving alone does not make it log n.
- `h` makes log n calls, but each slice **copies** half of what's left. That's n/2 + n/4 + … ≈ n, so it's **O(n)**.

**12.3**

- **Final merge:** `merge([3, 5, 8], [1, 2, 7, 9])`. The list splits into `[8, 3, 5]` and `[1, 9, 2, 7]`, and each half is sorted first.
- **First merge:** `merge([3], [5])`. It comes from sorting `[8, 3, 5]`, which splits into `[8]` and `[3, 5]`.
- **6** merges in total, one for every list of length 2 or more that gets split.

**12.4** The appends, in order:

1. 1 (right)
2. 2 (left)
3. 4 (left)
4. 4 (left)
5. 4 (right)
6. 6 (right)
7. 10 (left, from the leftover tail)

Result: `[1, 2, 4, 4, 4, 6, 10]`.

</details>
