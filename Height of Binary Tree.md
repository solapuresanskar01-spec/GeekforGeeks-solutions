## 01. Height of Binary Tree

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/height-of-binary-tree/1)

### Problem Description

**Task:** Given the root of a binary tree, find the maximum depth of the tree.

> **Note:** The maximum depth or height of the tree is the number of edges in the tree from the root to the deepest node.

#### Examples

##### Example 1

- **Input:**
```text
root = [12, 8, 18, 5, 11]Output: 2Explanation: One of the longest path from the root(node 12) goes through node 8 to node 5, which has 2 edges.
```

##### Example 2

- **Input:**
```text
root = [1, 2, 3, 4, N, 10, 5, N, N, N, N, 6, 7]Output: 3Explanation: The longest path from the root(node 1) to a leaf node 6 with 3 edges.
```

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(h)

### Accepted Solutions (1)

#### Solution 1 (C++)

- **Submitted:** 2026-12-23 16:15:52
- **Status:** Correct
- **Marks:** 2

```cpp
/* Structrue of Binary Tree Node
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
    int height(Node* root) {
        // code here
        if(root == NULL){return -1;}
        int left=height(root->left);
        int right=height(root->right);
        int ans=max(left,right)+1;
        return ans;
    }
};
```

*Generated on: 12/23/2026, 4:16:04 PM*