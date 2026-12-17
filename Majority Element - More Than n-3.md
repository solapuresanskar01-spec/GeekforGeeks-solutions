## 01. Majority Element - More Than n/3

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/majority-vote/1?source=gfg-160-problems)

### Problem Description

**Task:** Given an array arr[] consisting of n integers, find all the array elements which occurs more than floor(n/3) times. Return the resulting array in strictly increasing order. If no such elements exist, return an empty array.Examples:Input: arr[] = [2, 2, 3, 1, 3, 2, 1, 1]

#### Examples

##### Example 1

- **Output:**
```text
[-5]Explanation: The frequency of -5 is 2, which is more than floor n/3 (3/3 = 1).Input: arr[] = [3, 2, 2, 4, 1, 4]Output: []Explanation: There is no majority element.
```
- **Explanation:** The frequency of 1 and 2 is 3, which is more than floor n/3 (8/3 = 2).Input: arr[] = [-5, 3, -5]

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (C++)

- **Submitted:** 2026-12-17 18:15:58
- **Status:** Correct
- **Marks:** 4

```cpp
class Solution {
  public:
    vector<int> findMajority(vector<int>& arr) {
        // code here
        int n =arr.size();
        vector<int> ans;
        for(int i=0;i<n;i++){
            bool already = false;
            for(int j=i+1;j<n;j++){
                if(arr[i]==arr[j]){
                    already=true;
                    break;
                }
            }
            if(already){continue;}
            int c=0;
            for(int k=0;k<n;k++){
                 if(arr[i]==arr[k]){
                     c++;
                 }
            }
            if(c>n/3){
                ans.push_back(arr[i]);
            }
        }
        sort(ans.begin(),ans.end());
        return ans;
    }
};
```

*Generated on: 12/17/2026, 6:16:09 PM*