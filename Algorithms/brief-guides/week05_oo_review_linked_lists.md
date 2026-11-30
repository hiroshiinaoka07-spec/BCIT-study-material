# Week 5 — OO review, object diagrams, linked lists

## OO you must be able to write

```python
class Pastry:
    def __init__(self, name):
        self.name = name
        self.eatcount = 0
        self.bites = []            # create properties in __init__

    def bite(self, noise):
        self.bites.append(noise)

    def eat(self):
        self.eatcount += 1
        prefix = ""                # local variable: gone when eat returns
        if len(self.bites) > 0:
            prefix = ", ".join(self.bites) + ", "
        print(f"{prefix}{self.name} was eaten, which makes {self.eatcount}")
```

What you need to be able to do:

- Make a class.
- Write `__init__`.
- Write other methods.
- Instantiate objects.
- Call methods.
- Keep several instances apart.

Each instance keeps its own properties.

**The mistake he made twice:** writing `bites` instead of `self.bites`. A plain name is a local in that call's frame. `self.x` is a property on the instance.

## Diagramming objects

- Each variable is an arrow to an instance box labelled with the class name (`Pastry`).
- Inside the box, one slot per property: name and value. The order of the slots does not matter.
- Numbers and strings can sit inside the slot. A list property is an arrow to a separate list box.
- Skip the class object that Python Tutor draws.

## OO review extra: an object pointing at an object

The file note version stores `self.type` instead of `self.name` and prints `f"{prefix}ate the {self.type}, that makes {self.eatcount} times"`. It adds `self.seconds = None` in `__init__`, and this at the end of `eat`:

```python
if self.seconds:
    self.seconds.eat()
```

Then `d.seconds = e` is set after the first `d.eat()`.

| Call | Prints |
| --- | --- |
| `d.eat()` (after 3 bites) | `chomp, nom, chew, ate the danish, that makes 1 times` |
| `c.eat()` (1 bite) | `slurp, ate the cannoli, that makes 1 times` |
| `d.eat()` | `chomp, nom, chew, ate the danish, that makes 2 times`, then `ate the eclair, that makes 1 times` |

The second line of the last row is `e.eat()` running through `d.seconds`. In the diagram, `d.seconds` is an arrow to the **same** box as `e`. `c.seconds` and `e.seconds` are `None`.

## Linked lists

Each node has `data` (or `val`) and `next`. The last node's `next` is `None`. A method called on a node **starts at that node**.

```python
curr = head
while curr is not None:          # use `while curr.next is not None` to stop ON the last node
    curr = curr.next
```

| Operation | Cost | Key line |
| --- | --- | --- |
| Insert front | O(1) | `new.next = head; head = new` |
| Insert end (no tail pointer) | O(n) | walk to the last node, then `last.next = new` |
| Insert after a node | O(1) | `new.next = self.next` **first**, then `self.next = new` |
| Delete front | O(1) | `head = head.next` |
| Remove next | O(1) | guard `if self.next is not None`, then `self.next = self.next.next` |
| Search / length / to_list | O(n) | walk |
| Reverse | O(n) | `prev`, `curr`, `next` pointers; the new head is `prev` |

Swap the two `insert_after` lines and the rest of the list is lost. The new node ends up pointing at itself.

```python
def reverse(head):
    prev, curr = None, head
    while curr is not None:
        nxt = curr.next
        curr.next = prev
        prev, curr = curr, nxt
    return prev
```

Lab helpers:

- `find` returns the **node** (or `None`), not `True`.
- `append` is `self.last().next = LLNode(val)`.
- In a doubly linked list, every insert or remove also fixes `prev`.

## Rewiring quiz

Redraw the arrows after **every** line, then walk from the final `head`.

```python
# A -> B -> C -> D
p = head.next          # B
q = p.next             # C
p.next = q.next        # A -> B -> D
q.next = head          # C -> A
head = q               # C -> A -> B -> D
```

## Quick check

1. In `eat`, is `prefix` stored on the instance?
2. Insert at the front vs the end, Big O?

<details><summary>Answers</summary>

1. No. It is a local in that call's frame.
2. O(1) vs O(n).

</details>
