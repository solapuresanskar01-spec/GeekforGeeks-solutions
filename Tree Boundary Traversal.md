## 01. Tree Boundary Traversal

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/boundary-traversal-of-binary-tree/1)

### Problem Description

**Task:** Given a root of a Binary Tree, return its boundary traversal in the following order:Left Boundary: The root (if it is not a leaf), followed by the non-leaf nodes on the path that starts at the left child of the root and moves down, preferring the left child over the right.Leaf Nodes: All leaf nodes from left to right, covering every leaf in the tree.Reverse Right Boundary: The non-leaf nodes on the path that starts at the right child of the root and moves down, preferring the right child over the left, added in reverse order.Note: The root is included once, leaves are added separately to avoid repetition, and the right boundary follows traversal preference not the path from the rightmost leaf.Examples:Input: root = [1, 2, 3, 4, 5, 6, 7, N, N, 8, 9]

#### Examples

##### Example 1

- **Output:**
```text
[1, 4, 3, 2]
```
- **Explanation:** Root: [1] Left boundary: [] (as there is no left subtree) Leaf nodes: [4] Right boundary: [3, 2] (in reverse order) Final traversal: [1, 4, 3, 2]

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(h)

### Accepted Solutions (1)

#### Solution 1 (C++)

- **Submitted:** 2026-12-26 15:41:04
- **Status:** Correct
- **Marks:** 4

```cpp
/* Structure of a Binary Tree node
class Node {
  public:
    int data;
    Node* left, *right;
    Node(int val) {
        data = val;
        left = right = nullptr;
    }
}; */

class Solution {
  public:
    void traversalleft(Node *root, vector<int> &ans){
        if((root == NULL) ||(root->left == NULL && root ->right == NULL)){return;}
        ans.push_back(root->data);
        if(root->left){
            traversalleft(root->left,ans);
        }
        else{
            traversalleft(root->right,ans);
        }
    }
    void traveresalLeaf(Node *root,vector<int> &ans){
        if(root == NULL){
            return;
        }
        if(root->left == NULL && root ->right == NULL){
            ans.push_back(root->data);
            return;
        }
        traveresalLeaf(root->left, ans);
        traveresalLeaf(root->right, ans);
    }
    void traversalRight(Node *root, vector<int> &ans){
        if((root == NULL) ||(root->left == NULL && root ->right == NULL)){return;}
        
        if(root->right){
            traversalRight(root->right,ans);
        }
        else{
            traversalRight(root->left,ans);
        }
        ans.push_back(root->data);
    }
    
    vector<int> boundaryTraversal(Node *root) {
        // code here
        vector<int> ans;
        if(root == NULL){
            return ans;
        }
        ans.push_back(root->data);
        traversalleft(root->left,ans);
        traveresalLeaf(root->left,ans);
        traveresalLeaf(root->right,ans);
        traversalRight(root->right,ans);
        return ans;
    }
};
```

*Generated on: 12/26/2026, 3:41:15 PM*