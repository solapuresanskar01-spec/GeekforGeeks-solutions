## 01. Stream First Non-Repeating

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/first-non-repeating-character-in-a-stream1216/1)

### Problem Description

**Task:** Given a string s consisting of only lowercase alphabets, for each index i in the string (0 ≤ i < n), find the first non-repeating character in the prefix s[0..i]. If no such character exists, use '#'.Examples:Input: s = "aabc"

#### Examples

##### Example 1

- **Output:**
```text
a#bb
```
- **Explanation:** At i = 0 ("a"): First non-repeating character is 'a'.At i = 1 ("aa"): No non-repeating character, so '#'.At i = 2 ("aab"): First non-repeating character is 'b'.At i = 3 ("aabc"): Non-repeating characters are 'b' and 'c'; 'b' appeared first, so 'b'. Input: s = "bb" Output: "b#" Explanation: At i = 0 ("b"): First non-repeating character is 'b'.At i = 1 ("bb"): No non-repeating character, so '#'.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (C++)

- **Submitted:** 2026-12-19 12:25:11
- **Status:** Correct
- **Marks:** 4

```cpp
class Solution {
  public:
    string firstNonRepeating(string &s) {
        // code here
        unordered_map<char, int> count;
        queue<int> q;
        string ans = "";
        for(int i=0;i<s.length();i++){
            char ch = s[i];
            count[ch]++;
            q.push(ch);
            while(!q.empty()){
                if(count[q.front()]>1){
                    q.pop();
                }
                else{
                    ans.push_back(q.front());
                    break;
                }
            }
            if(q.empty()){
                ans.push_back('#');
            }
        }
        return ans;
    }
};
```

*Generated on: 12/19/2026, 12:25:28 PM*