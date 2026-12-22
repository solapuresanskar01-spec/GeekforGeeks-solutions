## 01. Count Leaves in Binary Tree

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/count-leaves-in-binary-tree/1)

### Problem Description

**Task:** Given a Binary Tree, you need to count leaves in it. Examples:Input: root[] = [4, 8, 10, 7, 5, 1, 3]

#### Examples

##### Example 1

- **Output:**
```text
3
```
- **Explanation:** Three leaves are 20, 27 and 40.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(n)

### Accepted Solutions (1)

#### Solution 1 (C++)

- **Submitted:** 2026-12-22 19:10:27
- **Status:** Correct
- **Marks:** 1

```cpp
/* Binary Tree node Structure 
class Node {
public:
    int data;
    Node* left;
    Node* right;

    Node(int val) {
        data = val;
        left = nullptr;
        right = nullptr;
    }
};
 */

class Solution {
  public:
    void inorder(Node* root,int &cnt){
        if(root == NULL){return;}
        inorder(root->left,cnt);
        if(root->left == NULL && root->right == NULL){
            cnt++;
        }
        inorder(root->right,cnt);
    }
    int countLeaves(Node* root) {
        // code here
        int cnt=0;
        inorder(root,cnt);
        return cnt;
        
    }
};
```

*Generated on: 12/22/2026, 7:10:38 PM*