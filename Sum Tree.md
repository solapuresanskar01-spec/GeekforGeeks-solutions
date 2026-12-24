## 01. Sum Tree

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/sum-tree/1)

### Problem Description

**Task:** Given the root of a Binary Tree with n nodes, check whether it is a Sum Tree and return true if it is, otherwise return false. A Sum Tree is a Binary Tree in which the value of every non-leaf node is equal to the sum of all nodes present in its left and right subtrees. An empty tree and a leaf node are also considered Sum Trees.Examples:Input: root[] = [3, 1, 2] Output: true

#### Examples

##### Example 1

- **Explanation:** The given tree is not a Sum Tree. For the root node, the sum of nodes in the left and right subtrees is 40 + 30 = 70, which is not equal to the root value 10.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(h)

### Accepted Solutions (1)

#### Solution 1 (C++)

- **Submitted:** 2026-12-24 22:34:58
- **Status:** Correct
- **Marks:** 4

```cpp
/* Definition for Node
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
    pair<bool,int> issum(Node* node){
        if(node == NULL){
            pair<bool, int> p = make_pair(true, 0);
            return p;
        }
        if(node->left == NULL && node->right == NULL){
            pair<bool, int> p = make_pair(true, node->data);
            return p;
        }
        pair<bool,int> lefta = issum(node->left);
        pair<bool,int> righta = issum(node->right);
        bool left = lefta.first;
        bool right= righta.first;
        bool cond = node->data == lefta.second + righta.second;
        
        pair<bool,int> ans;
        if(left && right && cond){
            ans.first = true;
            ans.second = 2*node->data;}
        else{ans.first = false;}
        return ans;
    }
    bool isSumTree(Node* node) {
        // code here
        return issum(node).first;
    }
};
```

*Generated on: 12/24/2026, 10:35:10 PM*