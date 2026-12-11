## 01. Parenthesis Checker

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/parenthesis-checker2744/1)

### Problem Description

**Task:** Given a string s, composed of different combinations of '(' , ')', '{', '}', '[', ']'. Determine whether the Expression is balanced or not.An expression is balanced if:Each opening bracket has a corresponding closing bracket of the same type.Opening brackets must be closed in the correct order.Examples :Input: s = "[{()}]"

#### Examples

##### Example 1

- **Output:**
```text
true
```
- **Explanation:** All the brackets are well-formed.Input: s = "([]"Output: falseExplanation: The expression is not balanced as there is a missing ')' at the end.Input: s = "([{]})"Output: falseExplanation: The expression is not balanced as there is a closing ']' before the closing '}'.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(n)

### Accepted Solutions (1)

#### Solution 1 (C++)

- **Submitted:** 2026-12-11 21:46:26
- **Status:** Correct
- **Marks:** 2

```cpp
class Solution {
  public:
    bool isBalanced(string& s) {
        // code here
        stack<char> ss;
        for(int i=0;i<s.length();i++){
            if(s[i]=='(' || s[i]=='{' || s[i]=='['){
                ss.push(s[i]);
            }
            else{
                if(!ss.empty()){
                    if(
                        (s[i]==')' && ss.top()=='(') ||
                        (s[i]=='}' && ss.top()=='{') ||
                        (s[i]==']' && ss.top()=='[')
                        ){
                            ss.pop();
                        }
                        else{
                            return false;
                        }
                }
                else{
                    return false;
                }
            }
        }
        
        if(ss.empty()){
            return true;
        }
        else{
            return false;
        }
    }
};
```

*Generated on: 12/11/2026, 9:53:29 PM*