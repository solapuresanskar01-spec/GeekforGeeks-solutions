## 01. Bottom View of Binary Tree

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/bottom-view-of-binary-tree/1)

### Problem Description

**Task:** Given a binary tree, and your task is to return its bottom view. The bottom view of a binary tree is the set of nodes visible when the tree is viewed from the bottom.Note: If there are multiple bottom-most nodes for a horizontal distance from the root, then the latter one in the level order traversal is considered.Examples :Input: root = [1, 2, 3, 4, 5, N, 6] Output: [4, 2, 5, 3, 6]Explanation: The Green nodes represent the bottom view of below binary tree. Input: root = [20, 8, 22, 5, 3, 4, 25, N, N, 10, 14, N, N, 28, N] Output: [5, 10, 4, 28, 25]Explanation: The Green nodes represent the bottom view of below binary tree.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(n)

### Accepted Solutions (1)

#### Solution 1 (C++)

- **Submitted:** 2026-12-27 15:58:09
- **Status:** Correct
- **Marks:** 4

```cpp
/* 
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
}; */

class Solution {
  public:
    vector<int> bottomView(Node *root) {
        // code here
        vector<int> ans;
        if(root == NULL){
            return ans;
        }
        map<int,int> topnode;
        queue<pair<Node* ,int>> q;
        q.push(make_pair(root,0));
        while(!q.empty()){
            pair<Node* ,int> temp = q.front();
            q.pop();
            Node* frontnode = temp.first;
            int hd = temp.second;
            topnode[hd]= frontnode->data;
            if(frontnode ->left ){
                q.push(make_pair(frontnode->left, hd-1));
            }
            if(frontnode ->right ){
                q.push(make_pair(frontnode->right, hd+1));
            }
        }
        for(auto i : topnode){
            ans.push_back(i.second);
        }
        return ans;

    }
};
```

*Generated on: 12/27/2026, 3:58:19 PM*