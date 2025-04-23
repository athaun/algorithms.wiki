# LeetCode Easy Problems - Rust Implementation Guide

A comprehensive collection of LeetCode easy problems with their Rust implementations. Each problem includes the problem statement, constraints, examples, and optimized Rust solution with explanations.

## Table of Contents
1. [Two Sum](#1-two-sum)
2. [Merge Sorted Array](#88-merge-sorted-array)
3. [Best Time to Buy and Sell Stock](#121-best-time-to-buy-and-sell-stock)
4. [Palindrome Number](#9-palindrome-number)
5. [Merge Strings Alternately](#1768-merge-strings-alternately)
6. [Valid Parentheses](#20-valid-parentheses)
7. [Longest Common Prefix](#14-longest-common-prefix)
8. [Roman to Integer](#13-roman-to-integer)
9. [Find Common Characters](#1002-find-common-characters)
10. [Climbing Stairs](#70-climbing-stairs)
11. [Sort Array by Increasing Frequency](#1636-sort-array-by-increasing-frequency)

## 1. Two Sum

**Problem**: Given an array of integers `nums` and an integer `target`, return indices of the two numbers such that they add up to `target`.

**Constraints**:
- 2 ≤ nums.length ≤ 10^4
- -10^9 ≤ nums[i] ≤ 10^9
- -10^9 ≤ target ≤ 10^9
- Only one valid answer exists

**Examples**:
```
Input: nums = [2,7,11,15], target = 9
Output: [0,1]
```

**Solution**:
```rust
pub fn two_sum(nums: Vec<i32>, target: i32) -> Vec<i32> {
        use std::collections::HashMap;
        let mut seen = HashMap::new();
        
        for (i, &num) in nums.iter().enumerate() {
            let complement = target - num;

            if seen.contains_key(&complement) {
                return vec![seen[&complement] as i32, i as i32];
            }
            seen.insert(num, i);
        }
        return vec![];
    }
```

**Complexity**: 
- Time: O(n)
- Space: O(n)

## 88. Merge Sorted Array

**Problem**: Merge two sorted arrays `nums1` and `nums2` into a single sorted array stored in `nums1`.

**Constraints**:
- nums1.length == m + n
- nums2.length == n
- 0 ≤ m, n ≤ 200
- 1 ≤ m + n ≤ 200
- -10^9 ≤ nums1[i], nums2[j] ≤ 10^9

**Examples**:
```
Input: nums1 = [1,2,3,0,0,0], m = 3, nums2 = [2,5,6], n = 3
Output: [1,2,2,3,5,6]
```

**Solution**:
```rust
pub fn merge(nums1: &mut Vec<i32>, m: i32, nums2: &mut Vec<i32>, n: i32) {
    let (mut m, mut n) = (m as usize, n as usize);
    let mut i = m + n;

    while n > 0 {
        i -= 1;
        if m > 0 && nums1[m-1] > nums2[n-1] {
            m -= 1;
            nums1[i] = nums1[m];
        } else {
            n -= 1;
            nums1[i] = nums2[n];
        }
    }
}
```

**Complexity**:
- Time: O(m+n)
- Space: O(1)

## 121. Best Time to Buy and Sell Stock

**Problem**: Given an array `prices`, find the maximum profit by buying on one day and selling on a different day in the future.

**Constraints**:
- 1 ≤ prices.length ≤ 10^5
- 0 ≤ prices[i] ≤ 10^4

**Examples**:
```
Input: prices = [7,1,5,3,6,4]
Output: 5
```

**Solution**:
```rust
pub fn max_profit(prices: Vec<i32>) -> i32 {
        use std::cmp;
        
        let mut curr_min = i32::MAX;
        let mut curr_max_profit = 0;

        for i in prices {
            curr_min = cmp::min(curr_min, i);
            curr_max_profit = cmp::max(curr_max_profit, i - curr_min);
        }

        return curr_max_profit;
    }
```

**Complexity**:
- Time: O(n)
- Space: O(1)

## 9. Palindrome Number

**Problem**: Given an integer `x`, return `true` if `x` is a palindrome.

**Constraints**:
- -2^31 ≤ x ≤ 2^31 - 1

**Examples**:
```
Input: x = 121
Output: true
```

**Solution**:
```rust
pub fn is_palindrome(x: i32) -> bool {
        if x == 0 {
            return true;
        }
        if x < 0 || (x % 10 == 0) {
            return false;
        }

        let mut x = x;
        let mut rev_x = 0;

        while x > rev_x {
            let last_digit = x % 10;
            rev_x *= 10;
            rev_x += last_digit;
            x /= 10;
        }

        return rev_x == x || rev_x / 10 == x;
    }
```

**Complexity**:
- Time: O(log x)
- Space: O(1)

## 1768. Merge Strings Alternately

**Problem**: Merge two strings by adding letters in alternating order, starting with `word1`.

**Constraints**:
- 1 ≤ word1.length, word2.length ≤ 100
- word1 and word2 consist of lowercase English letters

**Examples**:
```
Input: word1 = "abc", word2 = "pqr"
Output: "apbqcr"
```

**Solution**:
```rust
pub fn merge_alternately(word1: String, word2: String) -> String {
    let mut result = String::new();
    let chars1: Vec<char> = word1.chars().collect();
    let chars2: Vec<char> = word2.chars().collect();
    
    let mut i = 0;
    let mut j = 0;

    while i < chars1.len() || j < chars2.len() {
        if i < chars1.len() {
            result.push(chars1[i]);
            i += 1;
        }
        if j < chars2.len() {
            result.push(chars2[j]);
            j += 1;
        }
    }

    result
}
```
or, fancy rust:
```rust
pub fn merge_alternately(word1: String, word2: String) -> String {
    let mut result = String::with_capacity(word1.len() + word2.len());
    let (mut iter1, mut iter2) = (word1.chars(), word2.chars());
    
    loop {
        match (iter1.next(), iter2.next()) {
            (Some(c1), Some(c2)) => {
                result.push(c1);
                result.push(c2);
            }
            (Some(c1), None) => {
                result.push(c1);
                result.extend(iter1);
                break;
            }
            (None, Some(c2)) => {
                result.push(c2);
                result.extend(iter2);
                break;
            }
            (None, None) => break,
        }
    }
    result
}
```

**Complexity**:
- Time: O(n+m)
- Space: O(n+m)

## 20. Valid Parentheses

**Problem**: Determine if a string containing only parentheses characters is valid.

**Constraints**:
- 1 ≤ s.length ≤ 104
- s consists of parentheses only '()[]{}'

**Examples**:
```
Input: s = "()[]{}"
Output: true
```

**Solution**:
```rust
pub fn is_valid(s: String) -> bool {
    let mut stack = Vec::new();
    
    for c in s.chars() {
        match c {
            '(' | '{' | '[' => stack.push(c),
            ')' => if stack.pop() != Some('(') { return false; }
            '}' => if stack.pop() != Some('{') { return false; }
            ']' => if stack.pop() != Some('[') { return false; }
            _ => return false,
        }
    }
    
    stack.is_empty()
}
```

**Complexity**:
- Time: O(n)
- Space: O(n)

## 14. Longest Common Prefix

**Problem**: Find the longest common prefix string amongst an array of strings.

**Constraints**:
- 1 ≤ strs.length ≤ 200
- 0 ≤ strs[i].length ≤ 200
- strs[i] consists of lowercase English letters

**Examples**:
```
Input: strs = ["flower","flow","flight"]
Output: "fl"
```

**Solution**:
```rust
pub fn longest_common_prefix(strs: Vec<String>) -> String {
    if strs.is_empty() {
        return String::new();
    }

    let mut prefix = strs[0].clone();

    for s in &strs[1..] {
        while !s.starts_with(&prefix) {
            prefix.pop(); 
        }
    }

    return prefix;
}
```

**Complexity**:
- Time: O(S) where S is sum of all characters
- Space: O(1)

## 13. Roman to Integer

**Problem**: Convert a roman numeral to an integer.

**Constraints**:
- 1 ≤ s.length ≤ 15
- s contains only characters ('I', 'V', 'X', 'L', 'C', 'D', 'M')
- Guaranteed to be a valid roman numeral in range [1, 3999]

**Examples**:
```
Input: s = "MCMXCIV"
Output: 1994
```

**Solution**:
```rust
pub fn roman_to_int(s: String) -> i32 {
    let mut result = 0;
    let mut prev_value = 0;
    
    for c in s.chars().rev() {
        let current_value = match c {
            'I' => 1,
            'V' => 5,
            'X' => 10,
            'L' => 50,
            'C' => 100,
            'D' => 500,
            'M' => 1000,
            _ => 0,
        };
        
        if current_value >= prev_value {
            result += current_value;
        } else {
            result -= current_value;
        }
        prev_value = current_value;
    }
    
    result
}
```

**Complexity**:
- Time: O(n)
- Space: O(1)

## 1002. Find Common Characters

**Problem**: Find all characters that appear in all strings within the array (including duplicates).

**Constraints**:
- 1 ≤ words.length ≤ 100
- 1 ≤ words[i].length ≤ 100
- words[i] consists of lowercase English letters

**Examples**:
```
Input: words = ["bella","label","roller"]
Output: ["e","l","l"]
```

**Solution**:
```rust
pub fn common_chars(words: Vec<String>) -> Vec<String> {
    let mut common_count = [std::i32::MAX; 26];
    
    for word in words {
        let mut current_count = [0; 26];
        for c in word.bytes() {
            current_count[(c - b'a') as usize] += 1;
        }
        
        for i in 0..26 {
            common_count[i] = common_count[i].min(current_count[i]);
        }
    }
    
    let mut result = Vec::new();
    for (i, &count) in common_count.iter().enumerate() {
        for _ in 0..count {
            result.push(((i as u8 + b'a') as char).to_string());
        }
    }
    
    result
}
```

**Complexity**:
- Time: O(n*k) where n is number of words and k is average length
- Space: O(1)

## 70. Climbing Stairs

**Problem**: Count the number of distinct ways to climb n stairs, taking either 1 or 2 steps at a time.

**Constraints**:
- 1 ≤ n ≤ 45

**Examples**:
```
Input: n = 3
Output: 3
```

**Solution**:
```rust
pub fn climb_stairs(n: i32) -> i32 {
    if n <= 2 {
        return n;
    }
    
    let mut prev = 1;
    let mut curr = 2;
    
    for _ in 3..=n {
        let next = prev + curr;
        prev = curr;
        curr = next;
    }
    
    curr
}
```

**Complexity**:
- Time: O(n)
- Space: O(1)

## 1636. Sort Array by Increasing Frequency

**Problem**: Sort array by increasing frequency of elements. If frequencies are equal, sort by decreasing value.

**Constraints**:
- 1 ≤ nums.length ≤ 100
- -100 ≤ nums[i] ≤ 100

**Examples**:
```
Input: nums = [1,1,2,2,2,3]
Output: [3,1,1,2,2,2]
```

**Solution**:
```rust
pub fn frequency_sort(nums: Vec<i32>) -> Vec<i32> {
    use std::collections::HashMap;
    
    let mut freq_map = HashMap::new();
    for &num in &nums {
        *freq_map.entry(num).or_insert(0) += 1;
    }
    
    let mut nums = nums;
    nums.sort_unstable_by(|a, b| {
        let freq_a = freq_map.get(a).unwrap();
        let freq_b = freq_map.get(b).unwrap();
        freq_a.cmp(freq_b).then(b.cmp(a))
    });
    
    nums
}
```

**Complexity**:
- Time: O(n log n)
- Space: O(n)