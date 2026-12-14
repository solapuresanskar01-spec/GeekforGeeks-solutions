## 01. Max Rectangle

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/max-rectangle/1)

### Problem Description

**Task:** Given a 2D binary matrix mat[][], where each cell contains either 0 or 1. Find the maximum area of a rectangle that can be formed using only 1's within the matrix.Examples:Input: mat[][] = [[0, 1, 1, 0], [1, 1, 1, 1], [1, 1, 1, 1], [1, 1, 0, 0]]

#### Examples

##### Example 1

- **Output:**
```text
6
```
- **Explanation:** The largest rectangle of 1's highlighted in green, matching the area of 3 * 2 = 6.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n * m)
- **Expected Auxiliary Space Complexity:** O(m)

### Accepted Solutions (1)

#### Solution 1 (C++)

- **Submitted:** 2026-12-14 22:49:33
- **Status:** Correct
- **Marks:** 8

```cpp
class Solution {
  public:
        vector<int> nextsmallestindx(vector<int>& arr, int n){
            stack<int> s;
            s.push(-1);
            vector<int> ans(n);
            for(int i=n-1;i>=0;i--){
                int curr=arr[i];
                while(s.top()!=-1 && arr[s.top()]>=curr){
                    s.pop();
                }
                ans[i]=s.top();
                s.push(i);
            }
            return ans;
        }
        vector<int> prevsmallestindx(vector<int>& arr, int n){
            stack<int> s;
            s.push(-1);
            vector<int> ans(n);
            for(int i=0;i<n;i++){
                int curr=arr[i];
                while(s.top()!=-1 && arr[s.top()]>=curr){
                    s.pop();
                }
                ans[i]=s.top();
                s.push(i);
            }
            return ans;
        }
        int getMaxArea(vector<int>& arr) {
            // code here
            int n=arr.size();
            vector<int> next(n);
            next=nextsmallestindx(arr,n);
            vector<int> prev(n);
            prev=prevsmallestindx(arr,n);
            int area=INT_MIN;
            for(int i=0;i<n;i++){
                int l=arr[i];
                if(next[i] == -1){
                    next[i]=n;
                }
                int b=next[i]-prev[i]-1;
                int narea=l*b;
                area=max(area,narea);
            }
            return area;
        }
    int maxArea(vector<vector<int>> &mat) {
        // code here
        int n=mat.size();
        int m=mat[0].size();
        int area=getMaxArea(mat[0]);
        for(int i=1;i<n;i++){
            for(int j=0;j<m;j++){
                if(mat[i][j] != 0 )
                    {mat[i][j] = mat[i][j] + mat[i-1][j];}
                else{
                    mat[i][j] =0; 
                }
            }
            area=max(area,getMaxArea(mat[i]));
        }
        return area;
    }
};
```

*Generated on: 12/14/2026, 10:49:46 PM*