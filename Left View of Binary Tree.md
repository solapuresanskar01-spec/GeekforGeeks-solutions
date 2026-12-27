## 01. Left View of Binary Tree

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/left-view-of-binary-tree/1)

### Problem Description

**Task:** Given the root of a binary tree. Return the left view of the binary tree. The left view of a binary tree is the set of nodes visible when the tree is viewed from the left side.Note: If the tree is empty, return an empty list.Examples :Input: root = [1, 2, 3, 4, 5, N, N] Output:[1, 2, 4]Explanation: From the left side of the tree, only the nodes 1, 2, and 4 are visible.Input: root = [1, 2, 3, N, N, 4, N, N, 5, N, N]

#### Examples

##### Example 1

- **Output:**
```text
[1, 2, 4, 5]Explanation: From the left side of the tree, only the nodes 1, 2, 4, and 5 are visible.
```

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(n)

### Accepted Solutions (1)

#### Solution 1 (C++)

- **Submitted:** 2026-12-27 16:08:24
- **Status:** Correct
- **Marks:** 2

```cpp
/* Structure of Binary Tree Node
class Node {
public:
    int data;
    Node* left;
    Node* right;

    Node(int val) {
        data = val;
        left = right = nullptr;
    }
};*/

class Solution {
  public:
    void solve(Node* root,vector<int> &ans,int lvl){
        if(root == NULL ){
            return;
        }
        if(lvl == ans.size()){
            ans.push_back(root->data);
        }
        solve(root->left,ans,lvl+1);
        solve(root->right,ans,lvl+1);
        
        
    }
    vector<int> leftView(Node *root) {
        // code here
        vector<int> ans;
        solve(root,ans,0);
        return ans;
    }
};
```

*Generated on: 12/27/2026, 4:16:20 PM*