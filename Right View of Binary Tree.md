## 01. Right View of Binary Tree

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/right-view-of-binary-tree/1)

### Problem Description

**Task:** Given the root of a binary Tree. Return the right view of the binary tree. The right view of a Binary Tree is the set of nodes visible when the tree is viewed from the right side.Examples :Input: root = [1, 2, 3, N, N, 4, 5]

#### Examples

##### Example 1

- **Output:**
```text
[1, 3, 5]
```

##### Example 2

- **Input:**
```text
root = [1, 2, 3, 4, N, N, N, N, 5]
```
- **Output:**
```text
[3]
```

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(n)

### Accepted Solutions (1)

#### Solution 1 (C++)

- **Submitted:** 2026-12-27 16:17:27
- **Status:** Correct
- **Marks:** 2

```cpp
/*
Definition for Node
class Node {
  public:
    int data;
    Node* left;
    Node* right;

    Node(int val) {
        data = val;
        left = right = nullptr;
    }
};
*/

class Solution {
  public:
    void solve(Node* root,vector<int> &ans,int lvl){
            if(root == NULL ){
                return;
            }
            if(lvl == ans.size()){
                ans.push_back(root->data);
            }
            
            solve(root->right,ans,lvl+1);
            solve(root->left,ans,lvl+1);

        }
        vector<int> rightView(Node *root) {
            // code here
            vector<int> ans;
            solve(root,ans,0);
            return ans;
        }
};
```

*Generated on: 12/27/2026, 4:17:35 PM*