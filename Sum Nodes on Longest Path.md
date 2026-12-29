## 01. Sum Nodes on Longest Path

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/sum-of-the-longest-bloodline-of-a-tree/1)

### Problem Description

**Task:** Given a binary tree root[], you need to find the sum of the nodes on the longest path from the root to any leaf node. If two or more paths have the same length, the path with the maximum sum of node values should be considered.Examples:Input: root[] = [4, 2, 5, 7, 1, 2, 3, N, N, 6, N]

#### Examples

##### Example 1

- **Output:**
```text
13 The highlighted nodes (4, 2, 1, 6) above are part of the longest root to leaf path having sum = (4 + 2 + 1 + 6) = 13Input: root[] = [1, 2, 3, 4, 5, 6, 7]Output: 11Explanation: The longest root-to-leaf path is 1 - > 3 - > 7, with sum 11.Input: root[] = [10, 5, 15, 3, 7, N, 20, 1]Output: 19Explanation: The longest root-to-leaf path is 10 - > 5 - > 3 - > 1 with a sum of 10 + 5 + 3 + 1 = 19.
```

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(n)

### Accepted Solutions (1)

#### Solution 1 (C++)

- **Submitted:** 2026-12-29 13:44:05
- **Status:** Correct
- **Marks:** 4

```cpp
/* Binary Tree Node Structure
class Node {
  public:
    int data;
    Node *left;
    Node *right;
    Node(int x) {
        data = x;
        left = nullptr;
        right = nullptr;
    }
}; */

class Solution {
  public:
    void solve(Node* root, int len,int &maxlen,int sum, int &maxsum){
        if(root == NULL){
            if(len>maxlen){
                maxlen=len;
                maxsum=sum;
            }
            else if(len == maxlen){
                maxsum = max(sum,maxsum);
            }
            return;
        }
        sum = sum +root->data;
        solve(root->left,len+1,maxlen,sum,maxsum);
        solve(root->right,len+1,maxlen,sum,maxsum);
        
        
        
    }
    int sumOfLongRootToLeafPath(Node *root) {
        // code here
        int len=0;
        int maxlen =0;
        int sum =0;
        int maxsum =0;
        
        solve(root,len,maxlen,sum,maxsum);
        return maxsum;
    }
};
```

*Generated on: 12/29/2026, 1:44:27 PM*