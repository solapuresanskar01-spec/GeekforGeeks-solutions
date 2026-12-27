## 01. Vertical Tree Traversal

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/print-a-binary-tree-in-vertical-order/1)

### Problem Description

**Task:** Given the root of a Binary Tree, find the vertical traversal of the tree starting from the leftmost level to the rightmost level.

> **Note:** If there are multiple nodes passing through a vertical line, then they should be printed as they appear in level order traversal of the tree.

#### Examples

##### Example 1

- **Input:**
```text
root = [1, 2, 3, 4, 5, 6, 7, N, N, N, 8, N, 9, N, 10, 11, N]
```
- **Output:**
```text
[[4], [2], [1, 5, 6, 11], [3, 8, 9], [7], [10]]
```
- **Explanation:** The below image shows the horizontal distances used to print vertical traversal starting from the leftmost level to the rightmost level.

##### Example 2

- **Input:**
```text
root = [1, 2, 3, 4, 5, N, 6]
```
- **Output:**
```text
[[4], [2], [1, 5], [3], [6]]Explanation: From left to right the vertical order will be [[4], [2], [1, 5], [3], [6]]
```

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(n)

### Accepted Solutions (1)

#### Solution 1 (C++)

- **Submitted:** 2026-12-27 14:28:49
- **Status:** Correct
- **Marks:** 4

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
    vector<vector<int>> verticalOrder(Node *root) {
        // code here
        map<int,map<int,vector<int>>> nodes;
        queue<pair<Node* ,pair<int,int>>> q;
        vector<vector<int>> ans;
        if(root == NULL){
            return ans;
        }
        q.push(make_pair(root,make_pair(0,0)));
        while(!q.empty()){
            pair<Node* ,pair<int,int>> temp = q.front();
            q.pop();
            Node* frontnode = temp.first;
            int hd = temp.second.first;
            int lvl = temp.second.second;
            nodes[hd][lvl].push_back(frontnode->data);
            if(frontnode->left){
                q.push(make_pair(frontnode->left,make_pair(hd-1,lvl+1)));
            }
            if(frontnode->right){
                q.push(make_pair(frontnode->right,make_pair(hd+1,lvl+1)));
            }
        }
        
            for(auto i : nodes){
                vector<int> col;
                for(auto j:i.second){
                    for(auto k : j.second){
                        col.push_back(k);
                    }
                }
                ans.push_back(col);
            }
            return ans;
    }
};
```

*Generated on: 12/27/2026, 2:29:04 PM*