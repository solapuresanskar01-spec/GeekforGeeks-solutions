## 01. Reverse a Stack

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/reverse-a-stack/1)

### Problem Description

**Task:** Given a stack st[], reverse the order of its elements. The input array represents the stack from bottom to top, where the last element is the top. Print the reversed stack from bottom to top.Examples:Input: st[] = [1, 2, 3, 4]Output: [4, 3, 2, 1]Explanation: After reversing, the old top is at the bottom and the old bottom is the new top.Input: st[] = [3, 2, 1]Output: [1, 2, 3]Explanation: After reversing, the old top is at the bottom and the old bottom is the new top.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(n)

### Accepted Solutions (1)

#### Solution 1 (C++)

- **Submitted:** 2026-12-12 15:51:21
- **Status:** Correct
- **Marks:** 4

```cpp
class Solution {
  public:
    void insertatbtm(stack<int> &st,int num){
        if(st.empty()){
            st.push(num);
            return;
        }
        int x=st.top();
        st.pop();
        insertatbtm(st,num);
        st.push(x);
    }
    void reverseStack(stack<int> &st) {
        // code he
        if(st.empty()) {return;}
        int num =st.top();
        st.pop();
        
        reverseStack(st);
        
        insertatbtm(st,num);
        
    }
};
```

*Generated on: 12/12/2026, 3:51:41 PM*