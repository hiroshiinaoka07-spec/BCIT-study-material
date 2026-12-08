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

Every pass flips **one** arrow. You need all five passes.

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

</details>
