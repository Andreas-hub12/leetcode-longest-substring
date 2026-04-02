# Longest Substring Without Repeating Characters

Difficulty: Medium

## Problem Description

Given a string `s`, find the length of the longest substring without duplicate characters.

### Example 1
Input: s = "abcabcbb"  
Output: 3  
Explanation: The answer is "abc", with the length of 3.

### Example 2
Input: s = "bbbbb"  
Output: 1  
Explanation: The answer is "b", with the length of 1.

### Example 3
Input: s = "pwwkew"  
Output: 3  
Explanation: The answer is "wke", with the length of 3.

Note that the answer must be a substring, not a subsequence.

## Constraints
- 0 <= s.length <= 5 * 10^4
- s consists of English letters, digits, symbols and spaces.

## Approach

The solution uses the **Sliding Window technique** with a hash set to track characters currently in the substring.

Steps:
1. Use two pointers (`left` and `right`) to represent the window.
2. Expand the window by moving `right`.
3. If a duplicate character appears, move `left` forward while removing characters from the set.
4. Track the maximum window size.

Time Complexity: **O(n)**  
Space Complexity: **O(n)**