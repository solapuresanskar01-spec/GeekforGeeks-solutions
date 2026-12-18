## 01. First Negative in Windows of Size K

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/first-negative-integer-in-every-window-of-size-k3345/1)

### Problem Description

**Task:** Given an array arr[] and a positive integer k, find the first negative integer for each and every window(contiguous subarray) of size k.Note: If a window does not contain a negative integer, then return 0 for that window.Examples:Input: arr[] = [-8, 2, 3, -6, 10] , k = 2

#### Examples

##### Example 1

- **Output:**
```text
[0, 0] Explanation:Window [12, 1, 3] No negative integers, output is 0. Window [1, 3, 5] No negative integers, output is 0.
```

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(k)

### Accepted Solutions (1)

#### Solution 1 (C++)

- **Submitted:** 2026-12-19 00:33:20
- **Status:** Correct
- **Marks:** 4

```cpp
class Solution {
  public:
    vector<int> firstNegInt(vector<int>& arr, int k) {
        // code here
        deque<int> dq;
        vector<int> ans;
        for(int i=0;i<k;i++){
            if(arr[i] < 0 ){
                dq.push_back(i);
            }
        }
        if(dq.size()>0){ans.push_back(arr[dq.front()]);}
        else{
            ans.push_back(0);
        }
        for(int i=k;i<arr.size();i++){
            if(!dq.empty() && i-dq.front() >= k){
                dq.pop_front();
            }
            if(arr[i]< 0){
                dq.push_back(i);
            }
           if(dq.size()>0){ans.push_back(arr[dq.front()]);}
            else{
                ans.push_back(0);
            }
        }
        return ans;
    }
};
```

*Generated on: 12/19/2026, 12:33:32 AM*