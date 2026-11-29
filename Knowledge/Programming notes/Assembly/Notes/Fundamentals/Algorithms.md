# 🧠 Algorithms in Programming

> An **algorithm** is a step-by-step set of instructions used to solve a problem.

The goal is to solve problems efficiently, using clear and logical steps.

## 1. 🔍 Searching

Finding an element inside a collection.

**Linear Search** — checks elements one by one.


```python
def linear_search(arr, target):
    for i, value in enumerate(arr):
        if value == target:
            return i
    return -1

print(linear_search([4, 8, 2, 9], 2))
# 2
```

**Binary Search** — repeatedly divides a sorted collection in half.



```python
def binary_search(arr, target):
    left, right = 0, len(arr) - 1

    while left <= right:
        mid = (left + right) // 2

        if arr[mid] == target:
            return mid
        elif arr[mid] < target:
            left = mid + 1
        else:
            right = mid - 1

    return -1

print(binary_search([1, 3, 5, 7, 9], 7))
# 3
```

## 2. 🔄 Sorting

Arranging elements in a specific order.

**Bubble Sort** — compares neighbouring elements and swaps them when necessary.



```python
def bubble_sort(arr):
    for i in range(len(arr)):
        for j in range(len(arr) - i - 1):
            if arr[j] > arr[j + 1]:
                arr[j], arr[j + 1] = arr[j + 1], arr[j]

    return arr

print(bubble_sort([5, 2, 8, 1]))
# [1, 2, 5, 8]
```

## 3. 🔁 Recursion

A function that calls itself until it reaches a stopping condition.

**Example: Factorial**


```python
def factorial(n):
    if n == 0:
        return 1

    return n * factorial(n - 1)

print(factorial(5))
# 120
```

## 4. ⚡ Big O Notation

Describes how an algorithm's performance changes as the input grows.

|Complexity|Meaning|
|---|---|
|`O(1)`|Constant|
|`O(log n)`|Logarithmic|
|`O(n)`|Linear|
|`O(n log n)`|Linearithmic|
|`O(n²)`|Quadratic|

**Example:**



```python
# O(1) — Constant
print(arr[0])

# O(n) — Linear
for item in arr:
    print(item)

# O(n²) — Quadratic
for x in arr:
    for y in arr:
        print(x, y)
```

## 5. 🧩 Common Algorithm Techniques

- **Brute Force:** Try every possible solution.
- **Divide and Conquer:** Break a problem into smaller problems.
- **Greedy:** Choose the best immediate option.
- **Dynamic Programming:** Store previous results to avoid repeated calculations.
- **Backtracking:** Explore possibilities and go back when a solution fails.

## 📚 Recommended Reading

1. **Grokking Algorithms** — Aditya Bhargava. Visual and beginner-friendly introduction to algorithms.

---

💡 **Remember:** Good algorithms are not just about getting the correct answer. They are about getting it efficiently.

