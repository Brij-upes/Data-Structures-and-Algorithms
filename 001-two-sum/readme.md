# Two Sum

**LeetCode #1 — Easy**

## Problem

Given an array of integers `nums` and an integer `target`, find the indices of two numbers whose sum equals the target.

### Example

```text
Input:
nums = [2, 7, 11, 15]
target = 9

Output:
[0, 1]
```

Because:

```text
nums[0] + nums[1] = 2 + 7 = 9
```

## Approach — Hash Map

Instead of checking every possible pair, an `unordered_map` is used to store previously visited numbers and their indices.

For every element:

1. Calculate the number needed to reach the target.

```cpp
needed = target - nums[i];
```

2. Check whether `needed` already exists in the hash map.

3. If it exists, return its index and the current index.

4. Otherwise, store the current number and its index.

```cpp
mp[nums[i]] = i;
```

## Complexity

- **Time Complexity:** `O(n)` average
- **Space Complexity:** `O(n)`

## C++ Solution

```cpp
#include <vector>
#include <unordered_map>

using namespace std;

class Solution {
public:
    vector<int> twoSum(vector<int>& nums, int target) {

        unordered_map<int, int> mp;

        for(int i = 0; i < nums.size(); i++) {

            int needed = target - nums[i];

            if(mp.find(needed) != mp.end()) {
                return {mp[needed], i};
            }

            mp[nums[i]] = i;
        }

        return {};
    }
};
```

## What I Learned

- Using `vector` in C++
- Using `unordered_map` as a hash table
- Searching a hash map using `find()`
- Storing values with their indices
- Reducing a brute-force `O(n²)` approach to `O(n)` average time using hashing