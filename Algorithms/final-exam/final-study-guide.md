# Final exam study guide — practice final + the last four quizzes

This guide covers every question in the two new files:

- [`../algorithms_practice_final_exam.pdf`](../algorithms_practice_final_exam.pdf) — 4 questions (PF Q1–Q4).
- [`../final_four_quizzes.pdf`](../final_four_quizzes.pdf) — the Week 7, 9, 11 and 12 quizzes (4 questions each).

Every answer below was checked by running the code in Python. More practice in the same style, for every week: [`final-practice-questions.md`](final-practice-questions.md).

## What these files say the final tests

| Skill | Questions | Weekly guide |
| --- | --- | --- |
| Memory diagrams: lists, nodes, frames | PF Q1, PF Q2, PF Q4, W7 Q3 | [week 3](../brief-guides/week03_logs_mathwords_memory.md), [week 5](../brief-guides/week05_oo_review_linked_lists.md), [week 7](../brief-guides/week07_recursion_stack_frames.md) |
| Linked-list method that changes the list in place | PF Q3 | [week 5](../brief-guides/week05_oo_review_linked_lists.md) |
| Worklist (stack) loops over a tree: "what does it return, and what does it compute?" | W7 Q1, W7 Q2 | [week 6](../brief-guides/week06_stacks_queues_trees.md) |
| Tracing recursion that builds a string, a number, or printed output | W7 Q4, W9 Q1, W9 Q2 | [week 7](../brief-guides/week07_recursion_stack_frames.md), [week 9](../brief-guides/week09_more_recursion.md) |
| Recursive tree methods: trace and design | W9 Q3, W9 Q4, W11 Q3, W11 Q4 | [week 9](../brief-guides/week09_more_recursion.md) |
| Sorting: `key=`, a bubble pass, insertion sort, mergesort | W11 Q1, W11 Q2, W12 Q2, W12 Q4 | [week 10](../brief-guides/week10_lab10_simple_sorts.md), [week 11](../brief-guides/week11_python_sorting_bubble_sort.md), [week 12](../brief-guides/week12_logs_in_code_mergesort.md) |
| Big O: best and worst case, recursion that halves | W12 Q1, W12 Q3 | [week 4](../brief-guides/week04_big_o.md), [week 12](../brief-guides/week12_logs_in_code_mergesort.md) |

