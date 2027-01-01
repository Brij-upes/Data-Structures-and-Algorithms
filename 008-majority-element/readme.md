# Majority Element

## Problem

Given an integer array `nums` of size `n`, return the **majority element** of the array.

The majority element is the element that appears **more than `n/2` times**.

It is guaranteed that a majority element exists in the array.

### Example 1

```text
Input: nums = [7,0,0,1,7,7,2,7,7]
Output: 7
```

**Explanation:**  
`7` appears 5 times in an array of size 9, which is more than `9/2`.

### Example 2

```text
Input: nums = [1,1,1,2,1,2]
Output: 1
```

---

## Approach — Hash Map

I used an `unordered_map` to store the frequency of every element.

While traversing the array:

1. Increase the frequency of the current element.
2. Check whether its frequency has become greater than `n/2`.
3. If yes, return that element immediately.

Since the majority element is guaranteed to exist, we will eventually find an element whose frequency is greater than `n/2`.

## Code

```cpp
class Solution {
public:
    int majorityElement(vector<int>& nums) {
        unordered_map<int, int> freq;

        for (int num : nums) {
            freq[num]++;

            if (freq[num] > nums.size() / 2)
                return num;
        }

        return -1;
    }
};
```

## Complexity

- **Time Complexity:** `O(n)` average
- **Space Complexity:** `O(n)`

## Key Learning

An `unordered_map` can be used as a frequency table where:

```cpp
freq[num]++;
```

counts how many times each number appears.

Instead of first counting every element and then checking the frequencies in another loop, we can check the frequency during the same traversal and return the majority element as soon as it crosses `n/2`.