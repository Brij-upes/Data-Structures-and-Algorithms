# 006 - Contains Duplicate

## Problem

Given an integer array `nums`, return `true` if any value appears at least twice in the array, and return `false` if every element is distinct.

**LeetCode:** 217 - Contains Duplicate

---

## Example

### Input

```text
nums = [1, 2, 3, 1]
```

### Output

```text
true
```

### Explanation

The number `1` appears more than once, so the array contains a duplicate.

---

## Approach - Hash Set

I used an `unordered_set` called `seen` to keep track of the numbers that have already appeared.

For each element:

1. Check whether `nums[i]` is already present in `seen`.
2. If it is present, return `true` because a duplicate has been found.
3. Otherwise, insert `nums[i]` into `seen`.
4. If the loop finishes without finding any duplicate, return `false`.

---

## C++ Solution

```cpp
class Solution {
public:
    bool containsDuplicate(vector<int>& nums) {

        unordered_set<int> seen;

        for (int i = 0; i < nums.size(); i++) {

            if (seen.find(nums[i]) != seen.end()) {
                return true;
            }

            seen.insert(nums[i]);
        }

        return false;
    }
};
```

---

## Dry Run

For:

```text
nums = [1, 2, 3, 1]
```

| `nums[i]` | `seen` before checking | Action |
|---|---|---|
| 1 | `{}` | Not found -> Insert 1 |
| 2 | `{1}` | Not found -> Insert 2 |
| 3 | `{1, 2}` | Not found -> Insert 3 |
| 1 | `{1, 2, 3}` | Already present -> Return `true` |

Final answer:

```text
true
```

---

## Understanding `find()`

The important condition used in this solution is:

```cpp
seen.find(nums[i]) != seen.end()
```

### What does it mean?

```cpp
seen.find(nums[i])
```

searches for the current number inside the set.

If the number is **not found**, `find()` returns:

```cpp
seen.end()
```

Therefore:

```text
find() == end()   -> Element NOT found
find() != end()   -> Element FOUND
```

If the element is found, it means we have already seen the same number before, so it is a duplicate.

---

## Complexity Analysis

### Time Complexity

```text
O(n) average
```

We traverse the array once, and searching/inserting in an `unordered_set` takes `O(1)` average time.

### Space Complexity

```text
O(n)
```

In the worst case, all elements are unique and are stored inside `seen`.

---

## Alternative Approach

Another way is to sort the array first:

```cpp
sort(nums.begin(), nums.end());
```

After sorting, duplicate elements will be next to each other, so we can compare:

```cpp
nums[i] == nums[i + 1]
```

This approach is simpler but takes:

```text
O(n log n)
```

because of sorting.

The hash-set solution improves the average time complexity to `O(n)`.

---

## What I Learned

- Using `unordered_set` for duplicate detection.
- Using `find()` to search for an element.
- Using `insert()` to add an element to a set.
- `seen.end()` represents the position after the last element.
- Difference between a sorting-based `O(n log n)` solution and a hashing-based `O(n)` average solution.
- A hash set is useful when we only need to know whether a value has already appeared.