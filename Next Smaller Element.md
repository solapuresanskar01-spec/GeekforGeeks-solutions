## 01. Next Smaller Element

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/immediate-smaller-element1142/1)

### Problem Description

**Task:** You are given an integer array arr[ ]. For every element in the array, your task is to find its Next Smaller Element (NSE). The Next Smaller Element (NSE) of an element x is the first element that appears to the right of x in the array and is strictly smaller than x.If no such element exists, assign -1 as the NSE for that position.Examples:Input: arr[] = [4, 8, 5, 2, 25]

#### Examples

##### Example 1

- **Output:**
```text
[1, -1]
```
- **Explanation:** 4 will be updated to 1 and 1 will be updated to -1.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (C++)

- **Submitted:** 2026-12-13 13:11:11
- **Status:** Correct
- **Marks:** 4

```cpp
class Solution {
  public:
    vector<int> nextSmallerEle(vector<int>& arr) {
        //  code here
        int n=arr.size();
        stack<int> s;
        s.push(-1);
        vector<int> ans(n);
        for(int i=n-1;i>=0;i--){
            int curr=arr[i];
            while(s.top()>=curr){
                s.pop();
            }
            ans[i]=s.top();
            s.push(curr);
        }
        return ans;
        
    }
};
```

*Generated on: 12/13/2026, 1:11:20 PM*