## 01. Second Largest

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/second-largest3735/1?source=gfg-160-problems)

### Problem Description

**Task:** Given an array of positive integers arr[], return the second largest element from the array. If the second largest element doesn't exist then return -1.Note: The second largest element should not be equal to the largest element.Examples:Input: arr[] = [12, 35, 1, 10, 34, 1]

#### Examples

##### Example 1

- **Output:**
```text
-1
```
- **Explanation:** The largest element of the array is 10 and the second largest element does not exist.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (C)

- **Submitted:** 2026-12-15 23:01:46
- **Status:** Correct
- **Marks:** 2

```c
int getSecondLargest(int *arr, int n) {
    // codeint hermine
    int l=INT_MIN;
    int sl=INT_MIN;
    for(int i=0 ; i<n;i++){
        if(arr[i]>l){
            sl=l;
            l=arr[i];

        }
        else if(arr[i]<l && arr[i]>sl){
            sl=arr[i];
        }

    }
    if(sl==INT_MIN){return -1;}
    return sl;
}
```

*Generated on: 12/15/2026, 11:02:00 PM*