## 01. Reverse First K of Queue

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/reverse-first-k-elements-of-queue/1)

### Problem Description

**Task:** Given an integer k and a queue of integers, we need to reverse the order of the first k elements of the queue, leaving the other elements in the same relative order.Only following standard operations are allowed on queue.enqueue(x) : Add an item x to rear of queuedequeue() : Remove an item from front of queuesize() : Returns number of elements in queue.front() : Finds front item.Note: The above operations represent the general processings. In-built functions of the respective languages can be used to solve the problem.If the size of queue is smaller than the given k , then return the original queue.Examples:Input: q = [1, 2, 3, 4, 5], k = 3Output: [3, 2, 1, 4, 5]Explanation: After reversing the first 3 elements from the given queue the resultant queue will be [3, 2, 1, 4, 5]Input: q = [4, 3, 2, 1], k = 4Output: [1, 2, 3, 4] Explanation: After reversing the first 4 elements from the given queue the resultant queue will be [1, 2, 3, 4]

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(n)

### Accepted Solutions (1)

#### Solution 1 (C++)

- **Submitted:** 2026-12-19 01:07:42
- **Status:** Correct
- **Marks:** 2

```cpp
class Solution {
  public:
    queue<int> reverseFirstK(queue<int> q, int k) {
        // code here
        if (k <= 0 || k > q.size()) return q;
        stack<int> s;
        for(int i=0;i<k;i++){
            s.push(q.front());
            q.pop();
        }
        while(!s.empty()){
            q.push(s.top());
            s.pop();
        }
        int t = q.size() - k;
        while(t--){
            int val = q.front();
            q.pop();
            q.push(val);
        }
        return q;
    }
};
```

*Generated on: 12/19/2026, 1:07:54 AM*