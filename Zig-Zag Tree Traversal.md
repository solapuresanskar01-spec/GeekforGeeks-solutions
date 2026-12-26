## 01. Zig-Zag Tree Traversal

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/zigzag-tree-traversal/1)

### Problem Description

**Task:** Given the root of a binary tree. Find the zig-zag level order traversal of the binary tree. Note: In zig zag traversal we traverse the nodes from left to right for odd-numbered levels, and from right to left for even-numbered levels.

#### Examples

##### Example 1

- **Input:**
```text
root = [1, 2, 3, 4, 5, 6, 7]
```
- **Output:**
```text
[1, 3, 2, 4, 5, 6, 7]Explanation:Level 1 (left to right): [1]Level 2 (right to left): [3, 2]Level 3 (left to right): [4, 5, 6, 7]Final result: [1, 3, 2, 4, 5, 6, 7]
```

##### Example 2

- **Input:**
```text
root = [7, 9, 7, 8, 8, 6, N, 10, 9]
```
- **Output:**
```text
[7, 7, 9, 8, 8, 6, 9, 10] Explanation:Level 1 (left to right): [7]Level 2 (right to left): [7, 9]Level 3 (left to right): [8, 8, 6]Level 4 (right to left): [9, 10]Final result: [7, 7, 9, 8, 8, 6, 9, 10]
```

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(n)

### Accepted Solutions (1)

#### Solution 1 (C++)

- **Submitted:** 2026-12-26 14:31:55
- **Status:** Correct
- **Marks:** 4

```cpp
/* Structure of Binary Tree Node
class Node {
    int data;
    Node *left;
    Node *right;

    Node(int val) {
        data = val;
        left = right = NULL;
    }
};*/

class Solution {
  public:
    vector<int> zigZagTraversal(Node* root) {
        // code here
        vector<int> ans;
        if(root == NULL){
            return ans;
        }
        
        bool leftTOright = true;
        queue<Node*> q;
        q.push(root);
        while(!q.empty()){
            int size = q.size();
            vector<int> an(size);
            for(int i=0;i<size;i++){
                Node* frontnode = q.front();
                q.pop();
                int index = leftTOright?i:size-i-1;
                an[index]=frontnode->data;
                if(frontnode->left){q.push(frontnode->left);}
                if(frontnode->right){q.push(frontnode->right);}
            }
            leftTOright = !leftTOright;
            
            for(auto i : an){
                ans.push_back(i);
            }
        }
        return ans;
        
    }
};
```

*Generated on: 12/26/2026, 2:32:06 PM*