## 01. Stock Buy and Sell – Max one Transaction Allowed

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/buy-stock-2/1?source=gfg-160-problems)

### Problem Description

**Task:** Given an array prices[] of non-negative integers, representing the prices of the stocks on different days. The task is to find the maximum profit possible by buying and selling the stocks on different days when at most one transaction is allowed. Here one transaction means 1 buy + 1 Sell. If it is not possible to make a profit then return 0.Note: Stock must be bought before being sold.Examples:Input: prices[] = [7, 10, 1, 3, 6, 9, 2]Output: 8Explanation: You can buy the stock on day 2 at price = 1 and sell it on day 5 at price = 9. Hence, the profit is 8.Input: prices[] = [7, 6, 4, 3, 1]Output: 0 Explanation: Here the prices are in decreasing order, hence if we buy any day then we cannot sell it at a greater price. Hence, the answer is 0.Input: prices[] = [1, 3, 6, 9, 11]Output: 10 Explanation: Since the array is sorted in increasing order, we can make maximum profit by buying at price[0] and selling at price[n-1].

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (C++)

- **Submitted:** 2026-12-17 18:58:01
- **Status:** Correct
- **Marks:** 2

```cpp
class Solution {
  public:
    int maxProfit(vector<int> &prices) {
        // code here
        int mini=prices[0];
        int profit=0;
        for(int i=1;i<prices.size();i++){
            int curr = prices[i] -mini;
            profit = max(curr,profit);
            mini=min(mini,prices[i]);
        }
        return profit;
    }
};
```

*Generated on: 12/17/2026, 6:58:13 PM*