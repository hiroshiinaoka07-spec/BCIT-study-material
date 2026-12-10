# Answer Key: Week 7 Lab, Introduction to Recursion

Worksheet: `Algorithms/week07/wk07_lab_recur1.md`. Every function below was run against all of the worksheet's examples, and they all pass. No loops, no list comprehensions, no `*` repetition.

Every answer answers the lab's three questions:

1. **Base case:** what is the simplest input, where the answer is obvious?
2. **Progress:** what smaller input do I hand to the recursive call?
3. **Build:** how do I turn the recursive call's answer into my answer?

For lists and strings, the pattern is almost always the same: look at `items[0]`, and recurse on `items[1:]`.

---

## 1. `repeat(text, n)`

```python
def repeat(text, n):
    if n == 0:
        return ""
    return text + repeat(text, n - 1)
```

| Question | Answer |
| --- | --- |
| Base case | `n == 0`. Zero copies is the empty string `""`. |
| Progress | `n - 1` copies. |
| Build | one `text` in front of the other `n - 1` copies. |

Trace of `repeat("ha", 3)`:

```text
repeat("ha", 3) = "ha" + repeat("ha", 2)
                       = "ha" + repeat("ha", 1)
                              = "ha" + repeat("ha", 0)
                                     = ""
                  = "ha" + "ha" + "ha" + ""  =  "hahaha"
```

The base case has to be `n == 0`, not `n == 1`. If it were `n == 1`, then `repeat("xyz", 0)` would never stop: it would call `repeat("xyz", -1)`, then `-2`, and so on until Python raises `RecursionError`.

---

## 2. `duplicate(items)`

```python
def duplicate(items):
    if items == []:
        return []
    return [items[0], items[0]] + duplicate(items[1:])
```

| Question | Answer |
| --- | --- |
| Base case | the empty list. Two copies of nothing is still `[]`. |
| Progress | `items[1:]`, which is the list without its first element. |
| Build | a two-item list `[first, first]` in front of the duplicated rest. |

Trace of `duplicate([2, 5, 8])`, from the innermost call outward:

| Call | Recursive call returns | This call returns |
| --- | --- | --- |
| `duplicate([])` | (base case) | `[]` |
| `duplicate([8])` | `[]` | `[8, 8]` |
| `duplicate([5, 8])` | `[8, 8]` | `[5, 5, 8, 8]` |
| `duplicate([2, 5, 8])` | `[5, 5, 8, 8]` | `[2, 2, 5, 5, 8, 8]` |

`items` itself is never changed. Slicing (`items[1:]`) and `+` both build **new** lists, which is what the rules ask for.

---

## 3. `double_odds(items)`

```python
def double_odds(items):
    if items == []:
        return []
    first = items[0]
    if first % 2 == 1:
        first = first * 2
    return [first] + double_odds(items[1:])
```

This has the same shape as `duplicate`. The base case and the recursive call are identical. Only the "build" step changed: instead of two copies of the first element, the result gets one element, which is doubled if it's odd.

- `first % 2` is the remainder after dividing by 2. It's 1 for odd numbers and 0 for even numbers.
- In Python this also works for negative numbers: `-3 % 2` is `1`, so `double_odds([-3])` gives `[-6]`.

`double_odds([2, 5, 8, 3])`: 2 stays, 5 becomes 10, 8 stays, 3 becomes 6. The result is `[2, 10, 8, 6]`.

---

## 4. `at_least(items, threshold)`

```python
def at_least(items, threshold):
    if items == []:
        return []
    rest = at_least(items[1:], threshold)
    if items[0] >= threshold:
        return [items[0]] + rest
    return rest
```

This is the first exercise where the current element doesn't always end up in the answer.

- The recursive call filters the **rest** of the list. `threshold` is passed along unchanged, because every element is compared against the same number.
- If the first element passes (`>=`, not `>`), put it on the front of the filtered rest.
- If it fails, return the filtered rest without it.

Trace of `at_least([3, 8, 5, 1, 9], 5)`:

| Call on | `rest` (already filtered) | First element passes? | Returns |
| --- | --- | --- | --- |
| `[]` | | | `[]` |
| `[9]` | `[]` | 9 ≥ 5, yes | `[9]` |
| `[1, 9]` | `[9]` | 1 ≥ 5, no | `[9]` |
| `[5, 1, 9]` | `[9]` | 5 ≥ 5, yes | `[5, 9]` |
| `[8, 5, 1, 9]` | `[5, 9]` | 8 ≥ 5, yes | `[8, 5, 9]` |
| `[3, 8, 5, 1, 9]` | `[8, 5, 9]` | 3 ≥ 5, no | `[8, 5, 9]` |

