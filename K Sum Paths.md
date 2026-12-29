## 01. K Sum Paths

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/k-sum-paths/1)

### Problem Description

**Task:** Given the root of a binary tree and an integer k, count the number of downward-only paths where the sum of the node values in the path equals k.

> **Note:** A path can start and end at any node within the tree but must always move downward (from parent to child).

#### Examples

##### Example 1

- **Input:**
```text
root = [8, 4, 5, 3, 2, N, 2, 3, -2, N, 1], k = 7Output: 3
```
- **Explanation:** The following paths sum to k

##### Example 2

- **Input:**
```text
root = [1, 2, 3], k = 3Output: 2 Explanation: The following paths sum to k
```

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(h)

### Accepted Solutions (1)

#### Solution 1 (C++)

- **Submitted:** 2026-12-29 15:02:00
- **Status:** Correct
- **Marks:** 4

```cpp
/* Structure of Tree Node
class Node {
  public:
    int data;
    Node *left;
    Node *right;

    Node(int val) {
        data = val;
        left = right = nullptr;
    }
};
*/
class Solution {
  public:
    void solve(Node* root, int k, int &count,vector<int> &path){
        if(root == NULL){
            return;
        }
        path.push_back(root->data);
        solve(root->left,k,count,path);
        solve(root->right,k,count,path);
        int siz = path.size();
        int sum =0;
        for(int i=siz-1;i>=0;i--){
            sum+=path[i];
            if(sum == k){
                count++;
            }
        }
        path.pop_back();
    }
    int countAllPaths(Node *root, int k) {
        // code here
        vector<int> path;
        int count =0;
        solve(root,k,count,path);
        return count;
    }
};
```

*Generated on: 12/29/2026, 3:02:10 PM*