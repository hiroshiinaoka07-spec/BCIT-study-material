# Lab 11B: Merge

Next week we're going to study *mergesort*, which is a substantially faster sorting algorithm than the ones we've looked at so far.

But mergesort relies on a simpler operation called **merging**, and I'd like you to figure that one out yourself.

**A warning:** This is a fairly well-known algorithm, and if you look it up online (or ask an AI), you'll find a solution immediately. But figuring out the algorithm is pretty much the entire educational value of this exercise. If you look it up before solving it yourself, you'll spoil the problem for yourself, and miss the opportunity to learn something.

Obviously, that's your decision. But I'd strongly recommend giving yourself a genuine chance to figure it out.

## The Problem

Suppose you have two lists, and **both lists are already sorted**.

Your job is to combine them into a single sorted list containing all the elements of both original lists.

For example:

```python
merge([1, 4, 7], [2, 3, 8])
# returns [1, 2, 3, 4, 7, 8]

merge([2, 5, 9], [1, 3, 6, 10])
# returns [1, 2, 3, 5, 6, 9, 10]
```

**Before you start writing code**, I'd suggest trying a few examples by hand. Imagine somebody gives you two sorted lists on pieces of paper and asks you to combine them into one sorted list.

How would you actually do it?

Try to figure out a repeatable procedure that works, and *then* think about how to turn that procedure into code.

## Your Task

Write a function that does this:

```python
def merge(left, right):
    # Your code here
```

Unlike our sorting functions, **this function should return a new list**, leaving both input lists unchanged.

## The Catch

Well, obviously you could just concatenate the two lists and sort the result. But that would be missing the entire point of this exercise.

**You are not allowed to use `sort()`, `sorted()`, or any other sorting function.** Nor should you implement one of our existing sorting algorithms to sort the combined list.

The interesting thing here is that **both input lists are already sorted**. Surely we can take advantage of that somehow?

In fact, it's possible to implement `merge` in **O(n + m)** time, where n and m are the lengths of the two input lists. That's the performance you're aiming for.

I haven't told you *how* to accomplish this. Figuring that out is the exercise.

## Testing

Make sure your function handles cases like these:

```python
merge([], [])
# []

merge([], [2, 4, 6])
# [2, 4, 6]

merge([1, 3, 5], [])
# [1, 3, 5]

merge([1, 2, 2, 7], [2, 4, 7])
# [1, 2, 2, 2, 4, 7, 7]
```

Notice that duplicate values are perfectly legitimate. Don't accidentally lose any.

Also test some cases of your own.

You already know everything you need to solve this problem. The trick is figuring out how to put those pieces together.