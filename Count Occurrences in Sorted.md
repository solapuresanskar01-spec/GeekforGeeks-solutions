## 01. Count Occurrences in Sorted

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/number-of-occurrence2259/1?source=gfg-160-problems)

### Problem Description

**Task:** Given a sorted array arr[] and a number target, find the number of occurrences of target in given array. Examples:Input: arr[] = [1, 1, 2, 2, 2, 2, 3], target = 2

#### Examples

##### Example 1

- **Output:**
```text
3
```
- **Explanation:** target = 12 occurs 3 times in the given array so the output is 3.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(log n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (C++)

- **Submitted:** 2026-12-20 23:54:14
- **Status:** Correct
- **Marks:** 4

```cpp
class Solution {
  public:
    int countFreq(vector<int>& arr, int target) {
        // code here
        int ans=0;
        for(int i=0;i<arr.size();i++){
            if(arr[i]==target){
                ans++;
            }
        }
        return ans;
    }
};
```

*Generated on: 12/20/2026, 11:54:23 PM*