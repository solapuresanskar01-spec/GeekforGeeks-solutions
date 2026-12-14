## 01. Celebrity Problem

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/the-celebrity-problem/1)

### Problem Description

**Task:** Consider a party being organized by some people. A celebrity is a person who is known to all but does not know anyone at the party. A square matrix mat[][] is used to represent people at the party such that if an element of row i and column j is set to 1 it means i^th person knows j^th person.You need to return index of the celebrity in the party.If the celebrity does not exist, return -1.Note: Follow 0-based indexing.Examples:Input: mat[][] = [[1, 1, 0], [0, 1, 0], [0, 1, 1]]

#### Examples

##### Example 1

- **Output:**
```text
0
```
- **Explanation:** Since both the people at the party know each other. Hence none of them is a celebrity person.Input: mat[][] = [[1]]

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (C++)

- **Submitted:** 2026-12-14 22:00:41
- **Status:** Correct
- **Marks:** 4

```cpp
class Solution {
  public:
    bool knows(vector<vector<int>>& mat, int a,int b,int n){
        if(mat[a][b]==1){return true;}
        else{return false;}
    }
    int celebrity(vector<vector<int>>& mat) {
        // code here
        int n=mat.size();
        stack<int> s;
        for(int i=0;i<n;i++){
         s.push(i);
        }
        while(s.size() > 1){
            int a=s.top();
            s.pop();
            int b=s.top();
            s.pop();
            if(knows(mat,a,b,n)){
                s.push(b);
            }
            else{
                s.push(a);
            }
        }
        int candidate=s.top();
        for(int i=0;i<n;i++){

            if(i != candidate){

                // Candidate should not know anybody.
                if(mat[candidate][i] == 1){
                    return -1;
                }

                // Everybody should know the candidate.
                if(mat[i][candidate] == 0){
                    return -1;
                }
            }
        }

        return candidate;
    }
};
```

*Generated on: 12/14/2026, 10:00:52 PM*