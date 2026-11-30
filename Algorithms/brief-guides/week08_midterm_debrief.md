# Week 8 — Midterm debrief (what he expects on the final)

From `midterm_debriefing.mp4`. These are his answers and the mistakes he complained about. He said the same skills come back on the final.

## Ground rules that cost people marks

- **Give one clear answer.** If several answers are written down, he marks the worst one.
- **Read the question.** Python-list code on a linked-list question scores nothing.
- **Show your work on Big O.** A bare answer earns zero.
- Practise memory diagrams in Python Tutor until you get them right every time. "Move and hide objects" lets you drag the boxes to match your drawing.

## Q1 — Tracing

```python
def rearrange(data):
    left = 0
    right = len(data) - 1
    while left < right:
        if data[left] > data[right]:
            data[left], data[right] = data[right], data[left]
        left += 1
        right -= 1

data = [8, 2, 3, 4, 5, 6, 1, 7]
rearrange(data)
print(data)
```

Make a table with columns `data`, `left`, `right`, `data[left]`, `data[right]`, loop runs?, `if` runs?.

1. Swap 8 and 7.
2. Swap 2 and 1.
3. No swap for 3 and 6.
4. No swap for 4 and 5.

Printed: **`[7, 1, 3, 4, 5, 6, 2, 8]`**. Only that final print is the answer. The table is your working.

## Q2 — Tree vocabulary

```text
              A
       /      |      \
      B       C       D
     / \      |      / \
    E   F     G     H   I
       / \    |        / \
      J   K   N       P   Q
          |   |
          L   O
          |
          M
```

| Question | Answer |
| --- | --- |
| Leaves | E, J, M, O, H, P, Q |
| Depth of N (edges up to the root) | 3 |
| Height of the subtree at B (longest path down) | 4 (B, F, K, L, M) |
| Ancestors of L | A, B, F, K (he also accepted including L) |
| Nodes in the subtree at D | 5 |
| Siblings of K | J |

## Q3 — Linked-list design: `count_pairs(head, target)`

Count the adjacent pairs that add up to `target`. Do not convert to a Python list.

```python
def count_pairs(head, target):
    count = 0
    while head.next is not None:
        if head.value + head.next.value == target:
            count += 1
        head = head.next
    return count
```

`4 → 7 → 3 → 8 → 2 → 9 → 5` with target 11 gives 3.

`head.next.value` is safe here because the loop guard already checked `head.next`. This is the basic traversal from the lab plus one `if`.

## Q4 — Big O with line costs

The loops are: rows n, cols n, channel 3, other_row n, other_col n, with an O(1) body.

1. Work from the innermost loop outwards.
2. `len` is O(1). `append` is O(1). A list index is O(1). `range(3)` is a constant.
3. Inner block: 1, then n, then n², then still n² (the ×3 is dropped), then n³, then n⁴.
4. The first loop block is O(n²). Sequential blocks add, and the biggest wins: **O(n⁴)**.

Annotate each line, then combine from the inside out. Do not pair up loops across the nesting.

## Q5 — List memory diagram

```python
data = [[2, 5], [9], [14, 20, 27]]
left = [data[2], data[0]]
right = data[1]
left[1][0] = right[0]
data[1] = left[0]
right.append(left[0][2])
data[2][1] = right[1]
```

Final state, with **5 lists**:

Call the lists X = `[9, 5]` (was `[2, 5]`), Y = `[14, 27, 27]` (was `[14, 20, 27]`), and R = `[9, 27]` (was `[9]`).

- `data` → outer list whose slots point to X, Y, Y. `data[1]` and `data[2]` are the same list.
- `left` → outer list whose slots point to Y, X.
- `right` → R. Nothing else points at R anymore.

Things that get zero:

- A list drawn inside a list.
- An arrow to *part* of a list.
- Two arrows leaving one slot.
- A slot holding both a number and an arrow.

Count the literals first. If your count is not 5, the diagram is wrong.

## Q6 — Trace plus a diagram: linked-list reverse

```python
previous = None
current = head
while current is not None:
    following = current.next
    current.next = previous
    previous = current
    current = following
head = previous
```

Start `G → F → K → B → M`. End **`head → M → B → K → F → G → None`**. `previous` is on M, and `current` and `following` are `None`.

- Draw every node with its `value` and `next` slots, not just a line of arrows.
- `head.next` is not a variable. Do not draw it as one.
- An arrow points at an object, never at another variable.
- Keep looping until `current` is `None`. Several people stopped after one pass.

## Q7 — Tree design: `find_parent` (iterative)

```python
def find_parent(self, targetNode):
    if self == targetNode:
        return None
    stack = [self]
    while len(stack) > 0:
        curr = stack.pop()
        for child in curr.children:
            if child == targetNode:
                return curr
            stack.append(child)
    return None
```

Write a traversal you can do in your sleep, then add the one check. Compare nodes, not `.value`.

## Q8 — Fill in the blanks: binary search with `start` and `size`

`hi` is really `start + size`. Each loop sets `half = size // 2` and `mid = start + half`.

| Branch | `start =` | `size =` |
| --- | --- | --- |
| `haystack[mid] <= needle` (go right) | `mid` | `size - half` |
| else (go left) | `start` (the do-nothing blank) | `half` |

He wanted you to work out what each blank needs to do. Crossing it out and writing your own `hi` version earned nothing.

## Q9 — Why this binary search is slow

The function slices: `data = data[mid + 1:]` and `data = data[:mid]`.

- The printed `count` grows like **log n**, so the number of iterations is fine.
- The slowdown comes from the slices. Each one copies, so the cost is n/2 + n/4 + … = **O(n)**.
- He also accepted n log n. He did not accept log n.

## Quick check

1. In Q1, what happens if you list three possible outputs?
2. Why is `head.next.value` safe in Q3?

<details><summary>Answers</summary>

1. He grades the worst of them.
2. The `while head.next is not None` guard already ran.

</details>
