## 01. Balanced Tree Check

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/check-for-balanced-tree/1)

### Problem Description

**Task:** Given the root of a binary tree, determine if it is height-balanced or not.

> **Note:** A binary tree is considered height-balanced if the absolute difference in heights of the left and right subtrees is at most 1 for every node in the tree.

#### Examples

##### Example 1

- **Input:**
```text
root = [10, 20, 30, 40, 60]Output: true Explanation: The height difference between the left and right subtrees at all nodes is at most 1. Hence, the tree is balanced.
```

##### Example 2

- **Input:**
```text
root = [1, 2, 3, 4, N, N, N, 5] Output: false
```
- **Explanation:** The height difference between the left and right subtrees at node 2 is 2, which exceeds 1. Hence, the tree is not balanced.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(h)

### Accepted Solutions (1)

#### Solution 1 (C++)

- **Submitted:** 2026-12-24 18:37:17
- **Status:** Correct
- **Marks:** 2

```cpp
/* Structure of binary tree node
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
    // int height(Node* root){
    //     if(root == NULL){
    //         return 0;
    //     }
    //     int left = height(root->left);
    //     int right= height(root->right);
    //     return max(left,right)+1;
    // }
    // bool isBalanced(Node* root) {
    //     // code here
    //     if(root == NULL){return true;}
    //     bool left = isBalanced(root->left);
    //     bool right= isBalanced(root->right);
    //     bool diff = abs(height(root->left)-height(root->right))<=1;
    //     if(left && right && diff ){return true;}
        
    //     return false;
    // }
    pair<bool,int> isBalancedf(Node* root){
         if(root == NULL){
            pair<bool,int> p =make_pair(true,0);
            return p;}
        pair<bool,int> left = isBalancedf(root->left);
        pair<bool,int> right = isBalancedf(root->right);
        bool leftans = left.first;
        bool rightans= right.first;
        
        bool diff = abs(left.second-right.second)<=1;
        pair<bool,int> ans;
        ans.second = max(left.second,right.second)+1;
        
        if(leftans && rightans && diff ){ans.first = true;}
        else{ans.first = false;}
        return ans;
    }
    bool isBalanced(Node* root) {
        return isBalancedf(root).first;}
};
```

*Generated on: 12/24/2026, 6:37:31 PM*