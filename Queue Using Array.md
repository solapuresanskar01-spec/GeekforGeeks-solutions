## 01. Queue Using Array

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/implement-queue-using-array/1)

### Problem Description

**Task:** Implement a Queue using an Array, where the size of the array, n is given. The Queue must support the following operations:(i) enqueue(x): Insert an element x at the rear of the queue.(ii) dequeue(): Remove the element from the front of the queue.(iii) getFront(): Return front element if not empty, else -1.(iv) getRear(): Return rear element if not empty, else -1.(v) isEmpty(): Return true if the queue is empty else return false.(vi) isFull(): Return true if the queue is full else return false.There will be a sequence of queries queries[][]. The queries are represented in numeric form:1 x : Call enqueue(x)2: Call dequeue()3: Call getFront()4: Call getRear()5: Call isEmpty()6: Call isFull()You just have to implement the functions enqueue, dequeue, getFront, getRear, isEmpty and isFull and the driver code will handle the output.Examples:Input: n = 3, queries[][] = [[1, 5], [1, 3], [1, 4], [3], [2], [5], [4]]

#### Examples

##### Example 1

- **Output:**
```text
[-1, true]
```
- **Explanation:** Queries on queue are as follows:getRear(): As the queue is empty return -1.enqueue(3): Insert 3 at the rear of the queue.enqueue(7): Insert 7 at the rear of the queue.isFull(): Return true as the queue is full i.e containing 2 elements.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (C++)

- **Submitted:** 2026-12-17 13:28:59
- **Status:** Correct
- **Marks:** 1

```cpp
class myQueue {
    int*arr;
    int front;
    int rare;
    int size;
    int count;
  public:
    myQueue(int n) {
        // Define Data Structures
        size=n;
        arr=new int[size];
        front =0;
        rare=0;
        count=0;
    }

    bool isEmpty() {
        // check if the queue is empty
        return count == 0;
    }

    bool isFull() {
        // check if the queue is full
        return count == size;
    }

    void enqueue(int x) {
        // Adds an element x at the rear of the queue.
        if(rare == size){return;}
        else{
            arr[rare]=x;
            rare++;
            count++;
        }
        
    }

    int dequeue() {
        // Removes the front element of the queue.
        int ans=0;
        if(front==rare){return -1;}
        else{
            ans=arr[front];
            arr[front]=-1;
            front++;
            if(front==rare){
                front =0;
                rare=0;
            }
            count--;
            return ans;
        }
    }

    int getFront() {
        // Returns the front element of the queue.
        if(rare==front){return -1;}
        else{
            return arr[front];
        }
    }

    int getRear() {
        // Return the last element of queue
        if(rare == front){return -1;}
        else{
            return arr[rare-1];
        }
    }
};
```

*Generated on: 12/17/2026, 1:29:12 PM*