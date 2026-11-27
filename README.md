# 2652. Sum Multiples

**Difficulty:** Easy  
**Problem Link:** [LeetCode 2652](https://leetcode.com/problems/sum-multiples/)

## Problem Summary
Given a positive integer `n` (`1 <= n <= 1000`), calculate and return the total sum of all whole numbers from `1` through `n` that divide evenly by `3`, `5`, or `7`.

### Sample Cases
* **n = 7** → Output: `21` (Valid multiples: `3, 5, 6, 7`)
* **n = 10** → Output: `40` (Valid multiples: `3, 5, 6, 7, 9, 10`)

---

## Approaches

### 1. Linear Scan (Brute Force)
Check every integer from `1` up to `n`. If the value leaves no remainder when divided by `3`, `5`, or `7`, add it to a running total.
* **Time Complexity:** \(O(n)\)
* **Space Complexity:** \(O(1)\)

### 2. Arithmetic Series & Inclusion-Exclusion (Optimal)
Instead of looping, use the arithmetic progression sum formula to compute multiples directly in constant time:
1. Add the sums of multiples for `3`, `5`, and `7`.
2. Subtract overlapping pairs (`15`, `21`, `35`) that were counted twice.
3. Add back multiples of `105` (`3 × 5 × 7`) that were removed three times.
* **Time Complexity:** \(O(1)\)
* **Space Complexity:** \(O(1)\)

---

## Example Implementation (Python)

```python
def calc_multiples(limit: int) -> int:
    total = 0
    for val in range(1, limit + 1):
        if val % 3 == 0 or val % 5 == 0 or val % 7 == 0:
            total += val
    return total
```