Diagrams are the biggest theme: three of the four practice-final questions are drawings. Practise them in [Python Tutor](https://pythontutor.com/) until yours match every time.

---

## 1. Code that produces a list diagram (PF Q1)

**The question:** write code that produces this diagram, creating **exactly three** list objects.

```text
Global frame          Objects
  c ────────────────► L1 [ 3 | 7 ]
  a ────────────────► L2 [ • | • | • ]
                           │   │   └──► L3
                           │   └──────► L1
                           └──────────► L3
  b ────────────────► L3 [ 3 | 7 ]
```

**Rules that solve it:**

- Every list literal `[...]` that runs makes **one new box**. Assignment (`x = y`) only copies an arrow.
- Two arrows into the **same** box mean the same object. Two boxes that *look* equal (`[3, 7]` twice) are **different** objects and need two literals.
- Build the inner lists first, then the list that points at them.

**Answer:**

```python
c = [3, 7]
b = [3, 7]
a = [b, c, b]
```

Three literals give three lists. `a[0] is a[2]` is `True` (both are L3), `a[1] is c` is `True`, and `a[0] is c` is `False`, even though both print `[3, 7]`.

**Traps:**

- `b = c` would merge L1 and L3 into one box, so only two lists.
- `a = [[3, 7], c, [3, 7]]` makes slots 0 and 2 point at two **different** new lists, and `b` still needs its own. That's the wrong shape and too many lists.
- `b = c[:]` or `b = list(c)` is also correct: copying makes a new list even without a literal.

---

## 2. Rewiring linked-list nodes (PF Q2)

**Starting state:** `a → 2 → 4 → 6 → None` and `b → 1 → 3 → 5 → None`.

```python
p = a.next
q = b.next
a.next = b
b.next = p
p.next = q
b = q.next
q.next = None
```

**Method:** name each node by its value (N2, N4, …). For each line, evaluate the **right side first** using the arrows as they are *right now*, then move exactly one arrow.

| Line | What changes |
| --- | --- |
| `p = a.next` | `p` → N4 |
| `q = b.next` | `q` → N3 |
| `a.next = b` | N2.next → N1 |
| `b.next = p` | N1.next → N4 |
| `p.next = q` | N4.next → N3 (N6 is now cut off) |
| `b = q.next` | `b` → N5 (N3's next is still N5 at this point) |
| `q.next = None` | N3.next = None |

**Final diagram** (only what's reachable from a variable):

```text
a ──► [value 2 | next •]──► [value 1 | next •]──► [value 4 | next •]──► [value 3 | next None]
                                                      ▲                     ▲
p ────────────────────────────────────────────────────┘                     │
q ──────────────────────────────────────────────────────────────────────────┘
b ──► [value 5 | next None]
```

So `a → 2 → 1 → 4 → 3 → None`, `p` → the 4 node, `q` → the 3 node, and `b → 5 → None`.

**Traps:**

- Drawing N6. Nothing points at it any more, and the question asks only for reachable nodes.
- Drawing `a.next` or `b.next` as if it were a variable. Only `a`, `b`, `p` and `q` are names.
- Pointing an arrow at a variable instead of at a node.
- Doing `b = q.next` *after* `q.next = None` in your head. Order matters.

---

## 3. A linked-list method that inserts nodes (PF Q3)

**Task:** `insert_zeros(self)` puts a new `0` node after every **original** node: `4 → 7 → 2` becomes `4 → 0 → 7 → 0 → 2 → 0`. Original values can be zero.

```python
def insert_zeros(self):
    curr = self
    while curr is not None:
        new_node = Node(0)
        new_node.next = curr.next     # 1. new node points at the rest of the list
        curr.next = new_node          # 2. then hook it in after curr
        curr = new_node.next          # 3. jump OVER the new node to the next original
```

| `curr` on | After that pass |
| --- | --- |
| 4 | `4 → 0 → 7 → 2` |
| 7 | `4 → 0 → 7 → 0 → 2` |
| 2 | `4 → 0 → 7 → 0 → 2 → 0` |
| `None` | loop ends |

**Traps:**

- `curr = curr.next` lands on the new zero, which then gets its own zero, and so on forever.
- Swapping lines 1 and 2 loses the rest of the list (`curr.next` is already overwritten).
- Testing `if curr.value == 0` to skip the inserted nodes fails, because original nodes may also be 0. Skip by **position** (step 3), not by value.
- Building a Python list or new nodes for the originals breaks "modify without replacing."

It runs in O(n): each original node is visited once, and each insert is O(1).

---

## 4. One frame snapshot at `# STOP HERE` (W7 Q3, PF Q4)

**Rules:**

- Draw the **global frame** plus **every call that has started but not returned**.
- Each frame shows only the variables **assigned so far** in that call.
- A call that already returned is gone, even if it ran earlier.
- The same name in two frames means two different variables.

### W7 Q3

```python
start = 3

def outer(x):
    total = x + 8
    saved = inner(total + 2)
    return saved + x

def inner(total):
    x = total * 2
    saved = x - 5
    # STOP HERE
    return saved

answer = outer(start)
```

```text
Global frame
  start   3
  outer   → function outer(x)
  inner   → function inner(total)
          (answer not assigned yet)

outer
  x       3
  total   11
          (saved not assigned yet: inner hasn't returned)

inner
  total   13
  x       26
  saved   21
```

`outer` and `inner` are global variables that point at function objects (Python Tutor draws them). The practice final says you can leave the function definitions out. Including them is safe.

**Traps:** giving `outer` a `saved`, giving `answer` a value (it ends up 24, but not yet), or mixing up the two `x`s and two `total`s.

### PF Q4

```python
def mystery(n):
    if n == 0:
        # STOP HERE
        return 1
    if n == 1:
        return 2
    a = mystery(n - 1)
    b = mystery(n - 2)
    return a + b

answer = mystery(4)
```

Order of calls: `mystery(4)` → `mystery(3)` → `mystery(2)` → `mystery(1)` **returns 2** → back in `mystery(2)`, `a = 2` → `mystery(0)` → **STOP**.

```text
Global frame
          (answer not assigned yet)

mystery   n 4
mystery   n 3
mystery   n 2    a 2
mystery   n 0
```

**Traps:**

- Drawing a `mystery(1)` frame. It already returned.
- Giving the `n = 3` or `n = 4` frame an `a`. Their first calls haven't finished.
- Giving `answer` a value (it ends up 8).

---

## 5. Worklist loops over a tree (W7 Q1, W7 Q2)

The quiz tree (children listed left to right):

```text
              A
         /    |    \
        B     C     D
       / \    |    / \
      E   F   G   H   I
         / \      |   |
        J   K     L   M
```

`pending.pop()` takes from the end, so this is a **stack**, which means DFS. Children pushed left to right come back out **right to left**.

### W7 Q1

```python
def mystery(root):
    pending = [root]
    answer = 0
    while pending:
        node = pending.pop()
        if len(node.children) >= 2:
            answer += 1
        pending.extend(node.children)
    return answer
```

- **(a)** It returns **4** (A, B, D and F each have two or more children).
- **(b)** It counts **how many nodes have at least two children**. Every node is visited once, so the order doesn't matter for a count.

### W7 Q2

```python
def mystery(root):
    pending = [(root, 0)]
    awesome = []
    while pending:
        node, flavour = pending.pop()
        if flavour == 2:
            awesome.append(len(node.children))
        for child in node.children:
            pending.append((child, flavour + 1))
    return awesome
```

`flavour` is the node's **depth**. Only depth-2 nodes (E, F, G, H, I) are recorded. The stack visits them **right to left**: I, H, G, F, E.

Answer: **`[1, 1, 0, 2, 0]`** (I has 1 child, H has 1, G has 0, F has 2, E has 0).

**Trap:** writing them left to right (`[0, 2, 0, 1, 1]`). That would be the answer for a queue, or for pushing children in reverse.

---

## 6. Tracing recursion (W7 Q4, W9 Q1, W9 Q2)

Method: write each call on its own line, go **down** until you reach a base case, then fill in return values **coming back up**.

### W7 Q4

```python
def mystery(n):
    if n <= 0:
        return "!"
    if n % 2 == 0:
        return mystery(n - 1)
    tail = mystery(n - 2)
    return str(n) + tail

print(mystery(8))
```

| Call | Rule used | Returns |
| --- | --- | --- |
| `mystery(8)` | even → `mystery(7)` | `"7531!"` |
| `mystery(7)` | odd → `"7" + mystery(5)` | `"7531!"` |
| `mystery(5)` | `"5" + mystery(3)` | `"531!"` |
| `mystery(3)` | `"3" + mystery(1)` | `"31!"` |
| `mystery(1)` | `"1" + mystery(-1)` | `"1!"` |
| `mystery(-1)` | base case | `"!"` |

Printed: **`7531!`**

### W9 Q1

```python
def mystery(values):
    if values == []:
        return 0
    return values[0] - mystery(values[1:])
```

Work from the bottom up: `[]` → 0, `[2]` → 2 − 0 = 2, `[9, 2]` → 9 − 2 = 7, `[4, 9, 2]` → 4 − 7 = −3, `[11, 4, 9, 2]` → 11 − (−3) = **14**.

The shortcut is that it computes the alternating sum 11 − 4 + 9 − 2. Trace it anyway, because the sign flips are where people slip.

### W9 Q2

```python
def echoes(s):
    if s == "":
        print("-")
        return
    print(s[0])
    echoes(s[1:])
    print(s[0].lower())

echoes("STAR")
```

The print **before** the call happens on the way **down**, in order. The print **after** the call happens on the way back **up**, in reverse.

```text
S
T
A
R
-
r
a
t
s
```

---

## 7. Recursive tree methods (W9 Q3, W9 Q4, W11 Q3, W11 Q4)

### W9 Q3 — pre-order vs post-order

```python
def dfs_orange(self):           def dfs_potato(self):
    print(self.value)               for child in self.children:
    for child in self.children:         child.dfs_potato()
        child.dfs_orange()          print(self.value)
```

Both print **every node exactly once**, but in a different order:

- `dfs_orange` is **pre-order**: each node is printed **before** its descendants, so the root comes **first**.
- `dfs_potato` is **post-order**: each node is printed **after** all its descendants, so the root comes **last** and leaves come before their parents.

Post-order is **not** just pre-order reversed. Children still go left to right in both.

### W9 Q4 — `score`

```python
def score(node):
    result = node.value
    for child in node.children:
        result += 2 * score(child)
    return result
```

```text
        2
      /   \
     3     4
    / \     \
   5   1     6
```

Bottom up:

- Leaves return their own value: 5, 1, 6.
- Node 3: 3 + 2·5 + 2·1 = 15.
- Node 4: 4 + 2·6 = 16.
- Root: 2 + 2·15 + 2·16 = **64**.

### W11 Q3 — what does `A.mystery()` return?

```python
def mystery(self):
    if len(self.children) == 0:
        return [self.value]
    result = []
    for child in self.children:
        result += child.mystery()
    return result
```

Tree: A → (B, C), B → (D, E), C → F.

- Leaves return `[D]`, `[E]`, `[F]`.
- B joins its children's lists into `['D', 'E']`, and C gives `['F']`.
- A returns **`['D', 'E', 'F']`**. Internal nodes never add themselves.

So it returns the **leaf values from left to right**.

### W11 Q4 — design `count_one_child(self)`

```python
def count_one_child(self):
    total = 1 if len(self.children) == 1 else 0     # does THIS node count?
    for child in self.children:
        total += child.count_one_child()            # use every child's answer
    return total
```

On the W11 Q3 tree it returns 1 (only C). On the W7 tree it returns 3 (C, H, I).

**Traps:**

- Calling `child.count_one_child()` without adding the result.
- Returning inside the loop, which stops after the first child.
- Counting with `self.value` instead of `len(self.children)`.

Leaves need no special base case: the loop just runs zero times.

---

## 8. Sorting (W11 Q1, W11 Q2, W12 Q2, W12 Q4)

### W11 Q1

```python
words = ["banana", "ox", "pear", "elephant"]
words.sort(key=lambda s: len(s))
```

Python sorts by the lengths (6, 2, 4, 8), so `words` is **`['ox', 'pear', 'banana', 'elephant']`**. `.sort()` mutates the list and returns `None`. Equal keys would keep their original order, because the sort is **stable**.

### W11 Q2 — one bubble-sort pass on `[4, 1, 5, 2, 3]`

| Compare | Swap? | List |
| --- | --- | --- |
| 4, 1 | yes | `[1, 4, 5, 2, 3]` |
| 4, 5 | no | `[1, 4, 5, 2, 3]` |
| 5, 2 | yes | `[1, 4, 2, 5, 3]` |
| 5, 3 | yes | `[1, 4, 2, 3, 5]` |

Answer: **`[1, 4, 2, 3, 5]`**. One pass carries the maximum to the end.

### W12 Q2 — insertion sort blank

```python
def insertion_sort(a):
    for i in range(1, len(a)):
        j = i
        while j > 0 and a[j] < a[j - 1]:
            a[j], a[j - 1] = a[j - 1], a[j]
            j = j - 1
```

The blank is **`j - 1`**. After each swap the element has moved one slot left, so `j` follows it.

### W12 Q4 — the final call to `merge`

For `mergesort([7, 2, 9, 1, 6, 3])`:

- `half = 3`, so the list splits into `[7, 2, 9]` and `[1, 6, 3]`.
- Each half is fully sorted **before** the last merge.
- So the final call is **`merge([2, 7, 9], [1, 3, 6])`**.

**Trap:** answering with the unsorted halves `[7, 2, 9]` and `[1, 6, 3]`.

---

## 9. Big O (W12 Q1, W12 Q3)

### W12 Q1 — `has_duplicate`

```python
def has_duplicate(a):
    for i in range(len(a)):
        for j in range(i + 1, len(a)):
            if a[i] == a[j]:
                return True
    return False
```

- **Best case: O(1).** `a[0] == a[1]` returns on the very first comparison.
- **Worst case: O(n²).** With no duplicates it checks every pair, n(n − 1)/2 comparisons.

The best case is about the **input**, not about small n. "n = 1" is not a best case.

### W12 Q3

```python
def mystery(n):
    if n <= 1:
        return 1
    return 1 + mystery(n // 2)
```

**O(log n).** There is **one** recursive call, `n` **halves** each time, and the work per call is O(1). That makes about log₂ n calls (n = 16 gives 5 calls).

Both conditions matter. Two calls on `n // 2` would be O(n) (a full call tree), and `n - 1` instead of `n // 2` would be O(n).

---

## Night-before checklist

- [ ] Each list literal that runs makes exactly one box. Equal-looking lists are separate boxes.
- [ ] Linked-list surgery: right side first, one arrow moves per line, leave out unreachable nodes, never draw `x.next` as a name.
- [ ] Inserting after a node: set `new.next` first, hook it in second, step **over** the new node.
- [ ] Frame snapshot: global frame plus unfinished calls only, and only variables already assigned.
- [ ] `pop()` is a stack, so children come out right to left. `pop(0)` / `popleft()` is a queue, so they come out left to right.
- [ ] Recursion traces: go down to the base case, fill in values coming up. Prints after the call come out in reverse.
- [ ] Tree recursion: decide whether this node counts, add up the children's answers, return.
- [ ] `sort()` returns `None`. `key=` sorts by the function's result. Sorts are stable.
- [ ] Mergesort's final merge gets two **sorted** halves.
- [ ] O(log n) needs one call per step, halving, and O(1) work per step. Best case means the luckiest input.
