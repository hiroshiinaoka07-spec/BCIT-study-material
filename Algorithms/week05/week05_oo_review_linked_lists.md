# Week 5 — OO review, object diagrams, linked lists

**Midterm depth:**

- Q3 designed a linked-list function: a traversal plus one check.
- Q6 traced the linked-list reverse and drew the final diagram of five `Node` objects.

Python-list code on Q3 scored nothing. Neither did stopping the Q6 loop early.

## OO you must be able to write

```python
class Pastry:
    def __init__(self, name):
        self.name = name
        self.eatcount = 0
        self.bites = []                 # create properties in __init__

    def bite(self, noise):
        self.bites.append(noise)

    def eat(self):
        self.eatcount += 1
        prefix = ""                     # local, not stored on the instance
        if len(self.bites) > 0:
            prefix = ", ".join(self.bites) + ", "
        print(f"{prefix}{self.name} was eaten, {self.eatcount} times")
```

- Every instance keeps its own properties.
- `bites` on its own (no `self.`) is a local that disappears when the call returns. He made that mistake twice in the video.
- The OO Review Extra adds `self.seconds = e`, an attribute holding a reference to another instance. `d.eat()` then also runs `e.eat()`.

## Drawing objects and nodes

- Draw an object as a box labelled with its class (`Node`), with one slot per attribute (`value`, `next`).
- A string or number goes **inside** the slot. A reference is an **arrow** from the slot to another object's box.
- `None` can be written inside the slot.
- `head.next` is not a variable. Don't draw it as a name.
- A just-line diagram (`G → F → K`) is not enough for Q6. You need the slots to update `next`.

## The linked-list toolkit

```python
curr = head
while curr is not None:          # visit every node
    curr = curr.next

while curr.next is not None:     # stop ON the last node; makes curr.next.value safe
    curr = curr.next
```

| Operation | Cost | Key line |
| --- | --- | --- |
| Insert front | O(1) | `new.next = head; head = new` |
| Insert after a node | O(1) | `new.next = self.next` **first**, then `self.next = new` |
| Append (no tail pointer) | O(n) | walk to the last node, then `last.next = new` |
| Remove next | O(1) | guard `if self.next is not None`, then `self.next = self.next.next` |
| Length / search / count | O(n) | walk |
| Reverse | O(n) | `following`, then `current.next = previous`, then slide both forward |

## Reverse, step by step (Q6)

```python
previous = None
current = head
while current is not None:
    following = current.next     # save the rest
    current.next = previous      # flip one arrow
    previous = current           # slide
    current = following
head = previous
```

`G → F → K → B → M` becomes `head → M → B → K → F → G → None`. At the end, `previous` → M, while `current` and `following` are `None`.

Every pass flips **one** arrow. You need all five passes. Draw each node as a box with a `value` slot and a `next` slot. Start:

```mermaid
flowchart LR
  head --> G
  G["G<br/>value: G"] -->|"next"| F["F<br/>value: F"]
  F -->|"next"| K["K<br/>value: K"]
  K -->|"next"| B["B<br/>value: B"]
  B -->|"next"| M["M<br/>value: M"]
  M -->|"next"| none0["None"]
```

After one pass, only G's `next` has flipped. `previous` is on G, `current` is on F, `following` is on K.

```mermaid
flowchart LR
  prev1["previous"] --> G1["G<br/>value: G"]
  cur1["current"] --> F1["F<br/>value: F"]
  fol1["following"] --> K1["K<br/>value: K"]
  G1 -->|"next"| none1["None"]
  F1 -->|"next"| K1
  K1 -->|"next"| B1["B<br/>value: B"]
  B1 -->|"next"| M1["M<br/>value: M"]
  M1 -->|"next"| none2["None"]
```

End. `head` and `previous` both point at M. `current` and `following` are `None`, so they are names with `None` in the slot, not arrows.

```mermaid
flowchart LR
  head2["head"] --> M2["M<br/>value: M"]
  prev2["previous"] --> M2
  M2 -->|"next"| B2["B<br/>value: B"]
  B2 -->|"next"| K2["K<br/>value: K"]
  K2 -->|"next"| F2["F<br/>value: F"]
  F2 -->|"next"| G2["G<br/>value: G"]
  G2 -->|"next"| none3["None"]
```

## Midterm-style practice

**1. Design** (Q3-style). Write `count_drops(head)`, which returns how many nodes have a value **greater** than the next node's value. Do not modify the list or convert it to a Python list. Assume at least one node.

**2. Trace and diagram** (Q6-style). Draw the final state: every variable, every node, and the `value` and `next` slots.

```python
head = Node("A")
head.next = Node("B")
head.next.next = Node("C")
head.next.next.next = Node("D")
a = head

p = head
while p.next.next is not None:
    p = p.next
q = p.next
p.next = None
q.next = head
head = q
```

<details><summary>Answers</summary>

1.

```python
def count_drops(head):
    count = 0
    while head.next is not None:
        if head.value > head.next.value:
            count += 1
        head = head.next
    return count
```

`5 → 3 → 4 → 1 → 2` gives 2 (5 > 3, and 4 > 1).

2. `p` stops on C, because C's `next.next` is `None`. Then `q` → D, C's `next` becomes `None`, D's `next` → A, and `head` → D.

- The final list is `D → A → B → C → None`. The last node moved to the front.
- `a` → A, `p` → C, `q` → D, `head` → D.

```mermaid
flowchart LR
  head --> D["D<br/>value: D"]
  q --> D
  a --> A["A<br/>value: A"]
  p --> C["C<br/>value: C"]
  D -->|"next"| A
  A -->|"next"| B["B<br/>value: B"]
  B -->|"next"| C
  C -->|"next"| none["None"]
```

</details>
