# Performance profiling

Performance profiling refers to the measurement of the performance of code. Performance can be measured in a number of areas, such as memory use, latency, etc. In this exercise, we focus on measuring execution time.

# Part 1: Measuring performance

We may think our code is fast, but how do we actually know?

We'll have to measure its performance.

## The `timeit` module

Reference: [timeit — Measure execution time of small code snippets](https://docs.python.org/3.13/library/timeit.html)

Python provides a `timeit` module that can measure the performance of code snippets:

```python
import timeit

n = 100

def test() -> int:
    """Test the performance of linear search on 1000 elements"""
    data = list(range(1000))
    target = 777
    for i, value in enumerate(data):
        if value == target:
            # index found
            return i

# Note that the function should be passed to `timeit.timeit` without '()'
# We don't want to call the function, instead we pass it to timeit.
# timeit will call the function (without arguments) and measure the time taken.
print("Time taken (s):", timeit.timeit(test, number=n))
```

The above snippet is supposed to measure the time taken to call the `test()` function `n` times, and prints the time taken in seconds. Does it actually do that?

**Hint:** Look at the operations carried out in `test()`. Is it _only_ performing a linear search?

<details>
<summary>📖 Answer</summary>

Actually, no! The `test()` function is doing two things:
1. Creating the list `data = list(range(1000))` - this takes time
2. Performing the linear search - this is what we want to measure

So when we call `timeit.timeit(test, number=n)`, we're measuring the time to both create the list AND search it, not just the search time.

To properly measure just the search performance, we should create the list outside the function:

```python
import timeit

n = 100
data = list(range(1000))  # Create the list once, outside the function

def test() -> int:
    """Test the performance of linear search on 1000 elements"""
    target = 777
    for i, value in enumerate(data):
        if value == target:
            return i

print("Time taken (s):", timeit.timeit(test, number=n))
```

Now `test()` only performs the search operation, and we get an accurate measurement of just the search performance.
</details>

**Lesson:** Ensure that your function is only executing the operations you want to time.

If we want to test a function that takes parameters, we'll have to "wrap" it, because `timeit` will not help us pass arguments to the given function:

```python
import timeit

n = 100

data = list(range(n))

def search(n: int, target: int) -> int:
    """Test the performance of linear search for target on n elements"""
    for i, value in enumerate(data):
        if value == target:
            # index found
            return i

def wrapper_function():
    """Wrapper that calls the function.
    Note: the name of the function doesn't matter
    """
    search(1000, 777)

# Note that the function should be passed to `timeit.timeit` without '()'
# We don't want to call the function, instead we pass it to timeit.
# timeit will call the function and measure the time taken.
print("Time taken (s):", timeit.timeit(wrapper_function, number=n))
```

**Your turn:** Try modifying the argument values that are passed to `search()`. How does this affect the time taken?

<details>
<summary>📖 Answer</summary>

When you modify the arguments to `search()`, you'll notice several patterns:

1. **Increasing the array size (first parameter)**: When you call `search(100, 777)` vs `search(1000, 777)`, the larger array takes more time to search. This makes sense because linear search needs to check each element one by one, so more elements = more time.

2. **Changing the target value (second parameter)**: 
   - `search(1000, 0)` finds the target immediately (first position)
   - `search(1000, 999)` takes the longest (last position)
   - `search(1000, 777)` takes somewhere in between
   
   This is because linear search stops as soon as it finds the target, so targets earlier in the list are found faster.

3. **Target not in the array**: `search(1000, 9999)` will always take the maximum time since it checks every element and doesn't find the target.

Try it yourself and observe the pattern!
</details>

# Your task

You have learned that searching an array linearly takes an increasing amount of time as the number of elements increases. How does `search()` perform? Does the time taken for each call to `search()` increase when the input list grows larger?

Measure the performance of the `search()` function. Display your results as follows (or using any similarly suitable method):

```
 Array size  Time taken (μs) 
     0      2.1050000214017928
     1      1.1850061127915978
     2      1.2790042092092335
     3      1.0599978850223124
     4      1.2090022210031748
     5      1.6210033209063113
     6      1.0139992809854448
     7      1.2130039976909757
     8      0.9779978427104652
     9      1.1369993444532156
     10     1.0509975254535675
     11     1.0349976946599782
     12     1.3379976735450327
     13     0.872001692187041
     14     0.7019989425316453
     15     1.0000003385357559
    ...
```

## Questions

1. What do you notice about how `search()` behaves?

<details>
<summary>📖 Answer</summary>

You might notice several interesting things about `search()`:

**Expected behaviour:**
- The search time should generally **increase** as the array size increases
- This is because linear search has O(n) time complexity - it needs to check each element one by one
- If the array doubles in size, the search time should approximately double

**What you might actually observe:**
- The times might be **inconsistent** - sometimes a larger array takes less time than a smaller one!
- The times might be **very small** (microseconds) and fluctuate due to system noise
- The pattern might not be perfectly linear

**Why the results aren't perfect:**
- Modern CPUs have **caching** - frequently accessed data might be faster
- The **OS might interrupt** your program to handle other tasks
- **Python interpreter overhead** can add variability
- For very small arrays, the **measurement overhead** might be larger than the actual search time

**Key takeaway:** Despite the noise, you should still see a general trend of increasing time with increasing array size, which confirms that linear search performance depends on the number of elements.
</details>

2. What are some possible sources of error in this measurement?

<details>
<summary>📖 Answer</summary>

There are several sources of error that can affect your performance measurements:

**1. Your computer is doing other things:**
- Other programs running in the background might slow down your measurement
- Your computer might switch to do something else momentarily while your code is running
- Your computer might be busy with system updates or notifications

**2. Small variations are normal:**
- Each time you run the measurement, you'll get slightly different results
- This is completely normal - just like how timing a sprint with a stopwatch gives different results each time
- The timer itself has limited precision (it can only measure down to microseconds)

**3. Setup vs. what you want to measure:**
- **Including setup code**: If you accidentally include list creation in the timed section, you're measuring the wrong thing
- **Not running enough times**: With too few runs, random luck plays too big a role
- **Testing with too small arrays**: If the operation is too fast, measurement errors become significant

**How to minimize errors:**
- Run many iterations and take the average
- Use larger input sizes to get measurable times
- Close unnecessary programs while measuring
- Make sure you're timing only the operation you want to measure, not the setup
</details>


# Part 2: Performance of Sort & Search Algorithms

Set up `timeit` to measure the performance of your sort and search functions.

You need not measure the time for every possible array size; you may wish to measure with powers of 10, e.g. arrays of size 10, 100, 1000, ...

**Caveat 1:** You will need to start with a shuffled array if you want to measure typical execution time. You may wish to use the `random.shuffle()` function from the `random` module.

**Caveat 2**: If your sort function mutates the input array, ensure that you pass a copy of the original array so that the array size does not shrink or grow between runs. You can pass a copy of a list using the built-in `list.copy()` method (note that this is an O(n) operation).

**Caveat 3:** Remember for each array size to run the function a few times and get the average time. `timeit` returns the total execution time for `n` runs.


# Part 3: Performance of Data Structures

Set up `timeit` to measure the performance of your data structure operations (linked list and binary search tree insertion & retrieval).

How does the time taken for each operation vary with the number of elements already in the data structure?

**Caveat:** You will need to add elements to the BST in random order, because adding sorted items to a BST will result in an unbalanced BST that essentially behaves like a linked list. You might wish to iterate through a shuffled list to do this.

**Caveat:** Remember that each insert operation should only be run once since the data structure size will change.
