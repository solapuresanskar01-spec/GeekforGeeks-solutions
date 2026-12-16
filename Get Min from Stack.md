## 01. Get Min from Stack

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/get-minimum-element-from-stack/1)

### Problem Description

**Task:** Implement a class SpecialStack that supports following operations:push(x) – Insert an integer x into the stack.pop() – Remove the top element from the stack.peek() – Return the top element from the stack. If the stack is empty, return -1.getMin() – Retrieve the minimum element from the stack in O(1) time. If the stack is empty, return -1.isEmpty() – Return true if stack is empty, else falseThere will be a sequence of queries queries[][]. The queries are represented in numeric form:1 x : Call push(x)2: Call pop()3: Call peek()4: Call getMin()5: Call isEmpty()The driver code will process the queries, call the corresponding functions, and print the outputs of peek(), getMin(), isEmpty() operations.You only need to implement the above five functions.Examples:Input: queries[][] = [[1, 2], [1, 3], [3], [2], [4], [1, 1], [4]]

#### Examples

##### Example 1

- **Output:**
```text
[-1, -1, true, 7] peek(): Stack is empty, returns -1 getMin(): Stack is empty, returns -1 isEmpty(): true push(7): Stack is [7] getMin(): Minimum element is 7
```

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(1)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (C++)

- **Submitted:** 2026-12-16 12:42:18
- **Status:** Correct
- **Marks:** 4

```cpp
class SpecialStack {
    
  public:
        stack<int> s;
        int mini;
    
    void push(int x) {
        // Add an element to the top of Stack
        if(s.empty()){
            s.push(x);
            mini=x;
        }
        else {
            if(x<mini){
                int val=2*x-mini;
                s.push(val);
                mini=x;
            }
            else{
                s.push(x);
            }
        }
    }

    int pop() {
        if(s.empty()){
            return -1;
        }
        int curr=s.top();
        s.pop();
        if(curr>=mini){
            return curr;
        }
        else{
            int premin = mini;
            mini = 2*mini - curr;
            return premin;
        }
        // Remove the top element from the Stack
    }

    int peek() {
        // Returns top element of the Stack
        if(s.empty()){
            return -1;
        }
        int curr=s.top();
        if(curr<mini){
            return mini;
        }
        else{
            return curr;
        }
    }

    bool isEmpty() {
        // Check if stack is empty
        return s.empty();
    }

    int getMin() {
        // Finds minimum element of Stack
        if(s.empty()){return -1;}
        
        
        return mini;
    }
};
```

*Generated on: 12/16/2026, 12:42:30 PM*