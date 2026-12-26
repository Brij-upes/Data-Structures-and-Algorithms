# Container With Most Water

**LeetCode #11 — Medium**

## Approach: Two Pointers

I solved this problem using the **Two Pointer Approach**.

- One pointer starts from the **left** (`lp`) and another from the **right** (`rp`).
- For every iteration, I calculate the width between the two pointers.
- The height of the container is the **minimum of the two heights**.
- Then I calculate the current area:

```text
Area = Width × Minimum Height
```

- I compare the current area with the maximum area found so far and update it if necessary.
- After that, I move the pointer having the **smaller height**, because the shorter line limits the amount of water the container can hold.
- The process continues until both pointers meet.

## Complexity

- **Time Complexity:** O(n)
- **Space Complexity:** O(1)

## C++ Solution

```cpp
class Solution {
public:
    int maxArea(vector<int>& height) {
        int maxwater = 0;
        int lp = 0, rp = height.size() - 1;

        while (lp < rp) {
            int w = rp - lp;
            int ht = min(height[lp], height[rp]);
            int currwater = w * ht;

            maxwater = max(maxwater, currwater);

            height[lp] < height[rp] ? lp++ : rp--;
        }

        return maxwater;
    }
};
```

## Key Learning

In the two-pointer approach, moving the **shorter height pointer** gives us a chance to find a taller line and therefore potentially get a larger area.