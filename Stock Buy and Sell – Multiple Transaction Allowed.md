## 01. Stock Buy and Sell – Multiple Transaction Allowed

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/stock-buy-and-sell2615/1?source=gfg-160-problems)

### Problem Description

**Task:** Given an integer array prices[], where prices[i] is the price of a given stock on the ith day. Each day you may decide to either buy or sell the stock at price[i], you can even buy and sell the stock on the same day, return the maximum profit that you can get.Note: A stock can only be sold if it has been bought previously and multiple stocks cannot be held on any given day.Examples:Input: prices[] = [100, 180, 260, 310, 40, 535, 695]Output: 865Explanation: Buy the stock on day 0 and sell it on day 3 = > 310 – 100 = 210. Buy the stock on day 4 and sell it on day 6 = > 695 – 40 = 655. Maximum Profit = 210 + 655 = 865.Input: prices[] = [4, 2, 2, 2, 4]Output: 2Explanation: Buy the stock on day 3 and sell it on day 4 = > 4 – 2 = 2. Maximum Profit = 2.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (C++)

- **Submitted:** 2026-12-17 18:40:31
- **Status:** Correct
- **Marks:** 4

```cpp
class Solution {
  public:
    int maxProfit(vector<int> &prices) {
        // code here
       int profit=0;
       int n=prices.size();
       for(int i=1;i<n;i++){
        if(prices[i]>prices[i-1]){
            int pro=prices[i]-prices[i-1];
            profit=profit+pro;
        }
       }
       return profit;
    }
};
```

*Generated on: 12/17/2026, 6:40:42 PM*