## 01. Top View of Binary Tree

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/top-view-of-binary-tree/1)

### Problem Description

**Task:** Given a binary tree, task is to return its top view. The top view of a binary tree is the set of nodes visible when the tree is viewed from the top.Return the nodes from the leftmost node to the rightmost node.If multiple nodes overlap at the same horizontal position, only the topmost (closest to the root) node is included in the view. Examples:Input: root = [1, 2, 3]Output: [2, 1, 3]Explanation: The Green colored nodes represents the top view in the below Binary tree. Input: root = [10, 20, 30, 40, 60, 90, 100]Output: [40, 20, 10, 30, 100]Explanation: The Green colored nodes represents the top view in the below Binary tree.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(n)

### Accepted Solutions (1)

#### Solution 1 (C++)

- **Submitted:** 2026-12-27 15:54:36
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
    vector<int> topView(Node *root) {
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
            if(topnode.find(hd) == topnode.end()){
                topnode[hd]= frontnode->data;
            }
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

*Generated on: 12/27/2026, 3:54:47 PM*