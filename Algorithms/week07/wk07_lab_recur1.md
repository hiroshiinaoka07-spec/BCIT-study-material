
# Week 7 Lab — Introduction to Recursion

## Goal

This week, we're practising how to **design recursive functions**.

For each exercise, think about three questions:

1. What is the simplest input, where you can immediately give the answer?
2. How can you make progress toward that simple case?
3. Once the recursive call returns its answer, how can you use it to construct your answer?

Some of these problems would be easier to solve with loops. That's fine, but we're not going to use loops. Also, some of your solutions will be less efficient than equivalent solutions using loops. Still fine, we're still not using loops. The purpose here is to practise recursion, not to find the most practical solution to each problem.

### Rules

- Solve each exercise **recursively**.
- Do not use loops or list comprehensions.
- Do not use built-in operations that perform the entire requested task for you.
- Your functions should **return** their results, not print them.
- Do not modify the input lists. Construct new lists where appropriate.

You may use ordinary Python operations such as indexing, slicing, arithmetic, and string or list concatenation.

## 1. Repeat a string

Write a recursive function `repeat(text, n)` that returns the string `text` repeated `n` times.

Assume `n` is a non-negative integer.

Examples:

```python
repeat("ha", 3)     # "hahaha"
repeat("abc", 2)    # "abcabc"
repeat("hello", 1)  # "hello"
repeat("xyz", 0)    # ""
```

Remember: the purpose is to implement repetition *recursively*, not to use Python's string multiplication operator.

## 2. Duplicate the elements of a list

Write a recursive function `duplicate(items)` that returns a new list containing **two copies of every element**, immediately next to each other.

Examples:

```python
duplicate([2, 5, 8])    # [2, 2, 5, 5, 8, 8]
duplicate([7])          # [7, 7]
duplicate([1, 1, 3])    # [1, 1, 1, 1, 3, 3]
duplicate([])           # []
```

Some useful Python reminders:

```python
items = [4, 6, 9]

items[0]        # 4
items[1:]       # [6, 9]

[4, 4] + [6, 9]  # [4, 4, 6, 9]
```

You can use these operations to construct a new list from a small piece and the result of a recursive call.

## 3. Double the odd numbers

Write a recursive function `double_odds(items)` that returns a new list in which every **odd number has been doubled**. Even numbers should remain unchanged.

The order of the elements must be preserved.

Examples:

```python
double_odds([2, 5, 8, 3])  # [2, 10, 8, 6]
double_odds([1, 3, 5])     # [2, 6, 10]
double_odds([4, 6, 8])     # [4, 6, 8]
double_odds([])            # []
```

This problem is closely related to Exercise 2. Think about what needs to change, and what can stay the same.

## 4. Filter by a threshold

Write a recursive function `at_least(items, threshold)` that returns a new list containing only the numbers **greater than or equal to `threshold`**.

The surviving numbers must remain in their original order.

Examples:

```python
at_least([3, 8, 5, 1, 9], 5)  # [8, 5, 9]
at_least([4, 7, 4, 2], 4)     # [4, 7, 4]
at_least([1, 2, 3], 10)       # []
at_least([], 5)              # []
```

This time, you won't necessarily include the current element in the result.

## 5. Palindromes

A *palindrome* is a string that reads the same forwards and backwards.

Write a recursive function `is_palindrome(text)` that returns `True` if `text` is a palindrome, or `False` otherwise.

Examples:

```python
is_palindrome("racecar")  # True
is_palindrome("abba")     # True
is_palindrome("cat")      # False
is_palindrome("abca")     # False
is_palindrome("x")        # True
is_palindrome("")         # True
```

Treat every character exactly as written. Capitalization, spaces, and punctuation all count.

Do not solve this by reversing the entire string and comparing it with the original.

**Hint:** We've mostly looked at recursive functions with one base case and one recursive case. Don't assume that's enough for this problem.

---

## Optional stretch challenge #1: Towers of Hanoi

Warning: this is a classic puzzle, so the internet is full of solutions.  Once you've read the solution, you cannot experience the benefit of solving it for yourself (the learning benefit, and the pride).  It's a stretch problem, so you don't have to do it, so you can save it if you want to!   You have been warned!

The Towers of Hanoi puzzle has three pegs and a stack of disks of different sizes.

Initially, all disks are stacked on one peg, with the largest at the bottom and the smallest at the top.

Your goal is to move the entire stack to another peg, following these rules:

- Move only one disk at a time.
- You can move only the top disk from a peg.
- You may never place a larger disk on top of a smaller disk.

Write a recursive function:

```python
hanoi(n, source, destination, spare)
```

It should return a list of moves that transfers `n` disks from `source` to `destination`, using `spare` as the third peg.

Represent each move as a tuple containing the starting peg and destination peg.

For example:

```python
>>> hanoi(2, "A", "C", "B")
[("A", "B"), ("A", "C"), ("B", "C")]
```

Explanation:  There are two disks on Peg A, move them to Peg C.  Okay, move a disk from A to B (that's the smallest one, the top one), then move the current topmost disk from A to C (that's the larger one, which was uncovered by the first move), and then move whatever's topmost on B to C (that's the smaller one), and now all the disks are on C, from largest at the bottom to smallest at the top.

Unlike the previous exercises, this problem naturally requires **more than one recursive call**.




## Optional stretch challenge #2: N-plicate

Earlier, you wrote a function that duplicated every element of a list. Let's generalize that idea.

Write a recursive function `n_plicate(items, n)` that returns a new list containing **exactly `n` copies of each element** of `items`, with the copies appearing next to each other.

Assume `n` is a non-negative integer.

Examples:

```python
n_plicate([2, 5, 8], 3)  # [2, 2, 2, 5, 5, 5, 8, 8, 8]
n_plicate([4, 7], 2)     # [4, 4, 7, 7]
n_plicate([3, 6], 1)     # [3, 6]
n_plicate([3, 6], 0)     # []
n_plicate([], 5)         # []
```

In particular, `n_plicate(items, 2)` should produce the same result as `duplicate(items)` from Exercise 2.

As with the other exercises, **no loops or list comprehensions**. Also, don't use list multiplication (such as `[value] * n`) to do the repetition for you.

You may define additional recursive helper functions if you find them useful.
