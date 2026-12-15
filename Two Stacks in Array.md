## 01. Two Stacks in Array

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/implement-two-stacks-in-an-array/1)

### Problem Description

**Task:** Given an array of a fixed size. Efficiently implement two stacks in this single array.The following operations must be supported:(i) twoStacks : Initialize the data structures and variables to be used to implement 2 stacks in one array.(ii) push1(x) : pushes element into the first stack.(iii) push2(x) : pushes element into the second stack.(iv) pop1() : pops an element from the first stack and returns the popped element. If the first stack is empty, it should return -1.(v) pop2() : pops an element from the second stack and returns the popped element. If the second stack is empty, it should return -1.Examples:Input: push1(2), push1(3), push2(4), pop1(), pop2() and pop2()

#### Examples

##### Example 1

- **Output:**
```text
[-1, -1, -1] push1(2): the stack1 will be [2] push1(3): the stack1 will be [2,3] push1(4): the stack1 will be [2,3,4] pop2(): the stack2 is empty hence returned -1.pop2(): the stack2 is empty hence returned -1.pop2(): the stack2 is empty hence returned -1.Constraints:1 ≤ number of queries ≤ 10⁴¹ ≤ number of elements in the stack ≤ 100The sum of the count of elements in both the stacks < size of the given array
```

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (C++)

- **Submitted:** 2026-12-15 16:38:04
- **Status:** Correct
- **Marks:** 4

```cpp
class twoStacks {
    int* arr;
    int size = 100;
    int top1, top2;

  public:
    twoStacks() {
        // Initialize the top pointers of both stacksthis
        int size=100;
        top1=-1;
        top2=size;
        arr=new int[size];
    }

    void push1(int x) {
        // Insert the given element at the top of the first stack
        if(top2-top1>1){
            top1++;
            arr[top1]=x;        
        }
    }

    void push2(int x) {
        // Insert the given element at the top of the second stack
         if(top2-top1>1){
            top2--;
            arr[top2]=x;
        }
    }

    int pop1() {
        // Remove and return the top element of the first stack
        // Return -1 if the stack is empty
        if(top1>=0){
            int ans=arr[top1];
            top1--;
            return ans;
        }
        return -1;
    }
    
    int pop2() {
        // Remove and return the top element of the second stack
        // Return -1 if the stack is empty
        // Return -1 if the stack is empty
        if(top2<size){
            int ans=arr[top2];
            top2++;
            return ans;
        }
        return -1;
    }
};
```

*Generated on: 12/15/2026, 4:38:16 PM*