# 003 - Longest Common Prefix

## Problem

Given an array of strings `strs`, find the longest common prefix shared among all strings.

If there is no common prefix, return an empty string `""`.

### Example

**Input:**
```text
strs = ["flower", "flow", "flight"]
```

**Output:**
```text
"fl"
```

---

## Approach

- Take the first string as the reference.
- Compare each character of the first string with the character at the same position in every other string.
- If a string is shorter or the characters do not match, return the prefix found so far.
- If all strings have the same character, add it to the prefix.
- Continue until a mismatch is found or the first string ends.

---

## C++ Solution

```cpp
class Solution {
public:
    string longestCommonPrefix(vector<string>& strs) {

        string prefix = "";

        for (int i = 0; i < strs[0].size(); i++)
        {
            for (int j = 1; j < strs.size(); j++)
            {
                if (i >= strs[j].size() || strs[j][i] != strs[0][i])
                {
                    return prefix;
                }
            }

            prefix += strs[0][i];
        }

        return prefix;
    }
};
```

## Complexity

- **Time Complexity:** `O(n × m)`
- **Space Complexity:** `O(m)`

Where:
- `n` = number of strings
- `m` = length of the prefix/reference string

## Key Learning

This problem helped me understand:

- Working with `vector<string>` in C++
- Accessing characters using `strs[j][i]`
- Nested loops for comparing multiple strings
- Building a string using `+=`
- Handling strings of different lengths