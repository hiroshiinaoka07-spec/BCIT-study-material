# Week 3 — Logs, math words, memory diagrams

## Logs

\(\log_b(n) = x\) means \(b^x = n\). "b to the what gives n?"

- Same thing as: how many times can you divide n by b before you reach 1?
- Default base in computing: **2**.
- Rewrite, do not evaluate: \(5^x = 47256\) becomes \(\log_5(47256) = x\).
- Tournament problems: if \(1/k\) of the players survive each round, rounds to one winner is \(\log_k n\). Half survive is \(\log_2 n\). A quarter survive is \(\log_4 n\).

## Math words (pick the most specific)

| Word | Example |
| --- | --- |
| Constant | `y = 17` |
| Logarithmic | `y = 5 log n` |
| Linear | `y = 4n + 3` |
| Quadratic | `y = 2n² + n` |
| Polynomial | `y = n⁵` (n is the **base**) |
| Exponential | `y = 3ⁿ` (n is the **exponent**) |

n² is polynomial (quadratic), not exponential. Look at where n sits.

## Nested loops: every combination

```python
for shelf in range(1, 4):
    for slot in range(1, 3):
        print(shelf, slot)    # 3 × 2 = 6 lines; the inner loop runs fully each time
```

## Memory diagrams: 4 steps

1. **Count list literals** that actually run (`[]`, `[1]`, `[a]`). `b = a` is not a new list.
2. **Draw arrows** from each name to its object.
3. **Show sharing.** Aliases share one box. List slots can be arrows to other lists.
4. **Mutation vs reassignment:**
   - `x.append(...)` and `x[i] = ...` change the box. Every arrow to it sees the change.
   - `x = ...` moves only x's arrow. The old box is untouched.

Two identical literals are two different lists. `b = [10, 20]` when `a` is already `[10, 20]` is not an alias.

## Worked example

```python
a = []
b = [a]
c = a
a = [99]
c.append(10)
print(a, b, c)    # [99] [[10]] [10]
```

That makes 3 lists. `a = [99]` moved `a` away. `b[0]` and `c` still share the first list, and that list gets the 10.

## Objects work the same way

```python
cat.friend = dog
dog.name = "Buddy"
cat.friend.name   # "Buddy": same dog object
```

An attribute is a named slot holding an arrow.

## Quick check

1. `a = [1]; b = [a, a]; c = a; c.append(2); b[0] = []`. What are `a`, `b`, and `c`?
2. Most specific word for `y = n⁵`? For `y = 2ⁿ`?

<details><summary>Answers</summary>

1. `a` and `c` are `[1, 2]`. `b` is `[[], [1, 2]]`. `b[0] = []` replaces one slot only.
2. Polynomial. Exponential.

</details>
