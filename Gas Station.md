## 01. Gas Station

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/circular-tour-1587115620/1)

### Problem Description

**Task:** There are n gas stations along a circular tour. You are given two integer arrays gas[] and cost[], where gas[i] is the amount of gas available at station i and cost[i] is the gas needed to travel from station i to station (i+1). You have a car with an unlimited gas tank and start with an empty tank at some station. Your task is to return the index of the starting station if it is possible to travel once around the circular route in a clockwise direction without running out of gas at any station; otherwise, return -1.Note: If a solution exists, it is guaranteed to be unique.Examples:Input: gas[] = [4, 5, 7, 4], cost[] = [6, 6, 3, 5]

#### Examples

##### Example 1

- **Output:**
```text
2
```
- **Explanation:** Start at gas station at index 2 and fill up with 7 units of gas. Your tank = 0 + 7 = 7Travel to station 3. Available gas = (7 – 3 + 4) = 8.Travel to station 0. Available gas = (8 – 5 + 4) = 7.Travel to station 1. Available gas = (7 – 6 + 5) = 6.Return to station 2. Available gas = (6 – 6) = 0.

##### Example 2

- **Input:**
```text
gas[] = [3, 9], cost[] = [7, 6]Output: -1
```
- **Explanation:** There is no gas station to start with such that you can complete the tour.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (C++)

- **Submitted:** 2026-12-19 13:23:34
- **Status:** Correct
- **Marks:** 4

```cpp
class Solution {
  public:
    int startStation(vector<int> &gas, vector<int> &cost) {
        //  code here
        int n = gas.size();
        long long deficiate=0;
        long long balance=0;
        int start=0;
        for(int i=0 ; i<n ; i++){
            balance+= gas[i]-cost[i];
            if(balance<0){
                deficiate+=balance;;
                start= i+1;
                balance =0;
            }
            
        }
        if(deficiate+balance>=0)
                return start;
            else
                return -1;
                
    }
};
```

*Generated on: 12/19/2026, 1:23:42 PM*