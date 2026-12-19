## 01. Maximum Product Subarray

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/maximum-product-subarray3604/1?source=gfg-160-problems)

### Problem Description

**Task:** Given an array arr[] that contains positive and negative integers (may contain 0 as well). Find the maximum product that we can get in a subarray of arr[].Note: It is guaranteed that the answer fits in a 32-bit integer.ExamplesInput: arr[] = [-2, 6, -3, -10, 0, 2]

#### Examples

##### Example 1

- **Output:**
```text
30
```
- **Explanation:** The subarray with maximum product is [-3, -10] with product = (-3) * (-10) = 30.Input: arr[] = [2, 3, 4] Output: 24 Explanation: For an array with all positive elements, the result is product of all elements.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (C++)

- **Submitted:** 2026-12-19 15:36:43
- **Status:** Correct
- **Marks:** 4

```cpp
class Solution {
  public:
    int maxProduct(vector<int> &arr) {
        // code here
        int n = arr.size();
        int cmax=arr[0];
        int cmin=arr[0];
        int ans =arr[0];
        for(int i=1;i<n;i++){
            if(arr[i]<0){swap(cmax,cmin);}
            cmax=max(arr[i],cmax*arr[i]);
            cmin=min(arr[i],cmin*arr[i]);
            ans=max(ans,cmax);
        }
        return ans;
    }
};
```

*Generated on: 12/19/2026, 3:36:53 PM*