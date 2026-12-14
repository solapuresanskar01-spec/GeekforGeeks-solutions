## 01. Histogram Max Rectangular Area

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/maximum-rectangular-area-in-a-histogram-1587115620/1)

### Problem Description

**Task:** Given a histogram represented by an array arr[], where each element of the array denotes the height of the bars in the histogram. All bars have the same width of 1 unit.
Find the largest rectangular area possible in the given histogram, where the rectangle can be formed using a number of contiguous bars.

#### Examples

##### Example 1

- **Input:**
```text
arr[] = [60, 20, 50, 40, 10, 50, 60]
```
- **Output:**
```text
100
```
- **Explanation:** We get the maximum by picking bars highlighted above in green (50, and 60). The area is computed = 50 * 2 = 100.

##### Example 2

- **Input:**
```text
arr[] = [3, 5, 1, 7, 5, 9]
```
- **Output:**
```text
15
```
- **Explanation:** We get the maximum by picking bars 7, 5 and 9. The area is computed = 5 * 3 = 15.

##### Example 3

- **Input:**
```text
arr[] = [3]
```
- **Output:**
```text
3
```
- **Explanation:** In this example the largest area would be 3 of height 3 and width 1.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(n)

### Accepted Solutions (1)

#### Solution 1 (C++)

- **Submitted:** 2026-12-14 21:23:47
- **Status:** Correct
- **Marks:** 8

```cpp
class Solution {
  public:
    vector<int> nextsmallestindx(vector<int>& arr,int n){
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
    vector<int> prevsmallestindx(vector<int>& arr,int n){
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
    int getMaxArea(vector<int> &arr) {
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
};
```

*Generated on: 12/14/2026, 9:24:16 PM*