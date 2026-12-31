# 007 - Valid Parentheses

## Problem
Given a string `s` containing only the characters:

`(` `)` `{` `}` `[` `]`

Check whether the given string has valid parentheses.

A string is valid if:
- Every opening bracket has a matching closing bracket.
- Brackets are closed in the correct order.
- Every closing bracket matches the most recent opening bracket.

## Approach - Stack

I used a **stack** because brackets follow the **LIFO (Last In, First Out)** property.

### Steps
1. Traverse through every character of the string.
2. If the character is an opening bracket `(`, `{`, or `[`, push it into the stack.
3. If it is a closing bracket:
   - First check whether the stack is empty.
   - If empty, return `false`.
   - Otherwise, compare the closing bracket with the bracket at the top of the stack.
4. If they do not match, return `false`.
5. If they match, pop the opening bracket from the stack.
6. After traversing the complete string, the stack should be empty for the string to be valid.

## Code

```cpp
class Solution {
public:
    bool isValid(string s) {
        stack<char> st;

        for (char c : s) {
            if (c == '(' || c == '{' || c == '[') {
                st.push(c);
            } 
            else {
                if (st.empty()) return false;

                char top = st.top();

                if ((c == ')' && top != '(') ||
                    (c == '}' && top != '{') ||
                    (c == ']' && top != '[')) {
                    return false;
                }

                st.pop();
            }
        }

        return st.empty();
    }
};
```

## Example

### Input
```text
s = "({[]})"
```

### Output
```text
true
```

### Explanation
Each closing bracket correctly matches the latest opening bracket stored in the stack.

## Complexity

- **Time Complexity:** `O(n)`
- **Space Complexity:** `O(n)`

## Key Learning

This problem helped me understand how a **stack** can be used when we need to match elements in reverse order using the **LIFO** principle.