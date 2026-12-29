# Roman to Integer

## Problem

Given a Roman numeral string, convert it into its corresponding integer value.

Roman numerals use the following symbols:

| Symbol | Value |
|---|---:|
| I | 1 |
| V | 5 |
| X | 10 |
| L | 50 |
| C | 100 |
| D | 500 |
| M | 1000 |

## Approach

I used an `unordered_map` to store each Roman symbol and its corresponding integer value.

Then I traverse the string from left to right and compare the current Roman numeral with the next one.

- If `current < next`, subtract the current value from the total.
- Otherwise, add the current value to the total.
- The last character is always added because there is no next character to compare with.

### Example

For `XIV`:

```text
X = 10 → Add
I = 1, V = 5 → 1 < 5, so subtract I
V = 5 → Add

Total = 10 - 1 + 5 = 14
```

## Complexity

- **Time Complexity:** O(n)
- **Space Complexity:** O(1)

The map contains only the seven fixed Roman numeral symbols.

## Key Learning

This problem helped me practice:

- Traversing strings
- Using `unordered_map`
- Comparing the current and next elements
- Handling the last element safely
- Converting a simple observation into an algorithm