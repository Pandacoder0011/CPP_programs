# Q 88. Merge Sorted Array

## Problem Statement

You are given two integer arrays `nums1` and `nums2`, sorted in non-decreasing order, and two integers `m` and `n`, representing the number of elements in `nums1` and `nums2` respectively.

Merge `nums1` and `nums2` into a single array sorted in non-decreasing order.

**Important:** The final sorted array should not be returned by the function, but instead be stored inside the array `nums1`. To accommodate this, `nums1` has a length of `m + n`, where:
- The first `m` elements denote the elements that should be merged
- The last `n` elements are set to 0 and should be ignored

`nums2` has a length of `n`.

## Examples

### Example 1
```
Input: nums1 = [1,2,3,0,0,0], m = 3, nums2 = [2,5,6], n = 3
Output: [1,2,2,3,5,6]
Explanation: The arrays we are merging are [1,2,3] and [2,5,6].
The result of the merge is [1,2,2,3,5,6] with the underlined elements coming from nums1.
```

### Example 2
```
Input: nums1 = [1], m = 1, nums2 = [], n = 0
Output: [1]
Explanation: The arrays we are merging are [1] and [].
The result of the merge is [1].
```

### Example 3
```
Input: nums1 = [0], m = 0, nums2 = [1], n = 1
Output: [1]
Explanation: The arrays we are merging are [] and [1].
The result of the merge is [1].
Note that because m = 0, there are no elements in nums1. The 0 is only there to ensure the merge result can fit in nums1.
```

## Constraints

- `nums1.length == m + n`
- `nums2.length == n`
- `0 <= m, n <= 200`
- `1 <= m + n <= 200`
- `-10^9 <= nums1[i], nums2[j] <= 10^9`

## Follow-up

Can you come up with an algorithm that runs in **O(m + n)** time?

## Solution

### Approach: Two Pointers from the End

The key insight is to work **backwards** from the end of `nums1`. Since `nums1` has extra space at the end (the last `n` elements), we can use this space to avoid overwriting elements.

**Algorithm:**
1. Initialize three pointers:
   - `i` pointing to the last valid element in `nums1` (position `m - 1`)
   - `j` pointing to the last element in `nums2` (position `n - 1`)
   - `k` pointing to the last position in `nums1` (position `m + n - 1`)

2. Compare elements from both arrays starting from the end and place the larger element at position `k`, moving the corresponding pointer backwards

3. If there are remaining elements in `nums2`, copy them to `nums1` (remaining elements in `nums1` are already in place)

**Time Complexity:** O(m + n) - We traverse each element exactly once
**Space Complexity:** O(1) - We only use a few pointers, no extra data structures

### Code

```cpp
#include <vector>
using namespace std;

class Solution {
public:
    void merge(vector<int>& nums1, int m, vector<int>& nums2, int n) {
        int i = m - 1;        // last valid element in nums1
        int j = n - 1;        // last element in nums2
        int k = m + n - 1;    // last position in nums1

        while (i >= 0 && j >= 0) {
            if (nums1[i] > nums2[j]) {
                nums1[k] = nums1[i];
                i--;
            } else {
                nums1[k] = nums2[j];
                j--;
            }
            k--;
        }

        // Copy remaining elements of nums2 (if any)
        while (j >= 0) {
            nums1[k] = nums2[j];
            j--;
            k--;
        }
    }
};
```

### Explanation

- We start from the **end** of both arrays because `nums1` has enough space there
- We compare the last elements of both arrays and place the larger one at the end of `nums1`
- We continue this process, moving backwards
- If `nums2` has remaining elements after `nums1` is exhausted, we copy them (the remaining elements of `nums1` are already in their correct positions)
- If `nums1` has remaining elements, we don't need to do anything since they're already in place

**Example Walkthrough:** `nums1 = [1,2,3,0,0,0]`, `m = 3`, `nums2 = [2,5,6]`, `n = 3`

```
Initial: nums1 = [1,2,3,0,0,0]
         nums2 = [2,5,6]
         i=2, j=2, k=5

Step 1: nums1[2]=3, nums2[2]=6 → 3 < 6 → nums1[5]=6, j=1, k=4
        nums1 = [1,2,3,0,0,6]

Step 2: nums1[2]=3, nums2[1]=5 → 3 < 5 → nums1[4]=5, j=0, k=3
        nums1 = [1,2,3,0,5,6]

Step 3: nums1[2]=3, nums2[0]=2 → 3 > 2 → nums1[3]=3, i=1, k=2
        nums1 = [1,2,3,3,5,6]

Step 4: nums1[1]=2, nums2[0]=2 → 2 >= 2 → nums1[2]=2, j=-1, k=1
        nums1 = [1,2,2,3,5,6]

i >= 0 but j < 0, so we stop

Final: nums1 = [1,2,2,3,5,6] ✓
```

This solution elegantly solves the problem in **O(m + n)** time and **O(1)** space!