The order is kept, because each element is only ever put in **front** of the elements that came after it.

---

## 5. `is_palindrome(text)`

```python
def is_palindrome(text):
    if len(text) <= 1:
        return True
    if text[0] != text[-1]:
        return False
    return is_palindrome(text[1:-1])
```

The hint says one base case isn't enough. There are two ways to stop:

| Stop | When | Answer |
| --- | --- | --- |
| Base case 1 | the string has 0 or 1 characters left | `True`. Nothing left can be mismatched. |
| Base case 2 | the outer two characters differ | `False`. There's no need to look inside. |

Otherwise, the outer two characters match. Peel both of them off with `text[1:-1]` and check what's inside.

- `text[-1]` is the last character.
- `text[1:-1]` is everything except the first and last characters. `"racecar"[1:-1]` is `"aceca"`.

`len(text) <= 1` covers both even and odd lengths:

```text
"racecar"  r = r  →  "aceca"  a = a  →  "cec"  c = c  →  "e"   length 1, True
"abba"     a = a  →  "bb"     b = b  →  ""                     length 0, True
"abca"     a = a  →  "bc"     b ≠ c                            False
"cat"      c ≠ t                                               False
```

If the base case were only `len(text) == 0`, then odd-length strings would end on one character, `"e"[1:-1]` would be `""`, and it would still work. But if it were only `len(text) == 1`, then `"abba"` would reach `""`, skip the base case, and crash on `text[0]` with an `IndexError`. Using `<= 1` is the safe version.

Capitalization counts, so `is_palindrome("Abba")` is `False` (`"A" != "a"`).

---

## Stretch #1: Towers of Hanoi

```python
def hanoi(n, source, destination, spare):
    if n == 0:
        return []
    return (
        hanoi(n - 1, source, spare, destination)
        + [(source, destination)]
        + hanoi(n - 1, spare, destination, source)
    )
```

The key idea: to move the biggest disk, everything on top of it has to be out of the way, on the spare peg.

1. Move the top `n - 1` disks from `source` to `spare`, using `destination` as the temporary peg.
2. Move the biggest disk from `source` to `destination`. That's a single move: `(source, destination)`.
3. Move the `n - 1` disks from `spare` onto `destination`, using `source` as the temporary peg.

Steps 1 and 3 are smaller Hanoi problems with the pegs relabelled. That's why there are **two** recursive calls. The base case is 0 disks, which needs no moves.

`hanoi(2, "A", "C", "B")`:

```text
hanoi(1, A, B, C)  →  hanoi(0) + [(A, B)] + hanoi(0)  =  [(A, B)]
[(A, C)]
hanoi(1, B, C, A)  →  [(B, C)]
total: [("A", "B"), ("A", "C"), ("B", "C")]   ✓ matches the worksheet
```

`hanoi(3, "A", "C", "B")` gives 7 moves:

```text
[("A","C"), ("A","B"), ("C","B"),    ← move the top 2 from A to B
 ("A","C"),                          ← move the biggest disk
 ("B","A"), ("B","C"), ("A","C")]    ← move the 2 from B onto C
```

**Number of moves:** moves(n) = 2 × moves(n − 1) + 1, which gives 1, 3, 7, 15, 31, … = **2ⁿ − 1**. That's O(2ⁿ), because every call makes two calls.

---

## Stretch #2: `n_plicate(items, n)`

```python
def copies(value, n):
    if n == 0:
        return []
    return [value] + copies(value, n - 1)


def n_plicate(items, n):
    if items == []:
        return []
    return copies(items[0], n) + n_plicate(items[1:], n)
```

There are two separate repetitions here, so there are two recursive functions:

- `copies(value, n)` makes a list of `n` copies of one value. It's `repeat` from Exercise 1, but for lists. `copies(5, 3)` is `[5, 5, 5]`.
- `n_plicate` walks along `items` the same way `duplicate` did. It just uses `copies(items[0], n)` instead of the hard-coded `[items[0], items[0]]`.

`n_plicate(items, 2)` builds `copies(x, 2)`, which is `[x, x]`, for each element, so it's exactly `duplicate(items)`.

Edge cases: `n_plicate([3, 6], 0)` gives `[] + [] + []`, which is `[]`. `n_plicate([], 5)` hits the base case right away and gives `[]`.
