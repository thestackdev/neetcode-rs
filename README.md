All 250 problems from the NeetCode 250 list, organized by category. Each entry includes an original paraphrased problem description, worked examples, typical constraints, and an approach hint — written to be usable without an internet connection, and independently fact-checked. Difficulty labels are intentionally omitted.

## Table of Contents

- Arrays & Hashing (22)
- Two Pointers (13)
- Sliding Window (9)
- Stack (15)
- Binary Search (14)
- Linked List (14)
- Trees (23)
- Tries (4)
- Heap / Priority Queue (12)
- Backtracking (16)
- Graphs (21)
- Advanced Graphs (10)
- 1-D Dynamic Programming (17)
- 2-D Dynamic Programming (16)
- Greedy (14)
- Intervals (7)
- Math & Geometry (13)
- Bit Manipulation (10)

**Total: 250 problems**

---

## Arrays & Hashing (22)

### 1. Concatenation of Array

**Problem:** Given an integer array `nums` of length `n`, build and return a new array `ans` of length `2n`, where `ans` consists of `nums` followed by `nums` again (i.e., the array repeated twice back to back).

**Example 1:**

```
Input: nums = [1,2,1]
Output: [1,2,1,1,2,1]
Explanation: The array is appended to itself once.
```

**Example 2:**

```
Input: nums = [5,7]
Output: [5,7,5,7]
```

**Constraints:**

- `1 <= n <= 1000` where `n == nums.length`
- `1 <= nums[i] <= 1000`

**Approach hint:** Simple simulation — allocate an output array of size `2n` and copy `nums` into both halves, or just concatenate the list with itself.

Solution:
```rust
fn main() {
    let nums = [1, 2, 1];
    let mut result = vec![0; nums.len() * 2];

    for (i, num) in nums.iter().enumerate() {
        result[i] = *num;
        result[i + nums.len()] = *num;
    }

    println!("{:?}", result);
}
```

---

### 2. Group Anagrams

**Problem:** Given an array of strings `strs`, group the strings that are anagrams of one another into sublists. Return the list of groups in any order; the order of strings within each group also does not matter.

**Example 1:**

```
Input: strs = ["eat","tea","tan","ate","nat","bat"]
Output: [["eat","tea","ate"],["tan","nat"],["bat"]]
```

**Example 2:**

```
Input: strs = ["","b"]
Output: [[""],["b"]]
```

**Constraints:**

- `1 <= strs.length <= 10^4`
- `0 <= strs[i].length <= 100`
- strings consist of lowercase English letters

**Approach hint:** Use a hashmap keyed by a canonical form of each word — either the sorted characters of the word, or a fixed-size 26-count tuple of letter frequencies — and append each original string to the bucket for its key.

```
"eat" -> sorted "aet" ─┐
"tea" -> sorted "aet" ─┼──> bucket["aet"] = ["eat","tea","ate"]
"ate" -> sorted "aet" ─┘
```

Solution
```rust
use std::collections::HashMap;

fn main() {
    let strs = ["eat", "tea", "tan", "ate", "nat", "bat"];
    let mut ascii_bitmap = vec![[0; 26]; strs.len()];
    let mut map: HashMap<[u32; 26], Vec<&str>> = HashMap::new();

    for (i, str) in strs.iter().enumerate() {
        for ch in str.chars() {
            ascii_bitmap[i][(ch as u32 - 97) as usize] += 1;
        }

        map.entry(ascii_bitmap[i]).or_default().push(str);
    }

    println!("{:?}", map.values());
}
```

---

### 3. Contains Duplicate

**Problem:** Given an integer array `nums`, determine whether any value appears at least twice in the array. Return `true` if a duplicate exists, and `false` if every element is distinct.

**Example 1:**

```
Input: nums = [1,2,3,1]
Output: true
Explanation: 1 appears twice.
```

**Example 2:**

```
Input: nums = [4,5,6,7]
Output: false
```

**Constraints:**

- `1 <= nums.length <= 10^5`
- `-10^9 <= nums[i] <= 10^9`

**Approach hint:** Insert elements into a hash set one at a time; if an element is already present, return true immediately.

Solution:
```rust
use std::collections::HashSet;

fn main() {
    let nums = [1, 2, 3, 1];
    let mut found = false;
    let mut hashset = HashSet::new();
    for num in nums {
        if hashset.contains(&num) {
            found = true;
        }
        hashset.insert(num);
    }

    println!("Found {found}");
}
```

---

### 4. Sort an Array

**Problem:** Given an integer array `nums`, sort the array in ascending order and return it. The point of the exercise is to implement a sorting algorithm yourself (e.g., merge sort, quick sort, or heap sort) rather than call a built-in sort.

**Example 1:**

```
Input: nums = [5,2,3,1]
Output: [1,2,3,5]
```

**Example 2:**

```
Input: nums = [5,1,1,2,0,0]
Output: [0,0,1,1,2,5]
```

**Constraints:**

- `1 <= nums.length <= 5 * 10^4`
- `-5 * 10^4 <= nums[i] <= 5 * 10^4`

**Approach hint:** Implement merge sort (divide into halves, sort recursively, merge two sorted halves in linear time) for a guaranteed O(n log n), or quicksort with random pivot selection.

Solution:
```rust
fn main() {
    // let mut nums = vec![5, 2, 3, 1];
    let mut nums = vec![5, 1, 1, 2, 0, 0];
    let n = nums.len();
    println!("{:?}", nums);
    sort(&mut nums, 0, n);
    println!("{:?}", nums);
}

fn sort(nums: &mut Vec<i32>, start: usize, end: usize) {
    if start >= end {
        return;
    }

    let pivot_index = end - 1;
    let mut ptr1 = start;
    for num in &nums[start..end] {
        if num < &nums[pivot_index] {
            ptr1 += 1;
        }
    }

    nums.swap(pivot_index, ptr1);

    sort(nums, start, ptr1);
    sort(nums, ptr1 + 1, end);
}
```

---

### 5. Valid Anagram

**Problem:** Given two strings `s` and `t`, determine if `t` is an anagram of `s`, meaning `t` uses exactly the same letters as `s` with the same frequency (just possibly reordered).

**Example 1:**

```
Input: s = "anagram", t = "nagaram"
Output: true
```

**Example 2:**

```
Input: s = "rat", t = "car"
Output: false
```

**Constraints:**

- `1 <= s.length, t.length <= 5 * 10^4`
- lowercase English letters only

**Approach hint:** If lengths differ, immediately return false; otherwise count character frequencies of both strings with a fixed-size array or hashmap and compare, or sort both strings and check equality.

Solution:
```rust
use std::collections::HashMap;

fn solve(s: &str, t: &str) -> bool {
    let mut map: HashMap<char, i32> = HashMap::new();

    for ch in s.chars() {
        *map.entry(ch).or_insert(0) += 1;
    }

    for ch in t.chars() {
        *map.entry(ch).or_insert(0) -= 1;
    }

    map.retain(|_, &mut v| v != 0);

    map.is_empty()
}

fn main() {
    let s = "anagram";
    let t = "nagaram";
    solve(s, t);
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn anagrams_test1() {
        assert_eq!(solve("rat", "cat"), false);
    }

    #[test]
    fn anagrams_test2() {
        assert_eq!(solve("anagram", "nagaram"), true);
    }
}
```

---

### 6. Two Sum

**Problem:** Given an array of integers `nums` and an integer `target`, return the indices of the two numbers that add up to `target`. Assume exactly one valid pair exists, and you cannot use the same element twice.

**Example 1:**

```
Input: nums = [2,7,11,15], target = 9
Output: [0,1]
Explanation: nums[0] + nums[1] = 2 + 7 = 9
```

**Example 2:**

```
Input: nums = [3,2,4], target = 6
Output: [1,2]
```

**Constraints:**

- `2 <= nums.length <= 10^4`
- `-10^9 <= nums[i] <= 10^9`
- exactly one solution exists

**Approach hint:** One-pass hashmap — for each element, check whether `target - nums[i]` has already been seen, storing value-to-index pairs as you go.

solution:
```rust
use std::collections::HashMap;

fn solve(nums: Vec<i32>, target: i32) -> Vec<usize> {
    let mut map = HashMap::new();

    for (i, num) in nums.iter().enumerate() {
        let diff = target - num;
        if let Some(val) = map.get(&diff) {
            return vec![*val, i];
        }

        map.insert(num, i);
    }

    vec![]
}

fn main() {}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn test1() {
        assert_eq!(solve(vec![2, 7, 11, 15], 9), vec![0, 1])
    }

    #[test]
    fn test2() {
        assert_eq!(solve(vec![3, 2, 4], 6), vec![1, 2])
    }
}
```

---

### 7. Longest Common Prefix

**Problem:** Given an array of strings, find the longest string that is a prefix of every string in the array. If no common prefix exists among all strings, return an empty string.

**Example 1:**

```
Input: strs = ["flower","flow","flight"]
Output: "fl"
```

**Example 2:**

```
Input: strs = ["dog","racecar","car"]
Output: ""
Explanation: There is no common prefix among the input strings.
```

**Constraints:**

- `1 <= strs.length <= 200`
- `0 <= strs[i].length <= 200`

**Approach hint:** Treat the first string as a candidate prefix and shrink it character-by-character whenever it fails to match the start of another string; alternatively compare characters column-by-column across all strings simultaneously.

Solution:
```rust
fn solve(strs: Vec<&str>) -> &str {
    let candidate = strs[0];
    let mut i = 0;

    for str in &strs[1..] {
        if i < str.len() && candidate.chars().nth(i) == str.chars().nth(i) {
            i += 1;
        }
    }

    &candidate[..i]
}

fn main() {}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn test1() {
        assert_eq!(solve(vec!["flower", "flow", "flight"]), "fl");
    }

    #[test]
    fn test2() {
        assert_eq!(solve(vec!["dog", "racecar", "car"]), "");
    }
}
```

---

### 8. Remove Element

**Problem:** Given an integer array `nums` and a value `val`, remove all occurrences of `val` in-place so that the remaining elements (in any order) occupy the front of the array, and return the count `k` of elements that are not equal to `val`. The values beyond index `k` in the array do not matter.

**Example 1:**

```
Input: nums = [3,2,2,3], val = 3
Output: k = 2, nums = [2,2,_,_]
Explanation: The first 2 elements are 2, 2, matching the val-removed count.
```

**Example 2:**

```
Input: nums = [0,1,2,2,3,0,4,2], val = 2
Output: k = 5, nums = [0,1,4,0,3,_,_,_] (any order for the first 5)
```

**Constraints:**

- `0 <= nums.length <= 100`
- `0 <= nums[i] <= 50`
- `0 <= val <= 100`

**Approach hint:** Two-pointer overwrite — a write pointer tracks where the next "keep" element should go; scan with a read pointer and copy over any element not equal to `val`.

Solution:
```rust
fn solve(nums: &mut Vec<i32>, k: i32) {
    let mut left = 0;
    let mut right = nums.len() - 1;

    while left < right {
        if nums[left] == k {
            nums.swap(left, right);
        }

        if nums[left] != k {
            left += 1;
        }

        if nums[right] == k {
            right -= 1;
        }
    }
}

fn main() {
    let mut nums = vec![0, 1, 2, 2, 3, 0, 4, 2];
    print!("{:?}", nums);
    solve(&mut nums, 2);
    print!("{:?}", nums);
}

```

---

### 9. Majority Element

**Problem:** Given an array `nums` of size `n`, return the element that appears more than `n / 2` times. You may assume such a majority element always exists in the array.

**Example 1:**

```
Input: nums = [3,2,3]
Output: 3
```

**Example 2:**

```
Input: nums = [2,2,1,1,1,2,2]
Output: 2
```

**Constraints:**

- `1 <= n <= 5 * 10^4`
- a majority element is guaranteed to exist

**Approach hint:** Boyer-Moore voting algorithm — maintain a candidate and a counter; increment when you see the candidate, decrement otherwise, and swap candidates when the counter hits zero. Achieves O(n) time and O(1) space.

Solution:
```rust
fn solve(nums: Vec<i32>) -> i32 {
    let mut current_num = nums[0];
    let mut count = 1;

    for num in nums.iter().skip(1) {
        if num == &current_num {
            count += 1;
        } else {
            count -= 1;

            if count == 0 {
                current_num = *num;
                count = 1;
            }
        }
    }

    current_num
}

fn main() {}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn test1() {
        assert_eq!(solve(vec![3, 2, 3]), 3);
    }

    #[test]
    fn test2() {
        assert_eq!(solve(vec![2, 2, 1, 1, 1, 2, 2]), 2);
    }
}
```

---

### 10. Sort Colors

**Problem:** Given an array `nums` containing only the values 0, 1, and 2 (representing three colors, e.g. red, white, blue), sort the array in-place so that same-valued elements are grouped together in the order 0s, then 1s, then 2s, without using a library sort function.

**Example 1:**

```
Input: nums = [2,0,2,1,1,0]
Output: [0,0,1,1,2,2]
```

**Example 2:**

```
Input: nums = [2,0,1]
Output: [0,1,2]
```

**Constraints:**

- `1 <= nums.length <= 300`
- `nums[i]` is 0, 1, or 2

**Approach hint:** Dutch National Flag algorithm — three pointers (`low`, `mid`, `high`) partition the array into three regions in a single pass, swapping elements into place as `mid` scans through.

```
[ 0 0 0 | 1 1 1 | ? ? ? | 2 2 2 ]
        low    mid     high
```

Solution:
```rust
fn solve(nums: &mut Vec<i32>) {
    let mut counters = [0; 3];

    for i in 0..nums.len() {
        counters[nums[i] as usize] += 1;
    }

    let mut current_index = 0;

    for i in 0..counters.len() {
        for _ in 0..counters[i] {
            nums[current_index] = i as i32;
            current_index += 1;
        }
    }
}

fn main() {
    solve(&mut vec![2, 0, 2, 1, 1, 0]);
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn test1() {
        let mut nums = vec![2, 0, 2, 1, 1, 0];
        solve(&mut nums);
        assert_eq!(nums, vec![0, 0, 1, 1, 2, 2]);
    }

    #[test]
    fn test2() {
        let mut nums = vec![2, 0, 1];
        solve(&mut nums);
        assert_eq!(nums, vec![0, 1, 2]);
    }
}
```

---

### 11. Design HashSet

**Problem:** Design a set data structure without using any built-in hash set library. Implement `add(key)` to insert a value, `remove(key)` to delete a value if present, and `contains(key)` to check membership.

**Example 1:**

```
Input: 
  add(1); add(2); contains(1) -> true; contains(3) -> false;
  add(2); contains(2) -> true; remove(2); contains(2) -> false
Output: [true, false, true, false] (results of the query calls, in order)
```

**Example 2:**

```
Input: add(10); remove(20); contains(10)
Output: true
Explanation: Removing a key that isn't present is a no-op.
```

**Constraints:**

- `0 <= key <= 10^6`
- at most `10^4` calls total to add/remove/contains

**Approach hint:** Bucket array with chaining — allocate an array of buckets (e.g., linked lists) sized by `key % numBuckets`, and within each bucket do a linear scan for the exact key on add/remove/contains.

Solution:
```rust
use std::hash::{DefaultHasher, Hash, Hasher};

struct HashSetCustom {
    containers: Vec<Vec<i32>>,
    limit: u64,
    size: usize,
}

impl HashSetCustom {
    fn new() -> Self {
        HashSetCustom {
            containers: vec![Vec::new(); 64],
            limit: 64,
            size: 0,
        }
    }

    pub fn hashfn(num: i32) -> u64 {
        let mut default_hasher = DefaultHasher::new();
        num.hash(&mut default_hasher);
        default_hasher.finish()
    }

    pub fn add(&mut self, num: i32) {
        let hashed = HashSetCustom::hashfn(num);
        self.containers[(hashed % self.limit) as usize].push(num);
        self.size += 1;
    }

    pub fn contains(&mut self, num: i32) -> bool {
        let hashed = HashSetCustom::hashfn(num);
        self.containers[(hashed % self.limit) as usize].contains(&num)
    }
}

fn main() {
    let mut hashsetcustom = HashSetCustom::new();
    hashsetcustom.add(10);
    println!("{}", hashsetcustom.contains(10));
    println!("{}", hashsetcustom.contains(20));
    hashsetcustom.add(20);
    println!("{}", hashsetcustom.contains(20));
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn test1() {
        let mut hsc = HashSetCustom::new();
        hsc.add(100);

        assert!(hsc.contains(100));
        assert!(!hsc.contains(200));
        hsc.add(200);
        assert!(hsc.contains(200));
    }
}
```

---

### 12. Top K Frequent Elements

**Problem:** Given an integer array `nums` and an integer `k`, return the `k` most frequently occurring elements, in any order.

**Example 1:**

```
Input: nums = [1,1,1,2,2,3], k = 2
Output: [1,2]
```

**Example 2:**

```
Input: nums = [7], k = 1
Output: [7]
```

**Constraints:**

- `1 <= nums.length <= 10^5`
- `k` is always valid (`1 <= k <= number of distinct elements`)

**Approach hint:** Bucket sort by frequency — count occurrences with a hashmap, then place each distinct value into a bucket array indexed by its frequency (index range 1..n), and read off the top k from the highest-frequency buckets down. This achieves O(n) time, avoiding a full O(n log n) sort.

Solution:
```rust
use std::collections::HashMap;

fn solve(nums: &mut Vec<i32>, k: usize) {
    let mut map = HashMap::new();
    let buckets_len = nums.len();

    for num in nums {
        *map.entry(*num).or_insert(0) += 1;
    }

    let mut buckets = vec![vec![]; buckets_len + 1];

    for (&num, &freq) in &map {
        buckets[freq].push(num);
    }

    let mut result = Vec::with_capacity(k);
    for i in (1..buckets_len).rev() {
        for num in &buckets[i] {
            result.push(num);
            if result.len() == k {
                println!("{:?}", result);
                break;
            }
        }
    }
}

fn main() {
    let mut nums = vec![3, 3, 1, 1, 1, 2];
    solve(&mut nums, 2);
}
```

---

### 13. Design HashMap

**Problem:** Design a key-value map data structure without using any built-in map/dictionary library. Implement `put(key, value)` to insert or overwrite a mapping, `get(key)` to return the value for a key (or -1 if absent), and `remove(key)` to delete a mapping if it exists.

**Example 1:**

```
Input: put(1,10); put(2,20); get(1) -> 10; get(3) -> -1; put(2,30); get(2) -> 30; remove(2); get(2) -> -1
Output: [10, -1, 30, -1]
```

**Example 2:**

```
Input: put(5,100); remove(5); get(5)
Output: -1
```

**Constraints:**

- `0 <= key, value <= 10^6`
- at most `10^4` calls total

**Approach hint:** Same bucket-array-with-chaining idea as Design HashSet, but each bucket stores key-value pairs instead of bare keys, so `get`/`put`/`remove` scan the bucket's list for a matching key.

Solution:
```rust
use std::hash::{DefaultHasher, Hash, Hasher};

const DEFAULT_CAPACITY: usize = 128;

struct CustomHashMap {
    buckets: Vec<Vec<(i32, i32)>>,
    capacity: usize,
    size: usize,
}

impl CustomHashMap {
    fn new() -> Self {
        Self {
            size: 0,
            capacity: DEFAULT_CAPACITY,
            buckets: vec![vec![]; DEFAULT_CAPACITY],
        }
    }

    fn hash(num: i32) -> u64 {
        let mut hasher = DefaultHasher::new();
        num.hash(&mut hasher);
        hasher.finish()
    }

    fn put(&mut self, key: i32, value: i32) {
        let hash = CustomHashMap::hash(key);
        let index = (hash % self.capacity as u64) as usize;
        self.buckets[index].push((key, value));
        self.size += 1;
    }

    fn get(&self, key: i32) -> Option<i32> {
        let hash = CustomHashMap::hash(key);
        let index = (hash % self.capacity as u64) as usize;
        for (_key, value) in &self.buckets[index] {
            if *_key == key {
                return Some(*value);
            }
        }
        None
    }

    fn remove(&mut self, key: i32) {
        let hash = CustomHashMap::hash(key);
        let index = (hash % self.capacity as u64) as usize;
        self.buckets[index].retain(|(k, _)| *k != key)
    }
}

fn main() {
    let mut map = CustomHashMap::new();
    map.put(1, 100);
    map.put(2, 928);

    println!("{:?}", map.get(2));
    println!("{:?}", map.get(1));

    map.remove(2);

    println!("{:?}", map.get(2));
    println!("{:?}", map.get(1));
}

```

---

### 14. Encode and Decode Strings

**Problem:** Design a function `encode` that takes a list of strings and joins them into a single string, and a function `decode` that reverses the process, splitting the encoded string back into the exact original list of strings. The strings may contain any characters, including delimiters you might normally choose (like commas), so a naive join/split will not work reliably.

**Example 1:**

```
Input: strs = ["lint","code","love","you"]
Output (encode): a string such as "4#lint4#code4#love3#you"
Output (decode of that string): ["lint","code","love","you"]
```

**Example 2:**

```
Input: strs = ["we","say",":","yes"]
Output (encode/decode round trip): ["we","say",":","yes"]
Explanation: Even though ":" could be confused with a delimiter, the length-prefix scheme avoids ambiguity.
```

**Constraints:**

- `0 <= strs.length <= 200`
- `0 <= strs[i].length <= 200`
- strings may contain any valid characters, including delimiters

**Approach hint:** Length-prefixing — encode each string as `<length>#<string>` concatenated together; decode by reading digits up to `#` to know exactly how many characters to consume next, which sidesteps any ambiguity from special characters inside the strings.

Solution:
```rust
fn encode(strs: Vec<&str>) -> String {
    let mut result = String::new();

    for str in strs {
        let encoded = str.len().to_string() + "#" + str;
        result += &encoded;
    }

    result
}

fn decode(str: String) -> Vec<String> {
    let mut result = Vec::new();
    let mut chars = str.chars();

    while let Some(c) = chars.next() {
        if let Some(value) = c.to_digit(10) {
            chars.next();
            let mut str = String::new();
            for _ in 0..value {
                str = str + &chars.next().unwrap().to_string();
            }
            result.push(str);
        }
    }

    result
}

fn main() {
    let strs = vec!["lint", "code", "love", "you"];
    println!("Original {:?}", &strs);
    let encoded_string = encode(strs);
    println!("{:?}", encoded_string);
    println!("{:?}", decode(encoded_string));
}
```

---

### 15. Range Sum Query 2D Immutable

**Problem:** Given a 2D integer matrix that does not change after initialization, design a structure that can efficiently answer multiple queries for the sum of elements inside an arbitrary rectangular submatrix, specified by its top-left corner `(row1, col1)` and bottom-right corner `(row2, col2)`.

**Example 1:**

```
Input:
matrix = [[3,0,1,4,2],
          [5,6,3,2,1],
          [1,2,0,1,5],
          [4,1,0,1,7],
          [1,0,3,0,5]]
sumRegion(2,1,4,3) 
Output: 8
Explanation: Sum of the submatrix with corners (2,1) and (4,3): 2+0+1+1+0+1+0+3+0 = 8
```

**Example 2:**

```
Input: same matrix, sumRegion(1,1,2,2)
Output: 11
Explanation: 6+3+2+0 = 11
```

**Constraints:**

- `1 <= rows, cols <= 200`
- `-10^5 <= matrix[i][j] <= 10^5`
- up to `10^4` calls to sumRegion

**Approach hint:** Precompute a 2D prefix-sum table once during construction (`O(rows*cols)`), then answer each region-sum query in O(1) using inclusion-exclusion on the four corners of the prefix table.

```
prefix[r][c] = sum of all cells (0..r-1, 0..c-1)
region sum = prefix[r2+1][c2+1] - prefix[r1][c2+1] - prefix[r2+1][c1] + prefix[r1][c1]
```

Solution: 
```rust
fn main() {
    let mut input = [
        [3, 0, 1, 4, 2],
        [5, 6, 3, 2, 1],
        [1, 2, 0, 1, 5],
        [4, 1, 0, 1, 7],
        [1, 0, 3, 0, 5],
    ];

    let matrix_len = input.len() + 1;

    let mut matrix = vec![vec![0; matrix_len]; matrix_len];

    for row in 1..matrix_len {
        for col in 1..matrix_len {
            matrix[row][col] =
                input[row - 1][col - 1] + matrix[row][col - 1] + matrix[row - 1][col]
                    - matrix[row - 1][col - 1];
        }
    }

    let r1 = 2;
    let c1 = 1;
    let r2 = 4;
    let c2 = 3;

    let result = matrix[r2 + 1][c2 + 1] - matrix[r1][c2 + 1] - matrix[r2 + 1][c1] + matrix[r1][c1];

    println!("{:?}", result);
}
```

---

### 16. Product of Array Except Self

**Problem:** Given an integer array `nums`, return a new array `answer` such that `answer[i]` equals the product of all elements of `nums` except `nums[i]`, without using division and ideally in O(n) time.

**Example 1:**

```
Input: nums = [1,2,3,4]
Output: [24,12,8,6]
```

**Example 2:**

```
Input: nums = [-1,1,0,-3,3]
Output: [0,0,9,0,0]
```

**Constraints:**

- `2 <= nums.length <= 10^5`
- product of any prefix/suffix fits in a 32-bit integer
- must run in O(n) time without using division

**Approach hint:** Two passes — build a prefix-products array (product of everything to the left of i) then multiply in a suffix-products sweep from the right, which can be done in O(1) extra space by reusing the output array and a single running suffix variable.

Solution:
```rust
fn main() {
    let nums = [1, 2, 3, 4];

    let mut left = 1;
    let mut right = 1;
    let mut result = vec![1; nums.len()];

    for i in 0..nums.len() {
        result[i] = left;
        left *= nums[i]
    }

    for i in (0..nums.len()).rev() {
        result[i] *= right;
        right *= nums[i];
    }

    println!("{:?}", result);
}
```

---

### 17. Valid Sudoku

**Problem:** Given a 9x9 Sudoku board (partially filled, with empty cells marked, e.g., by a period), determine whether the currently filled cells satisfy Sudoku rules: each row, each column, and each of the nine 3x3 sub-boxes must contain each digit 1-9 at most once. Empty cells are ignored — you are only validating what's filled in, not solving the puzzle.

**Example 1:**

```
Input: a 9x9 board where row 0 = [5,3,.,.,7,.,.,.,.], and no digit repeats within any row/col/box
Output: true
```

**Example 2:**

```
Input: same board as Example 1, but with two '8's placed in the same 3x3 top-left box
Output: false
```

**Constraints:**

- board is always 9x9
- each cell is a digit 1-9 or an empty marker

**Approach hint:** Single pass over all 81 cells, maintaining three families of hash sets (or boolean arrays) — one per row, one per column, and one per 3x3 box (indexed as `(r/3, c/3)`) — rejecting immediately if a digit is already recorded in the corresponding row/column/box set.

---

### 18. Longest Consecutive Sequence

**Problem:** Given an unsorted array of integers, find the length of the longest run of consecutive integers (e.g., 4, 5, 6, 7) that all appear somewhere in the array. The algorithm should run in O(n) time.

**Example 1:**

```
Input: nums = [100,4,200,1,3,2]
Output: 4
Explanation: The consecutive run 1,2,3,4 has length 4.
```

**Example 2:**

```
Input: nums = [0,3,7,2,5,8,4,6,0,1]
Output: 9
Explanation: 0 through 8 are all present.
```

**Constraints:**

- `0 <= nums.length <= 10^5`
- `-10^9 <= nums[i] <= 10^9`

**Approach hint:** Put all values into a hash set, then only start counting a sequence from numbers that are the "start" of a run (i.e., `num - 1` is not in the set); from each such start, keep incrementing and checking membership to measure that run's length. Each number is visited a constant number of times overall, giving O(n).

---

### 19. Best Time to Buy And Sell Stock II

**Problem:** Given an array `prices` where `prices[i]` is the stock price on day `i`, determine the maximum total profit achievable. You may buy and sell as many times as you like (holding at most one share at a time), but you must sell before buying again.

**Example 1:**

```
Input: prices = [7,1,5,3,6,4]
Output: 7
Explanation: Buy at 1, sell at 5 (profit 4); buy at 3, sell at 6 (profit 3). Total = 7.
```

**Example 2:**

```
Input: prices = [1,2,3,4,5]
Output: 4
Explanation: Buy at 1, sell at 5 (or equivalently capture each daily +1 gain); total gain = 4.
```

**Constraints:**

- `1 <= prices.length <= 3 * 10^4`
- `0 <= prices[i] <= 10^4`

**Approach hint:** Greedy — sum up every positive day-to-day price difference (`prices[i] - prices[i-1]` whenever it's positive), which is mathematically equivalent to capturing every upward run of the price curve.

---

### 20. Majority Element II

**Problem:** Given an integer array `nums`, return all distinct elements that appear more than `⌊n / 3⌋` times, where `n` is the array length. There can be at most two such elements.

**Example 1:**

```
Input: nums = [3,2,3]
Output: [3]
```

**Example 2:**

```
Input: nums = [1,2]
Output: [1,2]
Explanation: n = 2, floor(n/3) = 0, and both elements appear more than 0 times.
```

**Constraints:**

- `1 <= nums.length <= 5 * 10^4`
- `-10^9 <= nums[i] <= 10^9`

**Approach hint:** Extended Boyer-Moore voting with two candidate slots and two counters (since at most 2 values can exceed the n/3 threshold); after the voting pass, do a second pass to verify each candidate actually occurs more than n/3 times.

---

### 21. Subarray Sum Equals K

**Problem:** Given an integer array `nums` and an integer `k`, return the total number of contiguous subarrays whose elements sum exactly to `k`. The array may contain negative numbers.

**Example 1:**

```
Input: nums = [1,1,1], k = 2
Output: 2
Explanation: The subarrays [1,1] (indices 0-1) and [1,1] (indices 1-2) both sum to 2.
```

**Example 2:**

```
Input: nums = [1,2,3], k = 3
Output: 2
Explanation: [1,2] and [3] both sum to 3.
```

**Constraints:**

- `1 <= nums.length <= 2 * 10^4`
- `-1000 <= nums[i] <= 1000`
- `-10^7 <= k <= 10^7`

**Approach hint:** Running prefix sum plus a hashmap counting how many times each prefix-sum value has occurred so far; for each position, add to the answer the count of previous prefix sums equal to `currentPrefix - k`.

---

### 22. First Missing Positive

**Problem:** Given an unsorted integer array `nums`, find the smallest positive integer that does not appear in the array. The algorithm should ideally run in O(n) time using O(1) extra space (i.e., you can modify the input array in place rather than allocating a new structure).

**Example 1:**

```
Input: nums = [1,2,0]
Output: 3
```

**Example 2:**

```
Input: nums = [3,4,-1,1]
Output: 2
```

**Constraints:**

- `1 <= nums.length <= 10^5`
- `-2^31 <= nums[i] <= 2^31 - 1`

**Approach hint:** Index-as-hash / cyclic placement — for each value `v` in range `[1, n]`, swap it into position `v - 1` (repeating until stable), then scan the array for the first index `i` where `nums[i] != i + 1`; that `i + 1` is the answer (or `n + 1` if none found).

```
nums = [3,4,-1,1], n=4
place 1 at index0, 3 at index2, 4 at index3 -> [1,-1,3,4]
scan: index1 has -1 (should be 2) -> answer = 2
```

---

## Two Pointers (13)

### 1. Reverse String

**Problem:** Given a character array `s`, reverse it in-place (i.e., without allocating extra space for another array).

**Example 1:**

```
Input: s = ['h','e','l','l','o']
Output: ['o','l','l','e','h']
```

**Example 2:**

```
Input: s = ['A','B','C','D']
Output: ['D','C','B','A']
```

**Constraints:**

- `1 <= s.length <= 10^5`
- `s[i]` is a printable ASCII character

**Approach hint:** Opposite-end two pointers — swap characters at the left and right pointers and move them toward each other until they meet or cross.

---

### 2. Two Sum II Input Array Is Sorted

**Problem:** Given a 1-indexed array of integers `numbers` that is already sorted in non-decreasing order, and an integer `target`, find two numbers that sum to `target` and return their 1-indexed positions as a two-element list. Exactly one solution is guaranteed, and you may not reuse the same element twice.

**Example 1:**

```
Input: numbers = [2,7,11,15], target = 9
Output: [1,2]
Explanation: numbers[0] + numbers[1] = 2 + 7 = 9, returned as 1-indexed positions.
```

**Example 2:**

```
Input: numbers = [2,3,4], target = 6
Output: [1,3]
```

**Constraints:**

- `2 <= numbers.length <= 3 * 10^4`
- array is sorted in non-decreasing order
- exactly one valid answer exists

**Approach hint:** Two pointers starting at opposite ends — if the sum of the two pointed values is too large, move the right pointer inward; if too small, move the left pointer inward; stop when they match, exploiting the sorted order.

---

### 3. Valid Palindrome

**Problem:** Given a string `s`, determine whether it reads the same forwards and backwards after converting all letters to lowercase and removing all non-alphanumeric characters (spaces, punctuation, etc.).

**Example 1:**

```
Input: s = "A man, a plan, a canal: Panama"
Output: true
Explanation: Cleaned string is "amanaplanacanalpanama", which is a palindrome.
```

**Example 2:**

```
Input: s = "race a car"
Output: false
Explanation: Cleaned string "raceacar" is not a palindrome.
```

**Constraints:**

- `1 <= s.length <= 2 * 10^5`
- `s` consists of printable ASCII characters

**Approach hint:** Two pointers from both ends inward, skipping over any non-alphanumeric characters as you advance, and comparing lowercased characters at each valid pair of positions.

---

### 4. 3Sum

**Problem:** Given an integer array `nums`, return all unique triplets `[nums[i], nums[j], nums[k]]` (with distinct indices) such that the three values sum to zero. The result should not contain duplicate triplets.

**Example 1:**

```
Input: nums = [-1,0,1,2,-1,-4]
Output: [[-1,-1,2],[-1,0,1]]
```

**Example 2:**

```
Input: nums = [0,1,1]
Output: []
```

**Constraints:**

- `3 <= nums.length <= 3000`
- `-10^5 <= nums[i] <= 10^5`

**Approach hint:** Sort the array, then fix each element in turn as the smallest of the triplet and use two pointers on the remaining sorted subarray to find pairs summing to its negation, skipping over duplicate values at every level to avoid repeated triplets.

---

### 5. Valid Palindrome II

**Problem:** Given a string `s`, determine whether it can become a palindrome after removing at most one character from it.

**Example 1:**

```
Input: s = "aba"
Output: true
Explanation: Already a palindrome (zero removals needed).
```

**Example 2:**

```
Input: s = "abca"
Output: true
Explanation: Removing either the 'b' or the 'c' yields a palindrome ("aca" or "aba").
```

**Constraints:**

- `1 <= s.length <= 10^5`
- lowercase English letters

**Approach hint:** Two pointers from the outside in; the moment a mismatch is found, try skipping either the left character or the right character and check if either resulting substring is a palindrome using a simple inner two-pointer check.

---

### 6. 4Sum

**Problem:** Given an integer array `nums` and a target integer, return all unique quadruplets `[nums[a], nums[b], nums[c], nums[d]]` (distinct indices) whose four values sum to the target, with no duplicate quadruplets in the result.

**Example 1:**

```
Input: nums = [1,0,-1,0,-2,2], target = 0
Output: [[-2,-1,1,2],[-2,0,0,2],[-1,0,0,1]]
```

**Example 2:**

```
Input: nums = [2,2,2,2,2], target = 8
Output: [[2,2,2,2]]
```

**Constraints:**

- `1 <= nums.length <= 200`
- `-10^9 <= nums[i] <= 10^9`
- `-10^9 <= target <= 10^9`

**Approach hint:** Sort the array, then nest two fixed-index loops (for the first two chosen numbers) around a two-pointer scan for the remaining pair, skipping duplicate values at each of the four levels — essentially a generalization of the 3Sum approach one level deeper.

---

### 7. Merge Strings Alternately

**Problem:** Given two strings `word1` and `word2`, merge them by alternating characters starting with `word1`: first char of word1, first char of word2, second char of word1, second char of word2, and so on. Once one string runs out of characters, append the remaining tail of the other string as-is.

**Example 1:**

```
Input: word1 = "abc", word2 = "pqr"
Output: "apbqcr"
```

**Example 2:**

```
Input: word1 = "ab", word2 = "pqrs"
Output: "apbqrs"
Explanation: After alternating "a","p","b","q", word1 is exhausted, so the remaining "rs" from word2 is appended.
```

**Constraints:**

- `1 <= word1.length, word2.length <= 100`
- lowercase English letters

**Approach hint:** Two pointers, one per string, advancing in lockstep and appending characters to a result buffer alternately; once one pointer reaches the end of its string, append the remainder of the other string directly.

---

### 8. Rotate Array

**Problem:** Given an integer array `nums`, rotate the array to the right by `k` steps, where `k` is non-negative — meaning each element moves `k` positions to the right, wrapping around to the front as needed. Do this in-place.

**Example 1:**

```
Input: nums = [1,2,3,4,5,6,7], k = 3
Output: [5,6,7,1,2,3,4]
```

**Example 2:**

```
Input: nums = [-1,-100,3,99], k = 2
Output: [3,99,-1,-100]
```

**Constraints:**

- `1 <= nums.length <= 10^5`
- `0 <= k <= 10^5` (k may exceed the array length, in which case use `k % n`)

**Approach hint:** Triple in-place reversal — reverse the entire array, then reverse the first `k` elements, then reverse the remaining `n - k` elements; this produces the rotated array using only pointer swaps and O(1) extra space (after normalizing `k` with `k % n`).

```
[1,2,3,4,5,6,7] --reverse all--> [7,6,5,4,3,2,1]
--reverse first k=3--> [5,6,7,4,3,2,1]
--reverse rest--> [5,6,7,1,2,3,4]
```

---

### 9. Merge Sorted Array

**Problem:** You are given two sorted integer arrays `nums1` and `nums2`, where `nums1` has extra trailing space (length `m + n`) to hold all elements after merging. Merge `nums2` into `nums1` in-place so that the result is a single sorted array, using `m` and `n` to denote the number of initialized elements in each array respectively.

**Example 1:**

```
Input: nums1 = [1,2,3,0,0,0], m = 3, nums2 = [2,5,6], n = 3
Output: [1,2,2,3,5,6]
```

**Example 2:**

```
Input: nums1 = [1], m = 1, nums2 = [], n = 0
Output: [1]
```

**Constraints:**

- `nums1.length == m + n`, `nums2.length == n`
- `0 <= m, n <= 200`
- both input arrays sorted in non-decreasing order

**Approach hint:** Merge from the back — use two pointers starting at the last real elements of `nums1` and `nums2`, and a write pointer at the very end of `nums1`, repeatedly placing the larger of the two candidates at the write position and moving inward; this avoids overwriting unread values.

---

### 10. Container With Most Water

**Problem:** Given an array `height` where `height[i]` represents the height of a vertical line at position `i`, find two lines that, together with the x-axis, form a container holding the maximum possible amount of water. Return that maximum area (width times the shorter of the two heights).

**Example 1:**

```
Input: height = [1,8,6,2,5,4,8,3,7]
Output: 49
Explanation: Lines at index 1 (height 8) and index 8 (height 7) give area = 7 * min(8,7) = 49.
```

**Example 2:**

```
Input: height = [1,1]
Output: 1
```

**Constraints:**

- `2 <= height.length <= 10^5`
- `0 <= height[i] <= 10^4`

**Approach hint:** Two pointers starting at both ends; always move the pointer at the shorter line inward (since moving the taller one can never increase the area given the width shrinks), tracking the best area seen so far.

---

### 11. Remove Duplicates From Sorted Array

**Problem:** Given an integer array `nums` sorted in non-decreasing order, remove duplicates in-place so each unique value appears only once, keeping the relative order, and return the count `k` of unique elements — the first `k` slots of `nums` should hold the unique values in order.

**Example 1:**

```
Input: nums = [1,1,2]
Output: k = 2, nums = [1,2,_]
```

**Example 2:**

```
Input: nums = [0,0,1,1,1,2,2,3,3,4]
Output: k = 5, nums = [0,1,2,3,4,_,_,_,_,_]
```

**Constraints:**

- `1 <= nums.length <= 3 * 10^4`
- array sorted in non-decreasing order

**Approach hint:** Slow/fast pointer — the slow pointer marks the last position of a confirmed-unique run; the fast pointer scans ahead, and whenever it finds a value different from the one at the slow pointer, the slow pointer advances and copies that new value in.

---

### 12. Boats to Save People

**Problem:** Given an array `people` where `people[i]` is the weight of the i-th person, and an integer `limit` representing the maximum weight a single boat can carry, determine the minimum number of boats needed to carry everyone across, given that each boat carries at most two people whose combined weight is at most `limit`.

**Example 1:**

```
Input: people = [1,2], limit = 3
Output: 1
Explanation: Both people fit in one boat since 1 + 2 = 3 <= limit.
```

**Example 2:**

```
Input: people = [3,2,2,1], limit = 3
Output: 3
Explanation: Pairs could be (1,2), (2), (3) — 3 boats needed.
```

**Constraints:**

- `1 <= people.length <= 5 * 10^4`
- `1 <= people[i] <= limit <= 3 * 10^4`

**Approach hint:** Sort the weights, then use two pointers at the lightest and heaviest ends: always place the heaviest remaining person in a boat, and pair them with the lightest remaining person if they fit together; otherwise the heaviest goes alone. Move pointers accordingly and count boats.

---

### 13. Trapping Rain Water

**Problem:** Given an array `height` representing an elevation map where each bar has width 1, compute how much water is trapped between the bars after it rains (water is trapped above a bar up to the height of the shorter of the tallest bar to its left and the tallest bar to its right).

**Example 1:**

```
Input: height = [0,1,0,2,1,0,1,3,2,1,2,1]
Output: 6
```

**Example 2:**

```
Input: height = [4,2,0,3,2,5]
Output: 9
```

**Constraints:**

- `1 <= height.length <= 2 * 10^4`
- `0 <= height[i] <= 10^5`

**Approach hint:** Two pointers from both ends with two running maxima (`leftMax`, `rightMax`) — always advance the side with the smaller current max, since the trapped water at that position is bounded by the smaller of the two maxima; add `currentMax - height[pointer]` to the running total at each step.

```
height: 0 1 0 2 1 0 1 3 2 1 2 1
water:  0 0 1 0 1 2 1 0 0 1 0 0   -> total trapped = 6
```

---

## Sliding Window (9)

### 1. Contains Duplicate II

**Problem:** Given an array of integers and an integer `k`, determine whether there are two equal values whose positions in the array differ by at most `k`.

**Example 1:**

```
Input: nums = [1, 2, 3, 1], k = 3
Output: true
Explanation: Both 1's are at indices 0 and 3, a distance of 3, which is <= k.
```

**Example 2:**

```
Input: nums = [1, 2, 3, 1, 2, 3], k = 2
Output: false
Explanation: The repeated values are all more than 2 apart.
```

**Constraints:**

- 1 <= nums.length <= 100,000
- -10^9 <= nums[i] <= 10^9

**Approach hint:** Slide a window of size `k` using a hash set (or a hash map of last-seen index), checking membership before inserting and evicting elements that fall outside the window.

---

### 2. Best Time to Buy And Sell Stock

**Problem:** Given an array of daily stock prices, you may complete exactly one buy followed by one later sell. Maximize your profit, or return 0 if no profitable transaction is possible.

**Example 1:**

```
Input: prices = [7, 1, 5, 3, 6, 4]
Output: 5
Explanation: Buy at 1, sell at 6, profit = 5.
```

**Example 2:**

```
Input: prices = [7, 6, 4, 3, 1]
Output: 0
Explanation: Prices only fall, so no transaction is profitable.
```

**Constraints:**

- 1 <= prices.length <= 100,000

**Approach hint:** Single pass keeping the lowest price seen so far (the effective left edge of an expanding window) and updating the best profit as `current price - lowest so far`.

---

### 3. Longest Substring Without Repeating Characters

**Problem:** Given a string, find the length of the longest contiguous substring that contains no repeated characters.

**Example 1:**

```
Input: s = "abcabcbb"
Output: 3
Explanation: "abc" is the longest run without repeats.
```

**Example 2:**

```
Input: s = "bbbbb"
Output: 1
```

**Constraints:**

- 0 <= s.length <= 50,000

**Approach hint:** Variable-size sliding window with a hash map storing each character's last seen index; when a repeat is found within the window, jump the left boundary just past its previous occurrence.

---

### 4. Longest Repeating Character Replacement

**Problem:** Given a string of uppercase letters and an integer `k`, you're allowed to change up to `k` characters in the string to any other letter. Find the length of the longest substring that can be made to consist of a single repeated letter after such replacements.

**Example 1:**

```
Input: s = "ABAB", k = 2
Output: 4
Explanation: Replace both A's (or both B's) to get "AAAA" or "BBBB".
```

**Example 2:**

```
Input: s = "AABABBA", k = 1
Output: 4
Explanation: Replace the one 'A' in "ABBA"-like window to get 4 same letters in a row.
```

**Constraints:**

- 1 <= s.length <= 100,000
- s consists of uppercase English letters

**Approach hint:** Sliding window tracking a frequency count of letters inside the window and the count of the most frequent letter seen; shrink from the left whenever `(window size - most frequent count) > k`.

---

### 5. Permutation In String

**Problem:** Given two strings s1 and s2, determine whether s2 contains any contiguous substring that is a rearrangement (permutation) of s1's characters.

**Example 1:**

```
Input: s1 = "ab", s2 = "eidbaooo"
Output: true
Explanation: "ba" inside s2 is a permutation of "ab".
```

**Example 2:**

```
Input: s1 = "ab", s2 = "eidboaoo"
Output: false
```

**Constraints:**

- 1 <= s1.length, s2.length <= 10,000

**Approach hint:** Fixed-size sliding window of length `len(s1)` sliding across s2, maintaining a character-frequency count for the window and comparing it against s1's frequency count (often via a rolling "matches" counter to avoid full comparisons each shift).

---

### 6. Minimum Size Subarray Sum

**Problem:** Given an array of positive integers and a target sum, find the length of the shortest contiguous subarray whose sum is at least the target. If no such subarray exists, report that.

**Example 1:**

```
Input: target = 7, nums = [2, 3, 1, 2, 4, 3]
Output: 2
Explanation: The subarray [4, 3] sums to 7 with only 2 elements.
```

**Example 2:**

```
Input: target = 11, nums = [1, 1, 1, 1, 1, 1, 1, 1]
Output: 0
Explanation: The total sum of the whole array is only 8, less than 11.
```

**Constraints:**

- 1 <= nums.length <= 100,000
- 1 <= nums[i] <= 10,000

**Approach hint:** Variable-size sliding window: expand the right edge accumulating a running sum, and whenever the sum meets or exceeds the target, shrink from the left while updating the best (minimum) length found.

---

### 7. Find K Closest Elements

**Problem:** Given a sorted array of integers, an integer `k`, and a target value `x`, find the `k` values in the array that are closest to `x` (in case of a tie, prefer the smaller value), and return them in ascending order.

**Example 1:**

```
Input: arr = [1, 2, 3, 4, 5], k = 4, x = 3
Output: [1, 2, 3, 4]
```

**Example 2:**

```
Input: arr = [1, 2, 3, 4, 5], k = 4, x = -1
Output: [1, 2, 3, 4]
Explanation: Since x is to the left of the whole array, the k closest are simply the k smallest values.
```

**Constraints:**

- 1 <= k <= arr.length <= 10,000
- array is sorted in ascending order

**Approach hint:** Binary search for the best starting position of a size-`k` window, or maintain a shrinking two-pointer window of size greater than `k` and repeatedly discard whichever end is farther from `x` until exactly `k` elements remain.

---

### 8. Minimum Window Substring

**Problem:** Given two strings `s` and `t`, find the smallest contiguous window in `s` that contains every character of `t`, including matching the required count of any repeated characters. Return an empty result if no such window exists.

**Example 1:**

```
Input: s = "ADOBECODEBANC", t = "ABC"
Output: "BANC"
Explanation: "BANC" is the shortest window in s containing an 'A', a 'B', and a 'C'.
```

**Example 2:**

```
Input: s = "a", t = "aa"
Output: ""
Explanation: s only has one 'a', but t needs two.
```

**Constraints:**

- 1 <= s.length, t.length <= 100,000

**Approach hint:** Variable-size sliding window with a "needed" character-count map and a "have" counter; expand the right edge until the window is valid, then greedily contract the left edge while it remains valid, recording the smallest valid window seen.

---

### 9. Sliding Window Maximum

**Problem:** Given an array of integers and a window size `k`, imagine a window of that size sliding one step at a time from the left end of the array to the right end. For each position of the window, report the maximum value currently inside it.

**Example 1:**

```
Input: nums = [1, 3, -1, -3, 5, 3, 6, 7], k = 3
Output: [3, 3, 5, 5, 6, 7]
```

**Example 2:**

```
Input: nums = [9, 11], k = 2
Output: [11]
```

**Constraints:**

- 1 <= k <= nums.length <= 100,000

**Approach hint:** Maintain a monotonic decreasing deque of indices: pop indices from the back whenever their values are smaller than the incoming value (they can never be the max again), and pop from the front whenever the front index falls outside the current window; the front of the deque is always the current window's maximum.

---

_(End of Part 4 — 1-D Dynamic Programming, 2-D Dynamic Programming, and Sliding Window sections, 42 problems total.)_

## Stack (15)

### 1. Baseball Game

**Problem:** You're keeping score of a baseball game from a list of string operations. Each operation is either an integer (a new score to record), "+" (record a score equal to the sum of the previous two scores), "D" (record a score equal to double the previous score), or "C" (invalidate and remove the previous score, since that round was cancelled). Return the total sum of all valid scores remaining after processing every operation in order.

**Example 1:**

```
Input: ops = ["5","2","C","D","+"]
Output: 30
Explanation: 5 -> [5]; 2 -> [5,2]; C removes 2 -> [5]; D doubles 5 -> [5,10]; + adds last two -> [5,10,15]. Sum=30.
```

**Example 2:**

```
Input: ops = ["1","C"]
Output: 0
Explanation: Record 1, then cancel it, leaving nothing.
```

**Constraints:**

- 1 <= ops.length <= 1000
- Integer operations fit in a 32-bit signed range.

**Approach hint:** Use a stack to simulate the running scores directly — push numbers, pop for "C", peek/compute-and-push for "D" and "+" — then sum the stack at the end.

---

### 2. Valid Parentheses

**Problem:** Given a string containing only the bracket characters (), {}, and [], determine whether the brackets are balanced and properly nested — every opening bracket must be closed by the same type of bracket in the correct order.

**Example 1:**

```
Input: s = "()[]{}"
Output: true
```

**Example 2:**

```
Input: s = "(]"
Output: false
```

**Example 3:**

```
Input: s = "([)]"
Output: false
Explanation: Brackets are not properly nested even though counts match.
```

**Constraints:**

- 1 <= s.length <= 10^4
- s consists only of the six bracket characters.

**Approach hint:** Push opening brackets onto a stack; on a closing bracket, check that it matches the type on top of the stack (pop if so, else fail); string is valid only if the stack is empty at the end.

```
"([)]"
push '(' -> ['(']
push '[' -> ['(','[']
see ')' -> top is '[' -> mismatch -> invalid
```

---

### 3. Implement Stack Using Queues

**Problem:** Implement a Last-In-First-Out (LIFO) stack using only standard queue operations (enqueue at back, dequeue from front, peek front, check empty). Support push, pop, top, and empty operations with correct stack behavior, using only queue(s) internally.

**Example 1:**

```
Input: ["push"(1), "push"(2), "top", "pop", "empty"]
Output: [null, null, 2, 2, false]
```

**Example 2:**

```
Input: ["push"(5), "pop", "empty"]
Output: [null, 5, true]
```

**Constraints:**

- 1 <= number of calls <= 100
- All operations are valid (pop/top only called on non-empty stack).

**Approach hint:** Use one queue; on push, enqueue the new element and then rotate the queue by dequeuing-and-re-enqueuing all the earlier elements behind it, so the newest element ends up at the front — making pop/top simply dequeue/peek front in O(n) push time.

---

### 4. Implement Queue using Stacks

**Problem:** Implement a First-In-First-Out (FIFO) queue using only standard stack operations (push to top, pop from top, peek top, check empty). Support push, pop, peek, and empty with correct queue semantics using only stack(s) internally.

**Example 1:**

```
Input: ["push"(1), "push"(2), "peek", "pop", "empty"]
Output: [null, null, 1, 1, false]
```

**Example 2:**

```
Input: ["push"(9), "pop", "empty"]
Output: [null, 9, true]
```

**Constraints:**

- 1 <= number of calls <= 100
- All operations are valid.

**Approach hint:** Keep two stacks — an "in" stack for pushes and an "out" stack for pops/peeks; whenever the "out" stack is empty and a pop/peek is requested, dump all elements from "in" into "out" (reversing order), giving amortized O(1) per operation.

---

### 5. Min Stack

**Problem:** Design a stack that, in addition to standard push/pop/top, supports retrieving the minimum element currently in the stack — all operations must run in constant time.

**Example 1:**

```
Input: ["push"(-2), "push"(0), "push"(-3), "getMin", "pop", "top", "getMin"]
Output: [null, null, null, -3, null, 0, -2]
```

**Example 2:**

```
Input: ["push"(5), "push"(5), "getMin", "pop", "getMin"]
Output: [null, null, 5, null, 5]
```

**Constraints:**

- -2^31 <= values <= 2^31 - 1
- Up to 3*10^4 operations.

**Approach hint:** Maintain a second "min-tracking" stack alongside the main stack, where each push also pushes the current minimum-so-far (min of new value and previous min-stack top), so getMin is just peeking the min stack.

```
push -2: main[-2]      minStack[-2]
push  0: main[-2,0]    minStack[-2,-2]
push -3: main[-2,0,-3] minStack[-2,-2,-3]
getMin -> top of minStack = -3
```

---

### 6. Evaluate Reverse Polish Notation

**Problem:** Evaluate an arithmetic expression given in Reverse Polish (postfix) Notation, represented as a list of tokens where each token is either an integer or one of the operators +, -, *, /. Division between integers should truncate toward zero. Return the final integer result.

**Example 1:**

```
Input: tokens = ["2","1","+","3","*"]
Output: 9
Explanation: (2+1)*3 = 9
```

**Example 2:**

```
Input: tokens = ["4","13","5","/","+"]
Output: 6
Explanation: 4 + (13/5) = 4 + 2 = 6
```

**Constraints:**

- 1 <= tokens.length <= 10^4
- The expression is always a valid RPN expression.

**Approach hint:** Push numbers onto a stack; whenever an operator token is seen, pop the top two operands (careful with order for - and /), apply the operator, and push the result back — the final remaining stack value is the answer.

---

### 7. Generate Parentheses

**Problem:** Given an integer n, generate all combinations of well-formed (balanced and properly nested) parentheses strings using exactly n pairs of parentheses.

**Example 1:**

```
Input: n = 3
Output: ["((()))","(()())","(())()","()(())","()()()"]
```

**Example 2:**

```
Input: n = 1
Output: ["()"]
```

**Constraints:**

- 1 <= n <= 8

**Approach hint:** Backtracking that tracks the count of open and close parens used so far; you may add an open paren if opens used < n, and may add a close paren only if closes used < opens used, ensuring the "stack" of unmatched opens never goes negative.

```
n=2:
"" -> add '(' -> "(" -> add '(' -> "((" -> add ')' -> "(()" -> add ')' -> "(())"
                     -> add ')' -> "()" -> add '(' -> "()(" -> add ')' -> "()()"
```

---

### 8. Asteroid Collision

**Problem:** Given an array of integers representing asteroids in a row, where the sign indicates direction (positive = moving right, negative = moving left) and the absolute value indicates size, simulate collisions: when a right-moving asteroid meets a left-moving one, the smaller explodes; if equal sizes, both explode; same-direction asteroids never collide. Return the state of the asteroids after all collisions resolve.

**Example 1:**

```
Input: asteroids = [5,10,-5]
Output: [5,10]
Explanation: 10 and -5 collide, 10 survives (bigger). 5 and 10 move same direction, never collide.
```

**Example 2:**

```
Input: asteroids = [8,-8]
Output: []
Explanation: Equal size collision destroys both.
```

**Example 3:**

```
Input: asteroids = [-2,1,-1,-2]
Output: [-2,-2]
Explanation: 1 and -1 collide and are equal size, so both are destroyed. The two -2 asteroids are both moving left (never catch up to each other), so they never collide.
```

**Constraints:**

- 1 <= asteroids.length <= 10^4
- -1000 <= asteroids[i] <= 1000, asteroids[i] != 0

**Approach hint:** Use a stack to hold surviving asteroids moving right; when a new left-moving asteroid arrives, repeatedly pop-and-compare against the stack top (which must be moving right) resolving collisions until either it explodes, the top explodes, or there's nothing left to collide with — then push if it survives.

---

### 9. Daily Temperatures

**Problem:** Given a list of daily temperatures, return an array where each position holds the number of days you'd have to wait after that day to reach a strictly warmer temperature. If no future day is warmer, put 0 for that position.

**Example 1:**

```
Input: temperatures = [73,74,75,71,69,72,76,73]
Output: [1,1,4,2,1,1,0,0]
```

**Example 2:**

```
Input: temperatures = [30,40,50,60]
Output: [1,1,1,0]
```

**Constraints:**

- 1 <= temperatures.length <= 10^5
- 30 <= temperatures[i] <= 100

**Approach hint:** Monotonic decreasing stack of indices — for each new temperature, pop all indices on the stack whose temperature is lower than the current one, computing the day-gap for each popped index, then push the current index.

```
temps: 73 74 75 ...
stack after 73: [0]
see 74>73 -> pop 0, ans[0]=1-0=1 -> stack: [1]
see 75>74 -> pop 1, ans[1]=2-1=1 -> stack: [2]
```

---

### 10. Online Stock Span

**Problem:** Design a class that, for a stream of daily stock prices (one price arriving per call), returns the "span" for each new price — the number of consecutive days (including today) ending today where the price was less than or equal to today's price.

**Example 1:**

```
Input: prices called in order: 100, 80, 60, 70, 60, 75, 85
Output spans: 1, 1, 1, 2, 1, 4, 6
Explanation: For the price 75 (day index 5), the span is 4: walking backward from day 5, prices 60, 70, 60, 75 are all <= 75, and the walk stops at the preceding price 80, which is greater than 75.
```

**Example 2:**

```
Input: prices: 10, 20, 30
Output spans: 1, 2, 3
Explanation: Prices strictly increasing, so each new price's span grows by absorbing all previous smaller-or-equal days.
```

**Constraints:**

- Up to 10^4 calls to next(price)
- 1 <= price <= 10^5

**Approach hint:** Monotonic decreasing stack storing (price, span) pairs — when a new price arrives, pop all entries with price <= new price, accumulating their spans into the new entry's span before pushing, giving amortized O(1) per call.

---

### 11. Car Fleet

**Problem:** Cars start at various positions on a one-lane road, all heading toward the same destination at (possibly different) constant speeds, and cannot pass one another — a faster car catching up to a slower one just slows down and merges into that car's fleet, traveling together at the slower speed from then on. Given starting positions, target distance, and speeds, determine how many distinct fleets will arrive at the destination.

**Example 1:**

```
Input: target = 12, position = [10,8,0,5,3], speed = [2,4,1,1,3]
Output: 3
Explanation: Cars form fleets based on arrival-time comparisons; 3 distinct fleets reach the target.
```

**Example 2:**

```
Input: target = 10, position = [3], speed = [3]
Output: 1
```

**Constraints:**

- 1 <= position.length == speed.length <= 10^5
- 0 <= position[i] < target
- All positions are distinct.

**Approach hint:** Sort cars by starting position descending (closest to target first), compute each car's time to reach the target, and use a stack: a car merges into the fleet ahead (doesn't form a new fleet) if its time-to-target is <= the time of the fleet currently at the top of the stack, otherwise it forms a new fleet (push its time).

---

### 12. Simplify Path

**Problem:** Given an absolute Unix-style file path (starting with "/"), convert it to its simplified canonical form. This means resolving "." (current directory, ignore), ".." (go up one directory), collapsing multiple consecutive slashes, and removing trailing slashes — the result should not end with a trailing slash unless it's just the root "/".

**Example 1:**

```
Input: path = "/home//foo/"
Output: "/home/foo"
```

**Example 2:**

```
Input: path = "/a/./b/../../c/"
Output: "/c"
```

**Constraints:**

- 1 <= path.length <= 3000
- path is a valid Unix-style absolute path made of letters, digits, '.', '/', '_', '-'.

**Approach hint:** Split the path by "/", push each non-empty, non-"." component onto a stack, and for ".." pop the stack (if non-empty); finally join the remaining stack contents with "/" prefixed by a leading "/".

---

### 13. Decode String

**Problem:** Given an encoded string using the pattern k[encoded_string], where the encoded_string inside the brackets should be repeated exactly k times, decode it fully into the original string. Encodings can be nested arbitrarily deep.

**Example 1:**

```
Input: s = "3[a]2[bc]"
Output: "aaabcbc"
```

**Example 2:**

```
Input: s = "3[a2[c]]"
Output: "accaccacc"
```

**Constraints:**

- 1 <= s.length <= 30
- k is a positive integer, and the decoded string never exceeds a reasonable length (fits comfortably in memory).

**Approach hint:** Use a stack of (previous_string, repeat_count) pairs — when you hit '[', push the string built so far and the current number, reset both; when you hit ']', pop the pair and prepend/repeat to build the completed nested segment back into the outer string.

```
"3[a2[c]]"
'3' -> num=3
'[' -> push("",3), reset
'a' -> cur="a"
'2' -> num=2
'[' -> push("a",2), reset
'c' -> cur="c"
']' -> pop("a",2) -> cur = "a" + "c"*2 = "acc"
']' -> pop("",3) -> cur = "" + "acc"*3 = "accaccacc"
```

---

### 14. Maximum Frequency Stack

**Problem:** Design a stack-like data structure that supports pushing an integer and popping the most frequent element seen so far. If there's a tie in frequency, pop the one that was pushed most recently among those tied elements.

**Example 1:**

```
Input: push(5), push(7), push(5), push(7), push(4), push(5), pop(), pop(), pop(), pop()
Output: 5, 7, 5, 4
Explanation: 5 has highest frequency (3) so it pops first; then 7 (frequency 2, pushed more recently than the remaining 5); then 5; then 4.
```

**Example 2:**

```
Input: push(1), push(1), pop(), pop()
Output: 1, 1
```

**Constraints:**

- 0 <= value <= 10^9
- Up to 2*10^4 calls total; pop is only called on a non-empty structure.

**Approach hint:** Track a frequency count per value plus a map from frequency-level to a stack of values pushed at that frequency (group-by-frequency stacks) and a running maxFreq counter; pop always pulls from the stack at maxFreq, decrementing counts and maxFreq as groups empty.

---

### 15. Largest Rectangle In Histogram

**Problem:** Given an array of non-negative integers representing the heights of adjacent histogram bars (each of width 1), find the area of the largest rectangle that can be formed using one or more contiguous bars (the rectangle's height is limited by the shortest bar it spans).

**Example 1:**

```
Input: heights = [2,1,5,6,2,3]
Output: 10
Explanation: The rectangle formed by bars of height 5 and 6 (width 2) gives area 10.
```

**Example 2:**

```
Input: heights = [2,4]
Output: 4
```

**Constraints:**

- 1 <= heights.length <= 10^5
- 0 <= heights[i] <= 10^4

**Approach hint:** Monotonic increasing stack of indices — when the current bar is shorter than the bar at the stack's top, pop and finalize the rectangle for the popped bar using (current index - new stack top index - 1) as width, repeating until the stack top is shorter or empty; append a sentinel 0-height bar at the end to flush remaining bars.

```
heights: [2,1,5,6,2,3]
stack of idx (heights): [0](2)
i=1 h=1 < 2 -> pop 0, width=1(idx1-(-1)-1)=1, area=2*1=2 -> stack: []
push 1 -> stack:[1](1)
i=2 h=5 -> push -> [1,2](1,5)
i=3 h=6 -> push -> [1,2,3](1,5,6)
i=4 h=2<6 -> pop3 width=4-2-1=1 area=6 ; h=2<5 -> pop2 width=4-1-1=2 area=10 (max so far)
...
```

---

## Binary Search (14)

### 1. Binary Search

**Problem:** You are given an array of integers sorted in ascending order, and a target value. Write a function that finds the index of the target in the array using an O(log n) algorithm. If the target does not appear in the array, return -1.

**Example 1:**

```
Input: nums = [-4, 0, 2, 7, 11, 19], target = 7
Output: 3
Explanation: nums[3] equals 7.
```

**Example 2:**

```
Input: nums = [2, 5, 8, 12], target = 6
Output: -1
Explanation: 6 is not present anywhere in the array.
```

**Constraints:**

- 1 <= nums.length <= 10^4
- Array values are unique and sorted in strictly ascending order.
- -10^4 <= nums[i], target <= 10^4

**Approach hint:** Classic binary search — maintain `lo`/`hi` pointers, compare `nums[mid]` to target, and cut the search space in half each iteration.

```
lo                          hi
 |                           |
[-4, 0, 2, 7, 11, 19]
        mid
```

---

### 2. Search Insert Position

**Problem:** Given a sorted array of distinct integers and a target value, return the index where the target is found. If the target is not present, return the index at which it would be inserted to keep the array sorted.

**Example 1:**

```
Input: nums = [1, 3, 5, 6], target = 5
Output: 2
```

**Example 2:**

```
Input: nums = [1, 3, 5, 6], target = 2
Output: 1
Explanation: 2 would be inserted between 1 and 3, at index 1.
```

**Example 3:**

```
Input: nums = [1, 3, 5, 6], target = 7
Output: 4
Explanation: 7 is larger than everything, so it goes at the end.
```

**Constraints:**

- 1 <= nums.length <= 10^4
- Array is sorted ascending with unique values.
- -10^4 <= nums[i], target <= 10^4

**Approach hint:** Standard binary search, but instead of returning -1 on failure, return the `lo` pointer at the point the loop terminates — that is naturally the correct insertion index.

---

### 3. Guess Number Higher Or Lower

**Problem:** A number between 1 and n has been picked and you must guess it. You may call an API function `guess(x)` which tells you whether your guess `x` is too high, too low, or correct (returning -1, 1, or 0 respectively, or similar signal convention). Find the picked number using as few guesses as possible.

**Example 1:**

```
Input: n = 10, picked = 6
Output: 6
Explanation: guess(5) -> too low, guess(8) -> too high, guess(6) -> correct.
```

**Example 2:**

```
Input: n = 1, picked = 1
Output: 1
Explanation: Only one possible number, so it must be it.
```

**Constraints:**

- 1 <= n <= 2^31 - 1
- 1 <= picked <= n
- The guess API is consistent with the picked number.

**Approach hint:** Binary search over the range [1, n], narrowing based on the feedback from the `guess` call at each midpoint.

---

### 4. Search a 2D Matrix

**Problem:** You are given an m x n matrix where each row is sorted left-to-right in ascending order, and the first element of each row is greater than the last element of the previous row (so the whole matrix can be viewed as one long sorted sequence laid out row by row). Determine whether a given target value exists anywhere in the matrix.

**Example 1:**

```
Input: matrix = [[1,3,5,7],
                 [10,11,16,20],
                 [23,30,34,60]], target = 16
Output: true
Explanation: 16 sits in row 1, column 2.
```

**Example 2:**

```
Input: matrix = [[1,3,5,7],
                 [10,11,16,20],
                 [23,30,34,60]], target = 13
Output: false
```

**Constraints:**

- 1 <= m, n <= 100
- -10^4 <= matrix[i][j], target <= 10^4
- Each row sorted ascending; matrix as a whole forms one sorted sequence.

**Approach hint:** Treat the 2D grid as a flattened 1D sorted array of length m*n, and binary search it directly using `mid / n` and `mid % n` to map back to row/column.

---

### 5. Sqrt(x)

**Problem:** Given a non-negative integer x, compute and return the integer square root of x — that is, the largest integer whose square is less than or equal to x. You should not use a built-in power or square-root function.

**Example 1:**

```
Input: x = 4
Output: 2
```

**Example 2:**

```
Input: x = 27
Output: 5
Explanation: 5*5 = 25 <= 27, but 6*6 = 36 > 27, so the floor of sqrt(27) is 5.
```

**Constraints:**

- 0 <= x <= 2^31 - 1

**Approach hint:** Binary search the answer between 0 and x (or 0 and 46341), checking `mid*mid` against x to steer the search, taking care to use a wide enough integer type to avoid overflow.

---

### 6. Koko Eating Bananas

**Problem:** Koko has several piles of bananas and h hours before the guards return. Each hour she picks one pile and eats up to k bananas from it (if the pile has fewer than k, she finishes that pile and stops for the hour rather than moving to another pile). Find the minimum integer eating speed k such that she can finish all the piles within h hours.

**Example 1:**

```
Input: piles = [3, 6, 7, 11], h = 8
Output: 4
Explanation: At speed 4, hours needed = ceil(3/4)+ceil(6/4)+ceil(7/4)+ceil(11/4) = 1+2+2+3 = 8.
```

**Example 2:**

```
Input: piles = [30, 11, 23, 4, 20], h = 5
Output: 30
Explanation: With only one hour per pile allowed (5 piles, 5 hours), she must eat each pile's full amount in a single hour, so speed must cover the largest pile.
```

**Constraints:**

- 1 <= piles.length <= 10^4
- piles.length <= h <= 10^9
- 1 <= piles[i] <= 10^9

**Approach hint:** Binary search on the answer (the eating speed k), from 1 to max(piles); for each candidate speed compute total hours needed and shrink the search range based on whether it's within budget.

```
speed: 1 ......... k .......... max(piles)
hours needed:  high            low
                    ^ binary search here for smallest feasible k
```

---

### 7. Capacity to Ship Packages Within D Days

**Problem:** You must ship a sequence of packages (given as weights, in order) using a conveyor belt in exactly D days. Each day you load consecutive packages (in the given order, without reordering) onto the ship up to its weight capacity, then that day ends. Find the minimum ship capacity that allows all packages to be shipped within D days.

**Example 1:**

```
Input: weights = [1,2,3,4,5,6,7,8,9,10], D = 5
Output: 15
Explanation: Split as [1,2,3,4,5],[6,7],[8],[9],[10] using capacity 15.
```

**Example 2:**

```
Input: weights = [3,2,2,4,1,4], D = 3
Output: 6
Explanation: Split as [3,2],[2,4],[1,4].
```

**Constraints:**

- 1 <= D <= weights.length <= 5*10^4
- 1 <= weights[i] <= 500

**Approach hint:** Binary search the answer (ship capacity) between max(weights) and sum(weights); simulate a greedy day-by-day loading to check if a given capacity needs at most D days.

---

### 8. Find Minimum In Rotated Sorted Array

**Problem:** An array that was originally sorted in ascending order with unique values has been rotated at some unknown pivot. Find the minimum element in this rotated array in O(log n) time.

**Example 1:**

```
Input: nums = [4, 5, 6, 7, 0, 1, 2]
Output: 0
```

**Example 2:**

```
Input: nums = [11, 13, 15, 17]
Output: 11
Explanation: The array wasn't actually rotated (or rotated a full cycle), so the minimum is the first element.
```

**Constraints:**

- 1 <= nums.length <= 5000
- All values unique.
- Array is a rotation of some ascending sorted array.

**Approach hint:** Modified binary search — compare `nums[mid]` to `nums[hi]`; if `nums[mid] > nums[hi]` the minimum lies to the right of mid, otherwise it lies at or before mid.

```
[4, 5, 6, 7, 0, 1, 2]
             ^ pivot: rotation point, minimum is here
```

---

### 9. Search In Rotated Sorted Array

**Problem:** You are given a rotated version of an ascending sorted array with all unique values, plus a target. Find the index of the target in O(log n) time, or return -1 if it isn't present.

**Example 1:**

```
Input: nums = [4,5,6,7,0,1,2], target = 0
Output: 4
```

**Example 2:**

```
Input: nums = [4,5,6,7,0,1,2], target = 3
Output: -1
```

**Constraints:**

- 1 <= nums.length <= 5000
- All values unique.
- Array is a rotation of an ascending sorted array.

**Approach hint:** Modified binary search: at each step determine which half (left of mid or right of mid) is properly sorted, then check whether the target falls in that sorted half's range to decide which side to continue searching.

---

### 10. Search In Rotated Sorted Array II

**Problem:** Same setup as searching in a rotated sorted array, except the array may now contain duplicate values. Given the rotated array and a target, determine whether the target exists in the array (return true/false).

**Example 1:**

```
Input: nums = [2,5,6,0,0,1,2], target = 0
Output: true
```

**Example 2:**

```
Input: nums = [2,5,6,0,0,1,2], target = 3
Output: false
```

**Constraints:**

- 1 <= nums.length <= 5000
- Array is a rotation of a non-decreasing sorted array (duplicates allowed).

**Approach hint:** Same rotated binary search idea as the unique-values version, but when `nums[lo] == nums[mid] == nums[hi]` you can't tell which side is sorted, so just shrink the window by incrementing `lo` and decrementing `hi` in that ambiguous case (worst case degrades to O(n)).

---

### 11. Time Based Key Value Store

**Problem:** Design a key-value store that supports storing multiple values for the same key at different timestamps, and retrieving the value for a key at (or just before) a given timestamp. Implement `set(key, value, timestamp)` which stores the value at that timestamp (timestamps for a given key are given in strictly increasing order), and `get(key, timestamp)` which returns the value that was set for that key with the largest timestamp less than or equal to the given timestamp, or an empty string if none exists.

**Example 1:**

```
Input:
set("temp", "70", 1)
get("temp", 1)   -> "70"
get("temp", 3)   -> "70"   (latest set at or before time 3 is still "70" from time 1)
set("temp", "75", 4)
get("temp", 4)   -> "75"
get("temp", 5)   -> "75"
```

**Example 2:**

```
Input:
get("missing_key", 10) -> ""
Explanation: No values have ever been set for this key.
```

**Constraints:**

- 1 <= key.length, value.length <= 100
- 1 <= timestamp <= 10^7
- set calls for the same key use strictly increasing timestamps.
- At most 2*10^5 total calls.

**Approach hint:** Store a list of (timestamp, value) pairs per key (a hash map of key -> list); since timestamps are inserted in increasing order, binary search that list for the largest timestamp <= the query timestamp.

---

### 12. Split Array Largest Sum

**Problem:** Given an array of non-negative integers and an integer k, split the array into k non-empty contiguous subarrays so as to minimize the largest sum among these k subarrays. Return that minimized largest sum.

**Example 1:**

```
Input: nums = [7,2,5,10,8], k = 2
Output: 18
Explanation: Best split is [7,2,5] and [10,8], with sums 14 and 18; the max is 18, and no split does better.
```

**Example 2:**

```
Input: nums = [1,2,3,4,5], k = 2
Output: 9
Explanation: Split as [1,2,3] and [4,5], with sums 6 and 9; the max is 9, which is optimal (e.g. [1,2,3,4] and [5] would give a worse max of 10).
```

**Constraints:**

- 1 <= nums.length <= 1000
- 0 <= nums[i] <= 10^6
- 1 <= k <= min(50, nums.length)

**Approach hint:** Binary search on the answer (the candidate "largest subarray sum"), between max(nums) and sum(nums); use a greedy pass that counts how many subarrays are needed to keep every subarray sum <= the candidate, adjusting the search bound based on whether that count exceeds k.

---

### 13. Median of Two Sorted Arrays

**Problem:** You are given two sorted arrays of possibly different sizes. Find the median of the combined set of all their elements, in better than linear (ideally logarithmic) time without fully merging the arrays.

**Example 1:**

```
Input: nums1 = [1, 3], nums2 = [2]
Output: 2.0
Explanation: Merged sorted array is [1,2,3]; median is the middle value, 2.
```

**Example 2:**

```
Input: nums1 = [1, 2], nums2 = [3, 4]
Output: 2.5
Explanation: Merged sorted array is [1,2,3,4]; median is the average of the two middle values, (2+3)/2.
```

**Constraints:**

- 0 <= nums1.length, nums2.length (not both zero)
- Total combined length up to about 2000 (classic constraint; can be larger)
- Arrays are each individually sorted ascending.

**Approach hint:** Binary search on the smaller array to choose a partition point, mirror the corresponding partition in the other array so that the left portions together hold exactly half the total elements, and check that the boundary values satisfy the "everything on the left is <= everything on the right" property.

---

### 14. Find in Mountain Array

**Problem:** You are given a "mountain array" — one that strictly increases to a single peak and then strictly decreases — accessible only through an API `get(index)` (you cannot see the whole array directly, and calls are limited/costly). Given a target, return the index of the target within the array if present, otherwise -1.

**Example 1:**

```
Input: mountainArr = [1,2,3,4,5,3,1], target = 3
Output: 2
Explanation: 3 first appears at index 2 (on the ascending side); that is the answer since it's the leftmost/any valid match convention used.
```

**Example 2:**

```
Input: mountainArr = [0,1,2,4,2,1], target = 3
Output: -1
Explanation: 3 never appears anywhere in the array.
```

**Constraints:**

- 3 <= mountainArr.length <= 10^4
- The number of calls to get(index) is limited (typically around 100), rewarding an O(log n) solution.
- Array strictly increases then strictly decreases (single peak).

**Approach hint:** Three binary searches: first find the peak index using a binary search that compares `get(mid)` to `get(mid+1)`, then binary search the strictly increasing left half for the target, and if not found there, binary search the strictly decreasing right half (with reversed comparison logic).

```
values
  ^        peak
  |       /  \
  |      /    \
  |     /      \
  |    /        \
  +---------------------> index
   increasing | decreasing
```

---

## Linked List (14)

### 1. Reverse Linked List

**Problem:** Given the head of a singly linked list, reverse the list in place and return the new head (so the last node becomes the first, and every pointer direction is flipped).

**Example 1:**

```
Input:  1 -> 2 -> 3 -> 4 -> 5 -> null
Output: 5 -> 4 -> 3 -> 2 -> 1 -> null
```

**Example 2:**

```
Input:  1 -> 2 -> null
Output: 2 -> 1 -> null
```

**Example 3:**

```
Input:  (empty list) null
Output: null
```

**Constraints:**

- 0 <= number of nodes <= 5000
- Node values within a typical 32-bit integer range.

**Approach hint:** Iteratively walk the list with `prev`/`curr` pointers, redirecting each node's `next` pointer to `prev` before advancing (or solve recursively by reversing the rest of the list first and then fixing the tail's pointer).

```
Before:  null <- 1    2 -> 3 -> 4 -> null
                 prev curr

After one step:
         null <- 1 <- 2    3 -> 4 -> null
                      prev curr
```

---

### 2. Reorder List

**Problem:** Given the head of a singly linked list L0 -> L1 -> ... -> Ln, rearrange it in place into the order L0 -> Ln -> L1 -> Ln-1 -> L2 -> Ln-2 -> ... You must do this by rewiring existing nodes, not by creating new nodes or simply copying values.

**Example 1:**

```
Input:  1 -> 2 -> 3 -> 4 -> null
Output: 1 -> 4 -> 2 -> 3 -> null
```

**Example 2:**

```
Input:  1 -> 2 -> 3 -> 4 -> 5 -> null
Output: 1 -> 5 -> 2 -> 4 -> 3 -> null
```

**Constraints:**

- 1 <= number of nodes <= 5*10^4
- Node values in a typical integer range.

**Approach hint:** Find the middle with slow/fast pointers, reverse the second half of the list, then merge (zip) the first half and reversed second half together node by node.

```
Original:      1 -> 2 -> 3 -> 4 -> 5
Split at mid:  1 -> 2 -> 3      5 -> 4  (second half reversed)
Zipped:        1 -> 5 -> 2 -> 4 -> 3
```

---

### 3. Merge Two Sorted Lists

**Problem:** You are given the heads of two linked lists, each already sorted in ascending order. Merge them into a single sorted linked list by splicing together the nodes from the two input lists, and return the head of the merged list.

**Example 1:**

```
Input:  list1 = 1 -> 2 -> 4 -> null
        list2 = 1 -> 3 -> 4 -> null
Output: 1 -> 1 -> 2 -> 3 -> 4 -> 4 -> null
```

**Example 2:**

```
Input:  list1 = null
        list2 = 0 -> null
Output: 0 -> null
```

**Constraints:**

- 0 <= number of nodes in each list <= 50
- Both lists individually sorted in non-decreasing order.

**Approach hint:** Use a dummy head node and a tail pointer; repeatedly compare the current fronts of both lists and attach the smaller one, then attach whichever list still has remaining nodes at the end.

```
list1: 1 -> 2 -> 4
list2: 1 -> 3 -> 4
merged (dummy) -> 1 -> 1 -> 2 -> 3 -> 4 -> 4
```

---

### 4. Linked List Cycle

**Problem:** Given the head of a linked list, determine whether the list contains a cycle — that is, whether some node's `next` pointer eventually loops back to a previously visited node instead of ending at null.

**Example 1:**

```
Input:
3 -> 2 -> 0 -> 4
     ^         |
     +---------+
Output: true
Explanation: Node 4 points back to node 2, forming a loop.
```

**Example 2:**

```
Input: 1 -> 2 -> null
Output: false
```

**Constraints:**

- 0 <= number of nodes <= 10^4
- At most one cycle may exist, formed by some node's next pointer pointing to an earlier node.

**Approach hint:** Floyd's tortoise-and-hare — advance a slow pointer one step and a fast pointer two steps at a time; if they ever meet, there is a cycle, and if fast reaches null there is none.

---

### 5. Remove Nth Node From End of List

**Problem:** Given the head of a linked list, remove the n-th node counting from the end of the list (so n=1 removes the last node) and return the head of the resulting list. Aim to do this in a single pass.

**Example 1:**

```
Input:  1 -> 2 -> 3 -> 4 -> 5 -> null, n = 2
Output: 1 -> 2 -> 3 -> 5 -> null
Explanation: The 2nd node from the end (value 4) is removed.
```

**Example 2:**

```
Input:  1 -> null, n = 1
Output: null
```

**Constraints:**

- 1 <= number of nodes <= 30
- 1 <= n <= number of nodes

**Approach hint:** Two-pointer technique — advance a lead pointer n steps ahead first, then move both lead and a trail pointer together until lead reaches the end; the trail pointer will then sit just before the node to remove. A dummy head simplifies removing the actual head node.

```
1 -> 2 -> 3 -> 4 -> 5 -> null
          ^         ^
        trail      lead (n=2 ahead), then both move together
```

---

### 6. Copy List With Random Pointer

**Problem:** You are given a linked list where each node has a `next` pointer as usual, plus an additional `random` pointer that can point to any node in the list (or to null). Produce a completely independent deep copy of this list, correctly replicating both the `next` and `random` links.

**Example 1:**

```
Input: 
  Node A (random -> C)
  Node B (random -> A)
  Node C (random -> C)
  List order: A -> B -> C -> null
Output: A fully separate copy A' -> B' -> C' -> null,
        where A'.random -> C', B'.random -> A', C'.random -> C'
```

**Example 2:**

```
Input: single node X with random -> X (points to itself), next -> null
Output: single copied node X' with random -> X', next -> null
```

**Constraints:**

- 0 <= number of nodes <= 1000
- Each random pointer points to some node in the list or is null.

**Approach hint:** Either use a hash map from original node to its copy (two passes: create copies, then wire next/random using the map), or the O(1) extra space trick of interleaving each copy node directly after its original in the same list before splitting the two lists apart.

```
Original interleaved trick:
A -> A' -> B -> B' -> C -> C' -> null
(A'.random derived from A.random.next, then lists are split apart)
```

---

### 7. Add Two Numbers

**Problem:** Two non-negative integers are represented as linked lists where each node holds a single digit, and the digits are stored in reverse order (the ones digit is the head node). Add the two numbers together and return the sum as a linked list in the same reversed-digit format.

**Example 1:**

```
Input:  l1 = 2 -> 4 -> 3 -> null   (represents 342)
        l2 = 5 -> 6 -> 4 -> null   (represents 465)
Output: 7 -> 0 -> 8 -> null        (represents 807, since 342 + 465 = 807)
```

**Example 2:**

```
Input:  l1 = 9 -> 9 -> null   (99)
        l2 = 1 -> null        (1)
Output: 0 -> 0 -> 1 -> null   (100)
```

**Constraints:**

- 1 <= number of nodes in each list <= 100
- 0 <= digit value <= 9 (no leading zero except a single zero node)

**Approach hint:** Simulate elementary-school addition: walk both lists simultaneously, summing corresponding digits plus a carry, creating a new result node for each digit, and appending one extra node if a carry remains after both lists are exhausted.

---

### 8. Find The Duplicate Number

**Problem:** Given an array of n+1 integers where each value lies between 1 and n inclusive, there must be at least one repeated value. Find one such duplicate value without modifying the array and using only O(1) extra space.

**Example 1:**

```
Input: nums = [1, 3, 4, 2, 2]
Output: 2
```

**Example 2:**

```
Input: nums = [3, 1, 3, 4, 2]
Output: 3
```

**Constraints:**

- 1 <= n <= 10^5, array length n+1
- Every value is between 1 and n inclusive.
- At least one value repeats (may repeat more than once, or multiple different values may repeat).

**Approach hint:** Treat the array as an implicit linked list where index i points to index nums[i]; the duplicate creates a cycle, so run Floyd's cycle detection (slow/fast pointers) followed by the standard cycle-entry-point-finding phase to locate the duplicate value.

---

### 9. Reverse Linked List II

**Problem:** Given the head of a singly linked list and two positions, left and right (1-indexed), reverse only the segment of the list from position left to position right, leaving the rest of the list unchanged, and return the head.

**Example 1:**

```
Input:  1 -> 2 -> 3 -> 4 -> 5 -> null, left = 2, right = 4
Output: 1 -> 4 -> 3 -> 2 -> 5 -> null
```

**Example 2:**

```
Input:  5 -> null, left = 1, right = 1
Output: 5 -> null
Explanation: Reversing a single-node segment changes nothing.
```

**Constraints:**

- 1 <= number of nodes <= 500
- 1 <= left <= right <= number of nodes

**Approach hint:** Walk to the node just before position `left` (using a dummy head to handle left=1 cleanly), then repeatedly move the node right after that point to the front of the sublist ("insertion at head" technique) exactly (right - left) times.

```
Before:  1 -> 2 -> 3 -> 4 -> 5
              [-- reverse this segment --]
After:   1 -> 4 -> 3 -> 2 -> 5
```

---

### 10. Design Circular Queue

**Problem:** Design a fixed-capacity circular queue (a ring buffer following FIFO order) supporting: `enQueue(value)` to insert if not full, `deQueue()` to remove the front element if not empty, `Front()` / `Rear()` to peek at the front/rear elements, and `isEmpty()` / `isFull()` status checks. Wrapping around the fixed-size buffer should reuse freed slots instead of needing to shift elements.

**Example 1:**

```
Input:
CircularQueue(3)
enQueue(1) -> true      queue: [1]
enQueue(2) -> true      queue: [1,2]
enQueue(3) -> true      queue: [1,2,3]
enQueue(4) -> false     (queue is full, capacity 3)
Rear()     -> 3
isFull()   -> true
deQueue()  -> true      queue: [2,3]
enQueue(4) -> true      queue: [2,3,4]
Rear()     -> 4
```

**Constraints:**

- 1 <= capacity <= 1000
- At most 3000 total operation calls.

**Approach hint:** Can be implemented with a fixed-size array plus head index and count (or head/tail indices), using modulo arithmetic to wrap indices around; alternatively implementable with a circular doubly linked list of fixed max size.

```
Ring buffer of size 5, head=1, count=3:
index:  0    1    2    3    4
value: [ ] [ 2 ] [ 3 ] [ 4 ] [ ]
         ^head          ^ next enqueue slot (tail)
```

---

### 11. LRU Cache

**Problem:** Design a Least Recently Used (LRU) cache with a fixed capacity. It should support `get(key)` returning the value (or -1 if absent) while marking the key as recently used, and `put(key, value)` inserting or updating a value, evicting the least recently used entry if the cache is full and a new key needs to be inserted. Both operations should run in O(1) average time.

**Example 1:**

```
Input:
LRUCache(2)
put(1, 1)        cache (MRU->LRU): [1]
put(2, 2)        cache: [2,1]
get(1) -> 1      cache: [1,2]   (1 becomes most recently used)
put(3, 3)        evicts key 2 (least recently used); cache: [3,1]
get(2) -> -1     (evicted)
put(4, 4)        evicts key 1; cache: [4,3]
get(1) -> -1
get(3) -> 3
get(4) -> 4
```

**Constraints:**

- 1 <= capacity <= 3000
- 0 <= key, value <= 10^4
- Up to 2*10^5 total calls.

**Approach hint:** Combine a hash map (key -> node) with a doubly linked list ordered by recency; on access, unlink and move the node to the front (most-recently-used end), and on overflow, evict the node at the back (least-recently-used end).

```
MRU  head <-> [k1] <-> [k2] <-> [k3] <-> tail  LRU
                                    ^ evict this one when full
```

---

### 12. LFU Cache

**Problem:** Design a Least Frequently Used (LFU) cache with fixed capacity. It supports `get(key)` and `put(key, value)` similar to LRU, but evicts the entry with the smallest use frequency when the cache is full; if multiple entries tie for smallest frequency, evict the least recently used among those. Every successful get or put on a key increases that key's use count by one. Aim for O(1) average time per operation.

**Example 1:**

```
Input:
LFUCache(2)
put(1, 1)      freq{1:1}
put(2, 2)      freq{1:1, 2:1}
get(1) -> 1    freq{1:2, 2:1}
put(3, 3)      cache full; key 2 has lowest freq (1), so it's evicted; freq{1:2, 3:1}
get(2) -> -1
get(3) -> 3    freq{1:2, 3:2}
put(4, 4)      key1 and key3 tie at freq 2; key1 was used less recently, so key1 is evicted
get(1) -> -1
get(3) -> 3
get(4) -> 4
```

**Constraints:**

- 1 <= capacity <= 10^4
- 0 <= key, value <= 10^9
- Up to 2*10^5 total calls.

**Approach hint:** Maintain a hash map from key to (value, frequency), plus a hash map from frequency to a doubly linked list of keys at that frequency (ordered by recency), and track the current minimum frequency for O(1) eviction lookup.

---

### 13. Merge K Sorted Lists

**Problem:** You are given an array of k linked lists, each already sorted in ascending order. Merge all of them into a single sorted linked list and return its head.

**Example 1:**

```
Input: lists = [1->4->5, 1->3->4, 2->6]
Output: 1 -> 1 -> 2 -> 3 -> 4 -> 4 -> 5 -> 6 -> null
```

**Example 2:**

```
Input: lists = []
Output: null
```

**Constraints:**

- 0 <= k <= 10^4
- 0 <= length of each list <= 500
- Total number of nodes up to 10^4

**Approach hint:** Use a min-heap (priority queue) holding the front node of each list, repeatedly popping the smallest and pushing its successor; alternatively merge lists pairwise in a divide-and-conquer fashion using the two-list merge routine, which gives O(N log k) overall.

```
Heads:  [1,4,5]  [1,3,4]  [2,6]
Min-heap picks smallest head each time -> 1,1,2,3,4,4,5,6
```

---

### 14. Reverse Nodes In K Group

**Problem:** Given the head of a linked list, reverse the nodes of the list in groups of k, and return the resulting head. If the number of remaining nodes in the final group is less than k, leave that final group as-is (unreversed).

**Example 1:**

```
Input:  1 -> 2 -> 3 -> 4 -> 5 -> null, k = 2
Output: 2 -> 1 -> 4 -> 3 -> 5 -> null
Explanation: Groups [1,2] and [3,4] get reversed; the leftover [5] (fewer than k nodes) stays as is.
```

**Example 2:**

```
Input:  1 -> 2 -> 3 -> 4 -> 5 -> null, k = 3
Output: 3 -> 2 -> 1 -> 4 -> 5 -> null
Explanation: [1,2,3] is reversed; the leftover [4,5] has fewer than 3 nodes so it's left unchanged.
```

**Constraints:**

- 1 <= number of nodes <= 5000
- 1 <= k <= number of nodes
- You should not simply swap node values; the actual nodes must be relinked.

**Approach hint:** First check that at least k nodes remain from the current position (otherwise stop and leave the rest untouched), then reverse exactly k nodes in place (same technique as basic list reversal), and recursively/iteratively connect the reversed segment's tail to the result of processing the rest of the list.

```
Before:  1 -> 2 -> 3 -> 4 -> 5      (k=2)
Group1 reversed:  2 -> 1 -+
Group2 reversed:          +-> 4 -> 3 -+
Leftover (<k) kept:                   +-> 5
Result:  2 -> 1 -> 4 -> 3 -> 5
```

---

## Trees (23)

### 1. Binary Tree Inorder Traversal

**Problem:** Given the root of a binary tree, return the values of its nodes visited in inorder order (left subtree, then current node, then right subtree). You may return the values as a list, computed either recursively or iteratively.

**Example 1:**

```
Input: root = [1, null, 2, 3]   (1 has right child 2, 2 has left child 3)
Output: [1, 3, 2]
```

```
    1
     \
      2
     /
    3
```

**Example 2:**

```
Input: root = []
Output: []
```

**Constraints:**

- The number of nodes is in the range 0 to 100.
- Node values fit in a standard 32-bit signed integer.

**Approach hint:** Recursive DFS (left, node, right), or iterative with an explicit stack simulating recursion.

---

### 2. Lowest Common Ancestor of a Binary Search Tree

**Problem:** Given the root of a binary search tree and two nodes p and q that both exist in the tree, find their lowest common ancestor — the deepest node that has both p and q as descendants (a node can be its own descendant).

**Example 1:**

```
        6
       / \
      2   8
     / \ / \
    0  4 7  9
      / \
     3   5
Input: p = 2, q = 8
Output: 6
Explanation: 6 is the split point where p and q diverge into different subtrees.
```

**Example 2:**

```
Input: p = 2, q = 4  (same tree as above)
Output: 2
Explanation: 2 is an ancestor of 4, and a node is allowed to be its own ancestor.
```

**Constraints:**

- Number of nodes ranges from 2 to 10^5.
- All node values are unique.
- p and q are guaranteed to exist in the tree and are different nodes.

**Approach hint:** Use the BST ordering property — walk down from the root, going left if both values are smaller than the current node, right if both are larger, and stopping at the first node where they split.

---

### 3. Binary Tree Preorder Traversal

**Problem:** Given the root of a binary tree, return the values visited in preorder (current node first, then left subtree, then right subtree).

**Example 1:**

```
Input: root = [1, null, 2, 3]
Output: [1, 2, 3]
```

```
    1
     \
      2
     /
    3
```

**Example 2:**

```
Input: root = [5, 4, 6]
Output: [5, 4, 6]
```

**Constraints:**

- Number of nodes is between 0 and 100.
- Node values fit in standard integer range.

**Approach hint:** Recursive DFS visiting (node, left, right), or an iterative stack pushing right child before left child so left is processed first.

---

### 4. Insert into a Binary Search Tree

**Problem:** Given the root of a BST and a new value, insert the value into the tree so the BST property is preserved, and return the root of the modified tree. Any valid resulting tree is acceptable as long as it remains a correct BST.

**Example 1:**

```
Input: root = [4, 2, 7, 1, 3], value = 5
Output: [4, 2, 7, 1, 3, 5]
```

```
Before:        After:
    4              4
   / \            / \
  2   7          2   7
 / \            / \  /
1   3          1  3 5
```

**Example 2:**

```
Input: root = [], value = 10
Output: [10]
```

**Constraints:**

- Number of nodes is between 0 and 10^4.
- All node values are unique, and the value to insert is not already present.

**Approach hint:** Walk down the tree from the root following BST comparison rules until you reach a null spot, then attach a new node there.

---

### 5. Binary Tree Postorder Traversal

**Problem:** Given the root of a binary tree, return the values visited in postorder (left subtree, then right subtree, then the current node).

**Example 1:**

```
Input: root = [1, null, 2, 3]
Output: [3, 2, 1]
```

```
    1
     \
      2
     /
    3
```

**Example 2:**

```
Input: root = [1, 2, 3]
Output: [2, 3, 1]
```

**Constraints:**

- Number of nodes is between 0 and 100.

**Approach hint:** Recursive DFS visiting (left, right, node); iteratively can be done with two stacks or one stack plus a "last visited" pointer.

---

### 6. Delete Node in a BST

**Problem:** Given the root of a BST and a key value, remove the node with that value from the tree (if it exists) and return the root of the updated BST, keeping the BST property intact. If the key is not found, return the tree unchanged.

**Example 1:**

```
Input: root = [5, 3, 6, 2, 4, null, 7], key = 3
Output: [5, 4, 6, 2, null, null, 7]   (one valid result)
Explanation: Node 3 has two children (2 and 4); it can be replaced by its
inorder successor (4) or predecessor (2).
```

```
Before:            After (one option):
      5                  5
     / \                / \
    3   6              4   6
   / \    \           /     \
  2   4    7         2       7
```

**Example 2:**

```
Input: root = [5, 3, 6, 2, 4, null, 7], key = 8
Output: [5, 3, 6, 2, 4, null, 7]
Explanation: 8 is not in the tree, so nothing changes.
```

**Constraints:**

- Number of nodes is between 0 and 10^4.
- All values are unique.

**Approach hint:** Recursive search to find the node; when found, handle three cases — no children (just remove), one child (splice it up), two children (replace value with successor/predecessor and recursively delete that value from the subtree).

---

### 7. Binary Tree Level Order Traversal

**Problem:** Given the root of a binary tree, return the node values grouped level by level from top to bottom, where each level's values are listed left to right.

**Example 1:**

```
Input: root = [3, 9, 20, null, null, 15, 7]
Output: [[3], [9, 20], [15, 7]]
```

```
        3
       / \
      9  20
        /  \
       15   7
```

**Example 2:**

```
Input: root = [1]
Output: [[1]]
```

**Constraints:**

- Number of nodes is between 0 and 2000.

**Approach hint:** Breadth-first search using a queue, processing one full level (recording its current size) before moving to the next.

---

### 8. Binary Tree Right Side View

**Problem:** Given the root of a binary tree, imagine standing to the right of the tree looking left. Return the values of the nodes you can see, ordered from top to bottom (i.e., the last node encountered at each level).

**Example 1:**

```
Input: root = [1, 2, 3, null, 5, null, 4]
Output: [1, 3, 4]
```

```
       1
      / \
     2   3
      \    \
       5    4
```

**Example 2:**

```
Input: root = [1, null, 3]
Output: [1, 3]
```

**Constraints:**

- Number of nodes is between 0 and 100.

**Approach hint:** BFS level order, keeping only the last node value seen at each level (or DFS right-first, recording the first node seen at each new depth).

---

### 9. Construct Quad Tree

**Problem:** You are given an n x n binary grid (n is a power of two) containing only 0s and 1s. Build a quad-tree representation: each node is either a leaf storing a single value (if its entire region is uniform, all 0s or all 1s) or an internal node with exactly four children representing the top-left, top-right, bottom-left, and bottom-right quadrants, recursively subdivided until each region is uniform.

**Example 1:**

```
Input grid:
[[0, 1],
 [1, 0]]
Output: an internal (non-leaf) node with four leaf children:
  topLeft = leaf(0), topRight = leaf(1),
  bottomLeft = leaf(1), bottomRight = leaf(0)
```

**Example 2:**

```
Input grid:
[[1, 1],
 [1, 1]]
Output: a single leaf node with value 1
Explanation: the whole grid is uniform, so no subdivision is needed.
```

**Constraints:**

- n is a power of 2, with n between 1 and 64.
- Grid values are only 0 or 1.

**Approach hint:** Recursive divide-and-conquer — check if the current quadrant is all the same value; if so make a leaf, otherwise split into 4 sub-quadrants and recurse.

---

### 10. Count Good Nodes In Binary Tree

**Problem:** In a binary tree, a node X is called "good" if, on the path from the root down to X, no ancestor has a value strictly greater than X's value (the root itself always counts as good). Return the total count of good nodes in the tree.

**Example 1:**

```
Input: root = [3, 1, 4, 3, null, 1, 5]
Output: 4
Explanation: Good nodes are 3 (root), 4, 5, and the second 3.
```

```
        3
       / \
      1   4
     /   / \
    3   1   5
```

**Example 2:**

```
Input: root = [1, null, 2]
Output: 2
Explanation: Both 1 and 2 are good since 2 >= 1.
```

**Constraints:**

- Number of nodes is between 1 and 10^5.
- Node values range roughly from -10^4 to 10^4.

**Approach hint:** DFS carrying along the maximum value seen so far on the current path; increment a counter whenever the current node's value is >= that running maximum.

---

### 11. Validate Binary Search Tree

**Problem:** Given the root of a binary tree, determine whether it is a valid binary search tree — meaning for every node, all values in its left subtree are strictly less than the node's value, and all values in its right subtree are strictly greater.

**Example 1:**

```
Input: root = [2, 1, 3]
Output: true
```

```
    2
   / \
  1   3
```

**Example 2:**

```
Input: root = [5, 1, 4, null, null, 3, 6]
Output: false
Explanation: Node 4 sits in the root's right subtree, so every value there
must be strictly greater than 5. But 4 < 5, which violates the BST rule even
though 4's own left/right children (3 and 6) are correctly ordered relative
to 4 itself.
```

**Constraints:**

- Number of nodes is between 1 and 10^4.
- Values fit within a standard 32-bit signed integer range.

**Approach hint:** Recursive DFS passing down a valid (low, high) range for each node, or an inorder traversal checking that values come out strictly increasing.

---

### 12. Kth Smallest Element in a BST

**Problem:** Given the root of a binary search tree and an integer k, return the k-th smallest value stored in the tree (1-indexed).

**Example 1:**

```
Input: root = [3, 1, 4, null, 2], k = 1
Output: 1
```

```
      3
     / \
    1   4
     \
      2
```

**Example 2:**

```
Input: root = [5, 3, 6, 2, 4], k = 3
Output: 4
Explanation: Sorted order is 2, 3, 4, 5, 6, so the 3rd smallest is 4.
```

**Constraints:**

- Number of nodes is between 1 and 10^4.
- 1 <= k <= number of nodes.

**Approach hint:** Inorder traversal produces values in sorted order for a BST — stop early once you've visited the k-th element (iterative with an explicit stack avoids building the whole list).

---

### 13. Construct Binary Tree From Preorder And Inorder Traversal

**Problem:** Given two integer arrays representing the preorder and inorder traversal of the same binary tree (with unique values), reconstruct and return the original binary tree.

**Example 1:**

```
Input: preorder = [3, 9, 20, 15, 7], inorder = [9, 3, 15, 20, 7]
Output: [3, 9, 20, null, null, 15, 7]
```

```
        3
       / \
      9  20
        /  \
       15   7
```

**Example 2:**

```
Input: preorder = [1], inorder = [1]
Output: [1]
```

**Constraints:**

- Number of nodes is between 1 and 3000.
- All values are unique.

**Approach hint:** The first element of preorder is always the root; find that value's position in inorder to split it into left/right subtree ranges, then recurse (use a hash map from value to inorder index for O(1) lookups).

---

### 14. House Robber III

**Problem:** Houses are arranged in a binary tree, where each node holds the amount of money in that house. A thief cannot rob two directly connected houses (a node and its immediate parent or child) on the same night, but can rob any other combination. Determine the maximum total amount that can be robbed.

**Example 1:**

```
Input: root = [3, 2, 3, null, 3, null, 1]
Output: 7
Explanation: Rob the root (3), plus the two grandchildren that are not
directly connected to it or to each other — the "3" that is 2's right child
and the "1" that is 3's right child: 3 + 3 + 1 = 7.
```

```
        3
       / \
      2   3
       \    \
        3    1
```

**Example 2:**

```
Input: root = [3, 4, 5, 1, 3, null, 1]
Output: 9
Explanation: Rob nodes 4 and 5 (the two children of root): 4 + 5 = 9.
```

**Constraints:**

- Number of nodes is between 1 and 10^4.
- Node values range from 0 to 10^4.

**Approach hint:** Tree DP returning a pair of values from each subtree — (best if this node is robbed, best if this node is not robbed) — combined bottom-up via post-order traversal.

---

### 15. Delete Leaves With a Given Value

**Problem:** Given the root of a binary tree and a target integer, repeatedly remove leaf nodes whose value equals the target. This may cause new leaves to appear (because their child was removed), and those should also be removed if they match the target, continuing until no more removals are possible. Return the resulting tree's root.

**Example 1:**

```
Input: root = [1, 2, 3, 2, null, 2, 4], target = 2
Output: [1, null, 3, null, 4]
Explanation: The two leaf nodes valued 2 are removed; afterward node 2 (the
left child of root) becomes a leaf with value 2 and is also removed.
```

```
Before:                 After:
      1                     1
     / \                     \
    2   3                     3
   /   / \                     \
  2   2   4                     4
```

**Example 2:**

```
Input: root = [1, 3, 3, 3, 2], target = 3
Output: [1, 3, null, null, 2]
```

**Constraints:**

- Number of nodes is between 1 and 3000.
- Values range roughly from 1 to 1000.

**Approach hint:** Post-order DFS (process children before the current node) so that after recursively cleaning a subtree, you can check whether the current node has become a target-valued leaf and prune it.

---

### 16. Binary Tree Maximum Path Sum

**Problem:** Given the root of a binary tree, a "path" is any sequence of nodes connected by edges where each node appears at most once, and it does not need to pass through the root. Return the maximum possible sum of node values along any such path.

**Example 1:**

```
Input: root = [1, 2, 3]
Output: 6
Explanation: The path 2 -> 1 -> 3 gives 2 + 1 + 3 = 6.
```

```
    1
   / \
  2   3
```

**Example 2:**

```
Input: root = [-10, 9, 20, null, null, 15, 7]
Output: 42
Explanation: The best path is 15 -> 20 -> 7 = 42, ignoring the negative root.
```

**Constraints:**

- Number of nodes is between 1 and 3 * 10^4.
- Node values roughly range from -1000 to 1000.

**Approach hint:** Recursive DFS where each call returns the best downward-only path sum from that node (clipped at 0 for negative branches), while updating a global maximum that considers combining the node with both its left and right downward sums (a "bend" through the node).

---

### 17. Serialize And Deserialize Binary Tree

**Problem:** Design an algorithm to convert a binary tree into a single string (serialize) and to reconstruct the exact same tree structure and values from that string (deserialize). The format is up to you, as long as round-tripping reproduces the original tree faithfully, including null placements.

**Example 1:**

```
Input: root = [1, 2, 3, null, null, 4, 5]
Serialized (one valid scheme): "1,2,#,#,3,4,#,#,5,#,#"
Deserialize(serialized) -> tree equal to the original
```

```
      1
     / \
    2   3
       / \
      4   5
```

**Example 2:**

```
Input: root = []
Serialized: "#"
Deserialize("#") -> empty tree
```

**Constraints:**

- Number of nodes is between 0 and 10^4.
- Node values fit in a 32-bit signed integer range.

**Approach hint:** Preorder DFS serialization using a sentinel marker (e.g., "#") for null children; deserialize by consuming tokens from the same sequence in the same preorder order, recursively rebuilding left and right subtrees.

---

### 18. Invert Binary Tree

**Problem:** Given the root of a binary tree, swap every node's left and right children throughout the entire tree (a mirror reflection), and return the root of the transformed tree.

**Example 1:**

```
Input: root = [4, 2, 7, 1, 3, 6, 9]
Output: [4, 7, 2, 9, 6, 3, 1]
```

```
Before:              After:
       4                    4
      / \                  / \
     2   7                7   2
    / \ / \              / \ / \
   1  3 6  9            9  6 3  1
```

**Example 2:**

```
Input: root = [2, 1, 3]
Output: [2, 3, 1]
```

**Constraints:**

- Number of nodes is between 0 and 100.

**Approach hint:** Recursive DFS (or BFS) swapping the left and right child pointers at every node.

---

### 19. Maximum Depth of Binary Tree

**Problem:** Given the root of a binary tree, return its maximum depth — the number of nodes along the longest path from the root down to the farthest leaf.

**Example 1:**

```
Input: root = [3, 9, 20, null, null, 15, 7]
Output: 3
```

```
        3
       / \
      9  20
        /  \
       15   7
```

**Example 2:**

```
Input: root = []
Output: 0
```

**Constraints:**

- Number of nodes is between 0 and 10^4.

**Approach hint:** Recursive DFS: depth(node) = 1 + max(depth(left), depth(right)), with depth(null) = 0. Iterative BFS level counting also works.

---

### 20. Diameter of Binary Tree

**Problem:** Given the root of a binary tree, return the length (in number of edges) of the longest path between any two nodes in the tree. This path may or may not pass through the root.

**Example 1:**

```
Input: root = [1, 2, 3, 4, 5]
Output: 3
Explanation: The longest path is 4 -> 2 -> 1 -> 3 (or 5 -> 2 -> 1 -> 3), with 3 edges.
```

```
        1
       / \
      2   3
     / \
    4   5
```

**Example 2:**

```
Input: root = [1, 2]
Output: 1
```

**Constraints:**

- Number of nodes is between 1 and 10^4.

**Approach hint:** Post-order DFS computing each node's height while simultaneously tracking a running maximum of (left height + right height) at every node.

---

### 21. Balanced Binary Tree

**Problem:** Given the root of a binary tree, determine whether it is height-balanced, meaning for every node in the tree, the heights of its left and right subtrees differ by at most 1.

**Example 1:**

```
Input: root = [3, 9, 20, null, null, 15, 7]
Output: true
```

```
        3
       / \
      9  20
        /  \
       15   7
```

**Example 2:**

```
Input: root = [1, 2, 2, 3, 3, null, null, 4, 4]
Output: false
Explanation: The left subtree grows two levels deeper than the right subtree
under node 2, exceeding a height difference of 1.
```

**Constraints:**

- Number of nodes is between 0 and 5000.

**Approach hint:** Bottom-up DFS returning height for each subtree, short-circuiting (returning a sentinel like -1) as soon as an imbalance is detected anywhere, to avoid recomputation.

---

### 22. Same Tree

**Problem:** Given the roots of two binary trees, determine whether they are structurally identical and have the exact same node values at every corresponding position.

**Example 1:**

```
Input: p = [1, 2, 3], q = [1, 2, 3]
Output: true
```

**Example 2:**

```
Input: p = [1, 2], q = [1, null, 2]
Output: false
Explanation: In p, 2 is a left child of 1; in q, 2 is a right child of 1 —
different structure even though the values used are the same.
```

**Constraints:**

- Each tree has between 0 and 100 nodes.

**Approach hint:** Simultaneous recursive DFS on both trees — compare current node values and recurse on both left pairs and right pairs, failing fast on any mismatch or structural difference.

---

### 23. Subtree of Another Tree

**Problem:** Given the roots of two binary trees, root and subRoot, determine whether subRoot exactly matches some subtree of root (a subtree consists of a node and all of its descendants) — same structure and same node values.

**Example 1:**

```
Input: root = [3, 4, 5, 1, 2], subRoot = [4, 1, 2]
Output: true
```

```
Root:            subRoot:
      3               4
     / \             / \
    4   5           1   2
   / \
  1   2
```

**Example 2:**

```
Input: root = [3, 4, 5, 1, 2, null, null, null, null, 0], subRoot = [4, 1, 2]
Output: false
Explanation: root's node 4 subtree has an extra node (0) that subRoot doesn't
have, so it's no longer an exact match.
```

**Constraints:**

- root has between 1 and 2000 nodes; subRoot has between 1 and 1000 nodes.

**Approach hint:** For every node in root, check if the subtree rooted there is identical to subRoot using a "same tree" comparison; do this check at each node via DFS traversal of root.

---

## Tries (4)

### 1. Implement Trie Prefix Tree

**Problem:** Implement a trie (prefix tree) data structure supporting three operations: `insert(word)` to add a word, `search(word)` to check whether an exact word has been inserted, and `startsWith(prefix)` to check whether any inserted word begins with the given prefix.

**Example 1:**

```
Input: insert("apple"); search("apple") -> true; search("app") -> false; startsWith("app") -> true; insert("app"); search("app") -> true
Output: [true, false, true, true]
```

**Example 2:**

```
Input: insert("cat"); startsWith("ca") -> true; startsWith("do") -> false
Output: [true, false]
```

**Constraints:**

- `1 <= word.length, prefix.length <= 2000`
- lowercase English letters only
- up to `3 * 10^4` total calls

**Approach hint:** Each trie node holds an array/map of child pointers (one per possible next letter) and a boolean flag marking "end of word"; `insert` walks/creates nodes letter by letter, `search` walks and checks the end-of-word flag at the final node, and `startsWith` walks and just checks that the path exists.

```
insert("app"), insert("apple")
root -> a -> p -> p*(end) -> l -> e*(end)
```

---

### 2. Design Add And Search Words Data Structure

**Problem:** Design a data structure that supports adding words via `addWord(word)` and searching via `search(word)`, where the search query may contain the wildcard character `.` that can match any single letter. Return whether any previously added word matches the search pattern.

**Example 1:**

```
Input: addWord("bad"); addWord("dad"); addWord("mad"); search("pad") -> false; search("bad") -> true; search(".ad") -> true; search("b..") -> true
Output: [false, true, true, true]
```

**Example 2:**

```
Input: addWord("a"); search(".") -> true; search("a") -> true; search("aa") -> false
Output: [true, true, false]
```

**Constraints:**

- `1 <= word.length <= 25`
- lowercase letters and `.` in search queries
- up to `10^4` calls total

**Approach hint:** Build a trie exactly like Implement Trie, but make `search` a recursive/backtracking function — when a `.` is encountered, try every existing child branch at that node rather than a single fixed letter.

---

### 3. Extra Characters in a String

**Problem:** Given a string `s` and a dictionary of words, split `s` into one or more non-overlapping substrings such that each substring either is present in the dictionary, or is treated as an unmatched "extra" character. Return the minimum possible number of extra (leftover) characters after an optimal split.

**Example 1:**

```
Input: s = "leetscode", dictionary = ["leet","code","leetcode"]
Output: 1
Explanation: Split as "leet" + "s" + "code"; the single character "s" is the only leftover, so the answer is 1.
```

**Example 2:**

```
Input: s = "sayhelloworld", dictionary = ["hello","world"]
Output: 3
Explanation: "say" (3 leftover characters) + "hello" + "world" matched exactly.
```

**Constraints:**

- `1 <= s.length <= 50`
- `1 <= dictionary.length <= 50`
- dictionary words and `s` consist of lowercase letters, all dictionary words distinct

**Approach hint:** Dynamic programming over string positions, `dp[i]` = minimum extra characters for `s[i:]`; at each index either skip the character as "extra" (`dp[i+1] + 1`) or try matching every dictionary word (accelerated by inserting the dictionary into a trie) that starts at index `i` and jump past it with zero extra cost.

---

### 4. Word Search II

**Problem:** Given an `m x n` grid of individual characters and a list of words, find all words from the list that can be formed by tracing a path through adjacent grid cells (horizontally or vertically neighboring, not diagonally), without reusing the same cell twice within a single word's path.

**Example 1:**

```
Input: board = [["o","a","a","n"],
                ["e","t","a","e"],
                ["i","h","k","r"],
                ["i","f","l","v"]],
       words = ["oath","pea","eat","rain"]
Output: ["eat","oath"]
```

**Example 2:**

```
Input: board = [["a","b"],["c","d"]], words = ["abcb"]
Output: []
Explanation: "abcb" would require reusing the cell containing 'b', which isn't allowed.
```

**Constraints:**

- `1 <= m, n <= 12`
- `1 <= words.length <= 3 * 10^4`
- `1 <= words[i].length <= 10`
- board and words consist of lowercase English letters

**Approach hint:** Insert all words into a shared trie, then run DFS/backtracking from every cell in the grid simultaneously following trie edges; whenever the DFS path reaches a trie node flagged as a complete word, record it (and prune finished/dead branches from the trie as you go to speed up remaining searches).

```
Trie built from ["oath","pea","eat","rain"]:
root -> o -> a -> t -> h*
     -> p -> e -> a*
     -> e -> a -> t*
     -> r -> a -> i -> n*
DFS from each board cell follows matching trie edges; hitting a '*' node records a found word.
```

## Heap / Priority Queue (12)

### 1. Kth Largest Element In a Stream

**Problem:** Design a class that maintains a running stream of integers and can efficiently report the k-th largest element in the stream so far, every time a new value is added. The class is initialized with k and an initial array of numbers.

**Example 1:**

```
Input: k = 3, nums = [4,5,8,2]; then add(3), add(5), add(10), add(9), add(4)
Output: 4, 5, 5, 8, 8
Explanation: After each add, the 3rd largest value in the stream so far is returned.
```

**Example 2:**

```
Input: k = 1, nums = []; then add(-3), add(-2), add(-4)
Output: -3, -2, -2
```

**Constraints:**

- 1 <= k <= 10^4
- Total numbers added over the object's lifetime <= 10^4

**Approach hint:** Maintain a min-heap capped at size k — keep only the k largest values seen; whenever a new value comes in, push it and pop the smallest if the heap exceeds size k, so the heap's minimum (top) is always the k-th largest.

---

### 2. Last Stone Weight

**Problem:** You have a collection of stones with given weights. Repeatedly take the two heaviest stones and smash them together: if they're equal weight, both are destroyed; if not, the lighter is destroyed and the heavier one's weight is reduced by the lighter one's weight (and put back into the collection). Continue until at most one stone remains, and return that stone's weight (or 0 if none remain).

**Example 1:**

```
Input: stones = [2,7,4,1,8,1]
Output: 1
Explanation: 7&8 -> 1 remains; 2&4 -> 2 remains; 1&2 -> 1 remains; 1&1 -> 0 remain... final leftover weight is 1.
```

**Example 2:**

```
Input: stones = [1]
Output: 1
```

**Constraints:**

- 1 <= stones.length <= 30
- 1 <= stones[i] <= 1000

**Approach hint:** Use a max-heap (or negate values for a min-heap): repeatedly pop the two largest, push back their difference if nonzero, until 0 or 1 stones remain.

---

### 3. K Closest Points to Origin

**Problem:** Given a list of points in the 2D plane and an integer k, return the k points that are closest to the origin (0,0), using standard Euclidean distance. Any valid order for the k closest points is acceptable.

**Example 1:**

```
Input: points = [[1,3],[-2,2]], k = 1
Output: [[-2,2]]
Explanation: distance(1,3)=sqrt(10), distance(-2,2)=sqrt(8), so (-2,2) is closer.
```

**Example 2:**

```
Input: points = [[3,3],[5,-1],[-2,4]], k = 2
Output: [[3,3],[-2,4]]
```

**Constraints:**

- 1 <= k <= points.length <= 10^4
- -10^4 <= coordinates <= 10^4

**Approach hint:** Use a max-heap of size k keyed by squared distance (avoids sqrt) — push points in, popping the farthest whenever the heap exceeds size k, leaving the k closest at the end.

---

### 4. Kth Largest Element In An Array

**Problem:** Given an unsorted integer array and an integer k, find the k-th largest element in the array — meaning the k-th largest value when the array is sorted in descending order (counting duplicates by position, not distinct values).

**Example 1:**

```
Input: nums = [3,2,1,5,6,4], k = 2
Output: 5
```

**Example 2:**

```
Input: nums = [3,2,3,1,2,4,5,5,6], k = 4
Output: 4
```

**Constraints:**

- 1 <= k <= nums.length <= 10^4
- -10^4 <= nums[i] <= 10^4

**Approach hint:** Maintain a min-heap of size k (push each number, pop the smallest whenever size exceeds k); the heap's remaining minimum is the k-th largest. (Quickselect gives average O(n) as an alternative approach.)

---

### 5. Task Scheduler

**Problem:** Given a list of CPU tasks represented as characters and a non-negative cooldown integer n, determine the minimum number of time units (including idle slots) needed to complete all tasks, given the constraint that the same task type must be separated by at least n units of time (other tasks or idle cycles can fill the gap).

**Example 1:**

```
Input: tasks = ["A","A","A","B","B","B"], n = 2
Output: 8
Explanation: One valid order: A B idle A B idle A B (8 slots total).
```

**Example 2:**

```
Input: tasks = ["A","A","A","B","B","B"], n = 0
Output: 6
Explanation: No cooldown needed, so tasks run back-to-back.
```

**Constraints:**

- 1 <= tasks.length <= 10^4
- 0 <= n <= 100
- Tasks are uppercase English letters.

**Approach hint:** Compute frequency counts and use the formula based on the most frequent task: arrange (maxFreq-1) full cooldown "blocks" of size (n+1), fill with other frequent tasks, then take max(that formula, tasks.length) since ties can eliminate idle slots — a max-heap can also simulate it directly by always scheduling the currently most frequent available task each round.

---

### 6. Design Twitter

**Problem:** Design a simplified Twitter-like system supporting: posting a tweet by a user, following/unfollowing another user, and retrieving the 10 most recent tweet IDs in a user's news feed (their own tweets plus tweets from users they follow), ordered from most to least recent.

**Example 1:**

```
Input: postTweet(1, 5); getNewsFeed(1); follow(1, 2); postTweet(2, 6); getNewsFeed(1); unfollow(1, 2); getNewsFeed(1)
Output: [5]; [6, 5]; [5]
```

**Example 2:**

```
Input: postTweet(7, 100); getNewsFeed(7)
Output: [100]
```

**Constraints:**

- Up to 3*10^4 total calls to all methods.
- A user cannot follow themselves; all user/tweet IDs are positive.

**Approach hint:** Store each user's tweets as a list with a global increasing timestamp; for getNewsFeed, gather the most recent tweets from the user and everyone they follow and use a max-heap (keyed by timestamp) to merge these per-user sorted lists and take the top 10 overall.

---

### 7. Single Threaded CPU

**Problem:** Given a list of tasks, each with an enqueue time and a processing time, simulate a single-core CPU that always executes the available task with the shortest processing time next (ties broken by the smaller original index); the CPU can only start a task once its enqueue time has arrived, and if no task is available it waits idle until the next task arrives. Return the order in which task indices are processed.

**Example 1:**

```
Input: tasks = [[1,2],[2,4],[3,2],[4,1]]  (each is [enqueueTime, processingTime])
Output: [0,2,3,1]
Explanation: At time 1 only task0 is available -> run it (finishes at 3). At time 3, tasks 1 and 2 are available; task2 has shorter processing time -> run it (finishes 5). At time5, task1,3 available; task3 shorter -> run it (finishes 6). Then task1 runs.
```

**Example 2:**

```
Input: tasks = [[7,10],[7,12],[7,5],[7,4],[7,2]]
Output: [4,3,2,0,1]
Explanation: All tasks arrive simultaneously at time 7, so they run purely in order of shortest processing time.
```

**Constraints:**

- 1 <= tasks.length <= 10^5
- 1 <= enqueueTime, processingTime <= 10^9

**Approach hint:** Sort tasks by enqueue time; use a min-heap keyed by (processingTime, originalIndex) for tasks that have "arrived" — advance a simulated clock, pushing newly-arrived tasks into the heap, popping the shortest job to run next, and jumping the clock forward to the next task's arrival time if the heap is empty.

---

### 8. Reorganize String

**Problem:** Given a string of lowercase letters, rearrange its characters so that no two adjacent characters are the same. Return any valid rearrangement, or an empty string / indicate impossibility if no such arrangement exists.

**Example 1:**

```
Input: s = "aab"
Output: "aba"
```

**Example 2:**

```
Input: s = "aaab"
Output: ""
Explanation: 'a' appears 3 times out of 4 characters, too dominant to separate — impossible.
```

**Constraints:**

- 1 <= s.length <= 500
- s consists of lowercase English letters.

**Approach hint:** Count character frequencies and use a max-heap keyed by frequency — repeatedly pop the most frequent character, append it to the result, and hold it aside for one round (so it isn't reused immediately) before pushing it back, ensuring no two identical characters end up adjacent; if at any point the heap is empty but characters remain, it's impossible.

---

### 9. Longest Happy String

**Problem:** Given counts of how many 'a', 'b', and 'c' characters you may use, construct the longest possible string using at most that many of each letter such that no letter appears three times in a row consecutively anywhere in the string. Return any valid longest string (or an empty string if none can be built).

**Example 1:**

```
Input: a = 1, b = 1, c = 7
Output: "ccaccbcc"
Explanation: Uses all 7 c's, spaced so no 3 consecutive identical letters occur, plus the single a and b.
```

**Example 2:**

```
Input: a = 7, b = 1, c = 0
Output: "aabaa"
Explanation: Only a and b available; best achievable length is 5 without three a's in a row.
```

**Constraints:**

- 0 <= a, b, c <= 100

**Approach hint:** Max-heap keyed by remaining count — greedily append the most abundant letter unless the last two characters of the result are already that same letter, in which case take the next-most-abundant letter instead, continuing until the heap is empty or no valid letter can be added.

---

### 10. Car Pooling

**Problem:** You're driving a car with a fixed passenger capacity along a route with only pickups and drop-offs (no other stops). Given a list of trips, each specifying how many passengers to pick up, a start point, and an end point along the route, determine whether it's possible to pick up and drop off all passengers for every trip without ever exceeding the car's capacity.

**Example 1:**

```
Input: trips = [[2,1,5],[3,3,7]], capacity = 4
Output: false
Explanation: Between positions 3 and 5, both trips overlap: 2+3=5 passengers > capacity 4.
```

**Example 2:**

```
Input: trips = [[2,1,5],[3,3,7]], capacity = 5
Output: true
```

**Constraints:**

- 1 <= trips.length <= 1000
- trips[i].length == 3, values are non-negative integers, start < end
- 0 <= capacity <= 10^5

**Approach hint:** Use a min-heap (or sort events) keyed by position to process pickups and drop-offs in order along the route — push (start, +numPassengers) and (end, -numPassengers) events, sort/pop by position, and track a running passenger total, failing if it ever exceeds capacity. (A simple difference-array over positions also works well here.)

---

### 11. Find Median From Data Stream

**Problem:** Design a data structure that supports adding integers one at a time from a stream and, at any point, can efficiently return the median of all numbers added so far.

**Example 1:**

```
Input: addNum(1), addNum(2), findMedian(), addNum(3), findMedian()
Output: 1.5, 2
Explanation: After [1,2], median = (1+2)/2 = 1.5. After [1,2,3], median = 2.
```

**Example 2:**

```
Input: addNum(6), findMedian(), addNum(10), findMedian(), addNum(2), findMedian()
Output: 6, 8, 6
```

**Constraints:**

- Up to 5*10^4 calls to addNum
- -10^5 <= num <= 10^5

**Approach hint:** Maintain two heaps: a max-heap holding the smaller half of numbers and a min-heap holding the larger half, keeping their sizes balanced (differing by at most 1); the median is either the top of the larger-sized heap, or the average of both tops when sizes are equal.

```
stream: 1,2,3
lower(max-heap): [1]      upper(min-heap): [2]
add 3: rebalance -> lower:[1,2] upper:[3]... median = top(lower)=2
```

---

### 12. IPO

**Problem:** You want to maximize your final capital by selecting at most k distinct projects to complete. Each project has a required minimum capital to start and yields a profit when finished; you can only attempt projects you currently have enough capital for, but completed profits add to your capital, potentially unlocking more expensive projects. Choose greedily to maximize total capital after at most k projects, starting from a given initial capital.

**Example 1:**

```
Input: k = 2, w = 0, profits = [1,2,3], capital = [0,1,1]
Output: 4
Explanation: Start with capital 0, only project0 (needs 0) is affordable; complete it, profit 1, capital=1. Now projects1,2 (need 1) are affordable; pick the higher profit one (3), capital=4. Used 2 projects (k=2), stop.
```

**Example 2:**

```
Input: k = 3, w = 0, profits = [1,2,3], capital = [0,1,2]
Output: 6
Explanation: Complete all three projects in order of affordability: profit 1 (capital 1), profit 2 (capital 3), profit 3 (capital 6).
```

**Constraints:**

- 1 <= k <= 10^5
- 0 <= w <= 10^9
- profits.length == capital.length <= 10^5

**Approach hint:** Use two heaps: a min-heap of projects sorted by required capital (to find newly-affordable ones as capital grows) and a max-heap of profits among currently-affordable projects — at each of the k rounds, push all newly-affordable projects into the max-heap, then pop the highest profit one and add it to capital.

## Backtracking (16)

### 1. Sum of All Subsets XOR Total

**Problem:** You're given an array of integers. For every possible subset of the array (including the empty subset), compute the XOR of all elements in that subset (the empty subset's XOR is 0). Return the sum of all these subset-XOR values across every subset.

**Example 1:**

```
Input: nums = [1,3]
Output: 6
Explanation: Subsets: {} -> 0, {1} -> 1, {3} -> 3, {1,3} -> 1^3 = 2. Sum = 0+1+3+2 = 6.
```

**Example 2:**

```
Input: nums = [5,1,6]
Output: 28
Explanation: All 8 subsets' XOR values sum to 28.
```

**Constraints:**

- 1 <= nums.length <= 12
- 1 <= nums[i] <= 20

**Approach hint:** Simple backtracking/DFS that at each index either includes or excludes the element, tracking a running XOR, and adds the running XOR to a total sum at every leaf (there's also an O(n) bit-trick shortcut, but brute-force recursion is the intended pattern here).

```
            {}(xor=0)
           /          \
      incl 1        excl 1
       xor=1          xor=0
      /    \          /    \
   incl3  excl3    incl3  excl3
   xor=2  xor=1    xor=3  xor=0
```

---

### 2. Subsets

**Problem:** Given an array of unique integers, return all possible subsets (the power set). The order of subsets and the order of elements within each subset does not matter, but you should not produce duplicate subsets.

**Example 1:**

```
Input: nums = [1,2,3]
Output: [[],[1],[2],[1,2],[3],[1,3],[2,3],[1,2,3]]
```

**Example 2:**

```
Input: nums = [0]
Output: [[],[0]]
```

**Constraints:**

- 1 <= nums.length <= 10
- All integers are distinct.

**Approach hint:** Backtracking where at each recursive call you either add the current path as a valid subset (since every prefix is a valid subset) and then try including each remaining element one at a time, advancing an index to avoid reordering/duplicating picks.

```
index=0 []
├─ pick 1 -> [1]
│   ├─ pick 2 -> [1,2] -> pick 3 -> [1,2,3]
│   └─ pick 3 -> [1,3]
├─ pick 2 -> [2] -> pick 3 -> [2,3]
└─ pick 3 -> [3]
```

---

### 3. Combination Sum

**Problem:** Given a list of distinct positive integers (candidates) and a target integer, find all unique combinations of candidates that sum to exactly the target. The same candidate number may be reused an unlimited number of times within a combination. Return the combinations without duplicates (regardless of order of numbers within a combination).

**Example 1:**

```
Input: candidates = [2,3,6,7], target = 7
Output: [[2,2,3],[7]]
```

**Example 2:**

```
Input: candidates = [2,3,5], target = 8
Output: [[2,2,2,2],[2,3,3],[3,5]]
```

**Constraints:**

- 1 <= candidates.length <= 30
- 2 <= candidates[i] <= 40
- All candidates are distinct.
- 1 <= target <= 40

**Approach hint:** DFS/backtracking over a start index, at each step choosing to either reuse the current candidate (staying at the same index) or move to the next candidate; prune branches where the running sum exceeds target.

---

### 4. Combination Sum II

**Problem:** Given a collection of integers (candidates) that may contain duplicates and a target integer, find all unique combinations where the numbers sum to the target. Unlike the previous problem, each number in candidates may be used at most once per combination, and the result must not contain duplicate combinations even though the input has duplicate values.

**Example 1:**

```
Input: candidates = [10,1,2,7,6,1,5], target = 8
Output: [[1,1,6],[1,2,5],[1,7],[2,6]]
```

**Example 2:**

```
Input: candidates = [2,5,2,1,2], target = 5
Output: [[1,2,2],[5]]
```

**Constraints:**

- 1 <= candidates.length <= 100
- 1 <= candidates[i] <= 50
- 1 <= target <= 30

**Approach hint:** Sort first, then backtrack advancing the index by one each recursive step (no reuse); at each level of the loop skip over a candidate value if it equals the previous sibling value already tried at that same recursion depth, which prevents duplicate combinations.

---

### 5. Combinations

**Problem:** Given two integers n and k, return all possible combinations of k distinct numbers chosen from the range 1 to n (inclusive). Order within a combination should be increasing, and the set of combinations should contain no duplicates.

**Example 1:**

```
Input: n = 4, k = 2
Output: [[1,2],[1,3],[1,4],[2,3],[2,4],[3,4]]
```

**Example 2:**

```
Input: n = 1, k = 1
Output: [[1]]
```

**Constraints:**

- 1 <= n <= 20
- 1 <= k <= n

**Approach hint:** Backtracking with a start pointer that only moves forward, building a path of length k; you can prune early if the remaining numbers available are fewer than the slots still needed.

---

### 6. Permutations

**Problem:** Given an array of distinct integers, return every possible ordering (permutation) of the array's elements.

**Example 1:**

```
Input: nums = [1,2,3]
Output: [[1,2,3],[1,3,2],[2,1,3],[2,3,1],[3,1,2],[3,2,1]]
```

**Example 2:**

```
Input: nums = [0,1]
Output: [[0,1],[1,0]]
```

**Constraints:**

- 1 <= nums.length <= 6
- All integers are distinct.

**Approach hint:** Backtracking with a "used" boolean array (or by swapping elements in place) — at each recursive level try every not-yet-used element as the next position in the current permutation, and undo the choice after recursing (classic choose/explore/unchoose).

```
[ ] -> choose 1 -> [1, _, _]
         -> choose 2 -> [1,2,_] -> choose 3 -> [1,2,3]
         -> choose 3 -> [1,3,_] -> choose 2 -> [1,3,2]
```

---

### 7. Subsets II

**Problem:** Given an integer array that may contain duplicate values, return all possible subsets (the power set), but this time the output must not contain duplicate subsets even though the input has repeated numbers.

**Example 1:**

```
Input: nums = [1,2,2]
Output: [[],[1],[1,2],[1,2,2],[2],[2,2]]
```

**Example 2:**

```
Input: nums = [4,4,4]
Output: [[],[4],[4,4],[4,4,4]]
```

**Constraints:**

- 1 <= nums.length <= 10
- -10 <= nums[i] <= 10

**Approach hint:** Sort the array first, then do the same include/skip backtracking as Subsets, but inside the "skip" loop over siblings, skip any element equal to the previous one at the same recursion depth to avoid regenerating the same subset.

---

### 8. Permutations II

**Problem:** Given a collection of integers that may contain duplicates, return all unique permutations without any duplicate arrangement appearing twice.

**Example 1:**

```
Input: nums = [1,1,2]
Output: [[1,1,2],[1,2,1],[2,1,1]]
```

**Example 2:**

```
Input: nums = [2,2,1,1]
Output: [[1,1,2,2],[1,2,1,2],[1,2,2,1],[2,1,1,2],[2,1,2,1],[2,2,1,1]]
```

**Constraints:**

- 1 <= nums.length <= 8
- -10 <= nums[i] <= 10

**Approach hint:** Sort the array, use a used[] array, and at each recursive level skip a candidate value if it's equal to the previous candidate value in the same position AND the previous one hasn't been used yet (this is the standard "skip if same value and prev unused" duplicate-permutation guard).

---

### 9. Word Search

**Problem:** Given an m x n grid of letters and a target word, determine whether the word can be constructed by moving from cell to cell where adjacent cells (up, down, left, right — not diagonal) are consecutive letters of the word. The same grid cell cannot be reused within one word's path.

**Example 1:**

```
Input: board = [["A","B","C","E"],
                 ["S","F","C","S"],
                 ["A","D","E","E"]], word = "ABCCED"
Output: true
```

**Example 2:**

```
Input: board = [["A","B","C","E"],
                 ["S","F","C","S"],
                 ["A","D","E","E"]], word = "SEE"
Output: true
```

**Example 3:**

```
Input: board = [["A","B","C","E"],
                 ["S","F","C","S"],
                 ["A","D","E","E"]], word = "ABCB"
Output: false
Explanation: The second "B" would require reusing a cell already used for the first "B".
```

**Constraints:**

- 1 <= board rows, cols <= 6
- 1 <= word.length <= 15

**Approach hint:** DFS/backtracking from every starting cell matching the first letter, marking cells visited temporarily (e.g. swap to a sentinel char) and un-marking on backtrack; prune immediately if the current cell's letter doesn't match the needed character.

---

### 10. Palindrome Partitioning

**Problem:** Given a string, split it into substrings such that every substring in the split is itself a palindrome. Return all possible ways to partition the string this way.

**Example 1:**

```
Input: s = "aab"
Output: [["a","a","b"],["aa","b"]]
```

**Example 2:**

```
Input: s = "a"
Output: [["a"]]
```

**Constraints:**

- 1 <= s.length <= 16
- s consists of lowercase English letters only.

**Approach hint:** Backtracking over cut positions: at each starting index, try every possible end index for the next piece, only recurse further if that piece is a palindrome (checked via two-pointer or precomputed DP table).

```
"aab"
 start=0: try "a"(pal) -> recurse on "ab"
                          start=1: try "a"(pal)-> recurse "b" -> "b"(pal) => ["a","a","b"]
                                   try "ab"(not pal) skip
          try "aa"(pal) -> recurse on "b" -> "b"(pal) => ["aa","b"]
          try "aab"(not pal) skip
```

---

### 11. Letter Combinations of a Phone Number

**Problem:** Given a string of digits from 2-9 (like an old phone keypad), return all possible letter combinations that the digits could represent, using the standard telephone keypad letter mapping (2=abc, 3=def, 4=ghi, 5=jkl, 6=mno, 7=pqrs, 8=tuv, 9=wxyz). Return an empty list if the input string is empty.

**Example 1:**

```
Input: digits = "23"
Output: ["ad","ae","af","bd","be","bf","cd","ce","cf"]
```

**Example 2:**

```
Input: digits = "2"
Output: ["a","b","c"]
```

**Constraints:**

- 0 <= digits.length <= 4
- digits[i] is a digit from '2' to '9'.

**Approach hint:** Backtracking that at recursion depth i picks one letter from the mapping of digits[i], appends it to the current path, recurses to depth i+1, and removes it afterward; base case is when the path length equals digits length.

---

### 12. Matchsticks to Square

**Problem:** You have an array representing the lengths of matchsticks. Determine whether you can arrange all of the matchsticks (using every one, none left over, none broken) to form a perfect square, where each side of the square is composed of one or more matchsticks whose lengths sum to the same value.

**Example 1:**

```
Input: matchsticks = [1,1,2,2,2]
Output: true
Explanation: Sides can be formed as (1,1),(2),(2),(2) — 4 sides each summing to 2.
```

**Example 2:**

```
Input: matchsticks = [3,3,3,3,4]
Output: false
```

**Constraints:**

- 1 <= matchsticks.length <= 15
- 1 <= matchsticks[i] <= 10^8

**Approach hint:** First check total sum divisible by 4 (side length = sum/4), then backtrack assigning each matchstick (sorted descending for better pruning) to one of 4 running side-sum buckets, backing off whenever a bucket's sum would exceed the target side length.

---

### 13. Partition to K Equal Sum Subsets

**Problem:** Given an array of integers and an integer k, determine whether the array can be divided into k non-empty subsets, each having exactly the same sum, using every element exactly once.

**Example 1:**

```
Input: nums = [4,3,2,3,5,2,1], k = 4
Output: true
Explanation: Four subsets of sum 5 each: (5), (1,4), (2,3), (2,3).
```

**Example 2:**

```
Input: nums = [1,2,3,4], k = 3
Output: false
```

**Constraints:**

- 1 <= k <= nums.length <= 16
- 1 <= nums[i] <= 10^4

**Approach hint:** This is a generalization of Matchsticks to Square: verify total sum divisible by k, then backtrack filling k buckets with a target sum each, sorting descending and skipping duplicate/empty-bucket states to prune heavily.

---

### 14. N Queens

**Problem:** Place n queens on an n x n chessboard so that no two queens threaten each other (no two share a row, column, or diagonal). Return all distinct board configurations, each represented as a list of strings where 'Q' marks a queen and '.' marks an empty square.

**Example 1:**

```
Input: n = 4
Output: [
 [".Q..","...Q","Q...","..Q."],
 ["..Q.","Q...","...Q",".Q.."]
]
Explanation: These are the two distinct solutions for a 4x4 board.
```

**Example 2:**

```
Input: n = 1
Output: [["Q"]]
```

**Constraints:**

- 1 <= n <= 9

**Approach hint:** Place one queen per row via backtracking, tracking occupied columns and the two diagonal directions (row-col and row+col) in sets for O(1) conflict checks, backtracking whenever no column is safe.

```
n=4, placing row by row:
row0: Q at col1 -> row1: Q at col3 -> row2: no safe col -> backtrack
row0: Q at col1 -> row1: Q at col3 -> ... eventually finds col assignments [1,3,0,2]
```

---

### 15. N Queens II

**Problem:** Same board and rules as N Queens, but instead of returning the actual configurations, just return the total count of distinct solutions for placing n non-attacking queens on an n x n board.

**Example 1:**

```
Input: n = 4
Output: 2
```

**Example 2:**

```
Input: n = 1
Output: 1
```

**Constraints:**

- 1 <= n <= 9

**Approach hint:** Identical backtracking to N Queens (row-by-row placement with column/diagonal conflict sets), but increment a counter at each complete placement instead of building string boards — saves memory since you don't materialize configurations.

---

### 16. Word Break II

**Problem:** Given a string and a dictionary of words, return all possible ways to insert spaces into the string so that each resulting segment is a word found in the dictionary. Every character of the original string must be used, and dictionary words may be reused.

**Example 1:**

```
Input: s = "catsanddog", wordDict = ["cat","cats","and","sand","dog"]
Output: ["cats and dog","cat sand dog"]
```

**Example 2:**

```
Input: s = "pineapplepenapple", wordDict = ["apple","pen","applepen","pine","pineapple"]
Output: ["pine apple pen apple","pineapple pen apple","pine applepen apple"]
```

**Constraints:**

- 1 <= s.length <= 20
- 1 <= wordDict.length <= 1000
- All dictionary words are non-empty and distinct.

**Approach hint:** Backtracking with memoization — at each starting index, try every dictionary word as a prefix of the remaining suffix, recurse on the rest, and combine; cache the list of valid sentences for each start index so overlapping subproblems aren't recomputed (top-down DP over strings).

---

## Graphs (21)

### 1. Island Perimeter

**Problem:** You are given a rectangular grid made of 0s (water) and 1s (land) that contains exactly one island — a single group of land cells connected horizontally or vertically, with no interior lakes. Compute the total perimeter of that island, where each unit edge of a land cell that touches water or the grid boundary counts as one unit of perimeter.

**Example 1:**

```
Input: grid =
[[0,1,0,0],
 [1,1,1,0],
 [0,1,0,0],
 [1,1,0,0]]
Output: 16
Explanation: Each land cell contributes 4 minus twice the number of land neighbors it shares an edge with.
```

**Example 2:**

```
Input: grid = [[1]]
Output: 4
Explanation: A single land cell has all four sides exposed to water/boundary.
```

**Constraints:**

- Grid dimensions roughly 1 to 100 in each direction.
- Exactly one island exists, with no lakes inside it.
- Cells are either 0 or 1.

**Approach hint:** For every land cell, add 4 to the perimeter then subtract 1 for every adjacent (up/down/left/right) land cell — a single pass over the grid is enough, no traversal/BFS required.

---

### 2. Number of Islands

**Problem:** Given a 2D grid of characters `'1'` (land) and `'0'` (water), count how many islands exist, where an island is a maximal group of land cells connected horizontally or vertically.

**Example 1:**

```
Input:
[["1","1","0","0"],
 ["1","1","0","0"],
 ["0","0","1","0"],
 ["0","0","0","1"]]
Output: 3
```

```
Visual:
█ █ · ·
█ █ · ·
· · █ ·
· · · █
```

**Example 2:**

```
Input:
[["1","0","1"],
 ["0","0","0"],
 ["1","0","1"]]
Output: 4
Explanation: Four separate single-cell islands (diagonals don't count as connected).
```

**Constraints:**

- Grid dimensions roughly up to 300 x 300.
- Each cell is '0' or '1'.

**Approach hint:** Scan every cell; whenever an unvisited '1' is found, flood-fill (BFS or DFS) to mark the entire connected component as visited and increment the island count.

---

### 3. Verifying An Alien Dictionary

**Problem:** In an alien language, the alphabet is some permutation of the 26 lowercase English letters, given to you as a string defining the custom order. Given a list of words, determine whether the words are sorted in lexicographic order according to that alien alphabet.

**Example 1:**

```
Input: words = ["hello","leetcode"], order = "hlabcdefgijkmnopqrstuvwxyz"
Output: true
Explanation: 'h' comes before 'l' in the given order, so "hello" <= "leetcode".
```

**Example 2:**

```
Input: words = ["word","world","row"], order = "worldabcefghijkmnpqstuvxyz"
Output: false
Explanation: Comparing "world" and "row", the letters diverge and "row" is not allowed to come after under this order.
```

**Constraints:**

- 1 to ~100 words, each up to ~20 characters.
- `order` is a permutation of all 26 letters.

**Approach hint:** Build a letter-to-rank map from `order`, then compare each adjacent pair of words letter by letter using those ranks (same idea as normal string comparison, just with a remapped alphabet); also handle the case where one word is a prefix of the previous one.

---

### 4. Max Area of Island

**Problem:** Given a grid of 0s and 1s, find the area (number of cells) of the largest island, where an island is a group of 1s connected horizontally or vertically. Return 0 if there is no island.

**Example 1:**

```
Input:
[[0,0,1,0],
 [0,1,1,0],
 [0,0,0,0],
 [1,1,0,0]]
Output: 3
Explanation: The island in the middle (cells forming an L-shape) has area 3, larger than the 2-cell island at bottom-left.
```

**Example 2:**

```
Input: [[0,0,0],[0,0,0]]
Output: 0
```

**Constraints:**

- Grid dimensions up to roughly 50 x 50.
- Values are 0 or 1.

**Approach hint:** Same flood-fill traversal as Number of Islands, but have each DFS/BFS return the count of cells visited, and keep a running maximum.

---

### 5. Find the Town Judge

**Problem:** In a town of `n` people labeled 1 through `n`, you're given a list of `(a, b)` pairs meaning person `a` trusts person `b`. The town judge, if one exists, is a person trusted by every other person but who trusts nobody themselves. Return the judge's label, or -1 if no such person exists.

**Example 1:**

```
Input: n = 3, trust = [[1,3],[2,3]]
Output: 3
Explanation: Both 1 and 2 trust 3, and 3 trusts no one.
```

**Example 2:**

```
Input: n = 3, trust = [[1,3],[2,3],[3,1]]
Output: -1
Explanation: 3 trusts 1, so 3 cannot be the judge, and no one else qualifies either.
```

**Constraints:**

- 1 <= n <= ~1000.
- 0 <= number of trust pairs <= ~10000.
- No self-trust and no duplicate pairs.

**Approach hint:** Track a net "score" per person: +1 to the trusted person, -1 to the truster; the judge is the unique person with score `n - 1` (trusted by everyone, trusts no one).

---

### 6. Clone Graph

**Problem:** You're given a reference to a node in a connected undirected graph, where each node has a value and a list of neighbor references. Produce a deep copy (clone) of the entire graph, returning the reference to the cloned starting node.

**Example 1:**

```
Input graph (adjacency): 1--2, 1--4, 2--3, 3--4
Output: a structurally identical new graph with all-new node objects
```

**Example 2:**

```
Input: a single node with no neighbors, value 1
Output: a new single node with value 1 and no neighbors
```

**Constraints:**

- Number of nodes roughly 0 to 100.
- Graph is connected, undirected, no repeated edges, no self-loops.

**Approach hint:** DFS or BFS from the start node while keeping a hash map from original node to its clone, so each original node is cloned exactly once and its neighbor list is rebuilt using the map.

---

### 7. Walls And Gates

**Problem:** You have a 2D grid representing a building where each cell is one of: a wall (blocked value), a gate (value 0), or an empty room (represented by a large sentinel "infinity" value). Fill every empty room with the distance to its nearest gate; if a room cannot reach any gate, leave it as infinity.

**Example 1:**

```
Input (INF = 2147483647, -1 = wall, 0 = gate):
[[INF, -1,  0, INF],
 [INF, INF, INF, -1],
 [INF, -1, INF, -1],
 [0,  -1, INF, INF]]

Output:
[[3, -1, 0, 1],
 [2,  2,  1, -1],
 [1, -1,  2, -1],
 [0, -1,  3,  4]]
```

```
Visual (G=gate, #=wall, .=room):
. # G .
. . . #
. # . #
G # . .
```

**Constraints:**

- Grid dimensions up to roughly 100 x 100.
- Multiple gates may exist.

**Approach hint:** Multi-source BFS — enqueue all gates at once with distance 0, then expand outward level by level so each room is first reached via its shortest path.

---

### 8. Rotting Oranges

**Problem:** A grid contains cells that are empty (0), a fresh orange (1), or a rotten orange (2). Every minute, any fresh orange adjacent (up/down/left/right) to a rotten orange becomes rotten too. Return the minimum number of minutes until no fresh orange remains, or -1 if some fresh orange can never rot.

**Example 1:**

```
Input:
[[2,1,1],
 [1,1,0],
 [0,1,1]]
Output: 4
```

**Example 2:**

```
Input: [[0,2]]
Output: 0
Explanation: No fresh oranges exist, so 0 minutes are needed.
```

**Example 3:**

```
Input: [[2,1,1],[0,1,1],[1,0,1]]
Output: -1
Explanation: The orange in the bottom-left corner is isolated by empty cells and can never rot.
```

**Constraints:**

- Grid dimensions up to roughly 10 x 10 typically, larger in stress tests.
- Values are 0, 1, or 2.

**Approach hint:** Multi-source BFS starting from all initially rotten oranges simultaneously; the number of BFS levels processed equals the minutes elapsed, and check at the end whether any fresh orange remains unreached.

---

### 9. Pacific Atlantic Water Flow

**Problem:** Given a matrix of heights representing a terrain, the Pacific Ocean touches the top and left edges and the Atlantic touches the bottom and right edges. Water at a cell can flow to a neighboring cell only if that neighbor's height is less than or equal to the current cell's height. Find all cells from which water can reach both oceans.

**Example 1:**

```
Input:
[[1,2,2,3],
 [3,2,3,4],
 [2,4,5,3],
 [6,7,1,4]]
Output: [[0,3],[1,3],[2,2],[3,0],[3,1]]
Explanation: These are exactly the cells from which water can flow (via non-increasing height steps) to reach both the top/left border and the bottom/right border.
```

**Example 2:**

```
Input: [[1]]
Output: [[0,0]]
Explanation: The single cell touches both oceans trivially.
```

**Constraints:**

- Matrix dimensions up to roughly 200 x 200.
- Heights are non-negative integers.

**Approach hint:** Reverse the flow — run a BFS/DFS from every border cell touching the Pacific, and separately from every border cell touching the Atlantic, moving to neighbors with height greater than or equal to the current cell; the answer is the intersection of the two reachable sets.

---

### 10. Surrounded Regions

**Problem:** Given a board of characters `'X'` and `'O'`, capture (flip to `'X'`) every region of `'O'` cells that is completely surrounded by `'X'` on all sides, meaning it has no connection (via adjacent `'O'`s) to any cell on the border of the board.

**Example 1:**

```
Input:
[["X","X","X","X"],
 ["X","O","O","X"],
 ["X","X","O","X"],
 ["X","O","X","X"]]
Output:
[["X","X","X","X"],
 ["X","X","X","X"],
 ["X","X","X","X"],
 ["X","O","X","X"]]
Explanation: The O's in the middle are fully enclosed and get flipped; the bottom O touches the border and stays.
```

**Example 2:**

```
Input: [["X"]]
Output: [["X"]]
```

**Constraints:**

- Board dimensions up to roughly 200 x 200.

**Approach hint:** Run DFS/BFS from every 'O' on the border, marking all reachable 'O's as "safe"; afterward flip every remaining unmarked 'O' to 'X' since those are the enclosed ones.

---

### 11. Open The Lock

**Problem:** A lock has four rotating wheels, each labeled 0-9 in a cycle, starting at "0000". A single move rotates one wheel by one step in either direction. Given a list of "deadend" combinations that lock the wheel permanently if reached, and a target combination, return the minimum number of moves to reach the target without ever landing on a deadend, or -1 if impossible.

**Example 1:**

```
Input: deadends = ["0201","0101","0102","1212","2002"], target = "0202"
Output: 6
```

**Example 2:**

```
Input: deadends = ["8888"], target = "0009"
Output: 1
Explanation: Turning the last wheel from 0 to 9 (one step backward) reaches the target directly.
```

**Constraints:**

- Deadends list has up to ~500 unique 4-digit strings.
- "0000" is never a deadend unless it's explicitly listed (which would make the answer -1).

**Approach hint:** Model each 4-digit combination as a graph node with 8 possible neighbors (each of 4 wheels turned +1 or -1), then BFS from "0000" to the target while treating deadends as blocked/unvisitable nodes.

---

### 12. Course Schedule

**Problem:** There are `n` courses labeled 0 to n-1 and a list of prerequisite pairs `[a, b]` meaning you must take course `b` before course `a`. Determine whether it's possible to finish all courses given these prerequisites.

**Example 1:**

```
Input: numCourses = 2, prerequisites = [[1,0]]
Output: true
Explanation: Take course 0, then course 1.
```

**Example 2:**

```
Input: numCourses = 2, prerequisites = [[1,0],[0,1]]
Output: false
Explanation: Course 0 needs course 1 and course 1 needs course 0 — a cycle, so it's impossible.
```

**Constraints:**

- 1 <= numCourses <= ~2000.
- 0 <= number of prerequisite pairs <= ~5000.

**Approach hint:** Build a directed graph and detect whether it contains a cycle, either via topological sort (Kahn's algorithm using in-degrees) or DFS with a "currently visiting" recursion-stack marker.

---

### 13. Course Schedule II

**Problem:** Same setup as Course Schedule (n courses, prerequisite pairs `[a, b]` meaning b must precede a), but instead of a yes/no answer, return one valid ordering in which all courses can be completed. If no valid ordering exists, return an empty array.

**Example 1:**

```
Input: numCourses = 4, prerequisites = [[1,0],[2,0],[3,1],[3,2]]
Output: [0,1,2,3]
Explanation: 0 has no prerequisites; 1 and 2 depend on 0; 3 depends on both 1 and 2.
```

**Example 2:**

```
Input: numCourses = 2, prerequisites = [[1,0],[0,1]]
Output: []
Explanation: A cycle makes any ordering impossible.
```

**Constraints:**

- Similar bounds to Course Schedule I.

**Approach hint:** Standard topological sort — Kahn's BFS algorithm (repeatedly remove nodes with in-degree 0) naturally produces a valid order and also detects cycles when fewer than `n` nodes get processed.

---

### 14. Graph Valid Tree

**Problem:** Given `n` nodes labeled 0 to n-1 and a list of undirected edges, determine whether these edges form a valid tree — that is, the graph is fully connected and contains no cycles.

**Example 1:**

```
Input: n = 5, edges = [[0,1],[0,2],[0,3],[1,4]]
Output: true
```

**Example 2:**

```
Input: n = 5, edges = [[0,1],[1,2],[2,3],[1,3],[1,4]]
Output: false
Explanation: The edge 1-3 creates a cycle with 1-2-3.
```

**Constraints:**

- 1 <= n <= ~2000.
- Edges are undirected and given without duplicates.

**Approach hint:** A graph with n nodes is a tree exactly when it has n-1 edges and is fully connected with no cycles — use Union-Find (or BFS/DFS) to check both that exactly n-1 edges exist and that no edge connects two nodes already in the same component.

---

### 15. Course Schedule IV

**Problem:** Given `n` courses and a list of direct prerequisite pairs `[a, b]` (a must be taken before b), along with a list of queries `[u, v]`, answer for each query whether `u` is a prerequisite of `v`, either directly or transitively through a chain of other courses.

**Example 1:**

```
Input: numCourses = 2, prerequisites = [[1,0]], queries = [[0,1],[1,0]]
Output: [false, true]
Explanation: The pair [1,0] means course 1 must be taken before course 0, i.e., 1 is a prerequisite of 0. Query [0,1] asks "is 0 a prereq of 1?" -> false (no such relation holds). Query [1,0] asks "is 1 a prereq of 0?" -> true (stated directly).
```

**Example 2:**

```
Input: numCourses = 3, prerequisites = [[0,1],[1,2]], queries = [[0,2],[2,0]]
Output: [true, false]
Explanation: 0 -> 1 -> 2 makes 0 a transitive prerequisite of 2.
```

**Constraints:**

- n up to ~100, prerequisites and queries each up to a few thousand.
- The prerequisite graph is guaranteed acyclic (a valid DAG).

**Approach hint:** Precompute full transitive-closure reachability, either by running BFS/DFS from every node once, or by processing courses in topological order and OR-ing each node's reachable set into its dependents' sets.

---

### 16. Number of Connected Components In An Undirected Graph

**Problem:** Given `n` nodes labeled 0 to n-1 and a list of undirected edges, count how many separate connected components exist in the graph.

**Example 1:**

```
Input: n = 5, edges = [[0,1],[1,2],[3,4]]
Output: 2
Explanation: {0,1,2} form one component and {3,4} form another.
```

**Example 2:**

```
Input: n = 4, edges = []
Output: 4
Explanation: With no edges, every node is its own isolated component.
```

**Constraints:**

- 1 <= n <= ~2000.
- Edges given without duplicates or self-loops.

**Approach hint:** Union-Find is the cleanest approach — union the two endpoints of every edge, then count the number of distinct root parents remaining (equivalently, DFS/BFS from any unvisited node and count how many traversals are needed to cover all nodes).

---

### 17. Redundant Connection

**Problem:** You start with a tree of `n` nodes (labeled 1 to n) and one extra edge is added, creating exactly one cycle, resulting in `n` edges total. Find the single edge that can be removed so the remaining graph is again a valid tree; if multiple such edges exist, return the one that appears last in the input list.

**Example 1:**

```
Input: edges = [[1,2],[1,3],[2,3]]
Output: [2,3]
Explanation: 1-2 and 1-3 already connect all three nodes; the edge 2-3 closes a cycle and appears last.
```

**Example 2:**

```
Input: edges = [[1,2],[2,3],[3,4],[1,4],[1,5]]
Output: [1,4]
Explanation: Nodes 1-2-3-4 already form a cycle-free path; edge 1-4 is the one that creates the loop and is the later-listed of the offending edges.
```

**Constraints:**

- 3 <= n <= ~1000, exactly n edges given.

**Approach hint:** Process edges in order with Union-Find; the first edge whose two endpoints are already in the same connected component (i.e., union fails) is the redundant one.

---

### 18. Accounts Merge

**Problem:** You're given a list of accounts, each formatted as `[name, email1, email2, ...]`. Two accounts belong to the same person if they share at least one email address (names can repeat across different people, so identity is determined purely by shared emails, and merging can chain transitively). Merge all accounts belonging to the same person into one entry with the name and a sorted list of all their unique emails.

**Example 1:**

```
Input: accounts = [
  ["John","john00@mail.com","john_n@mail.com"],
  ["John","john_n@mail.com","john00@mail.com","john_newyork@mail.com"],
  ["Mary","mary@mail.com"]
]
Output: [
  ["John","john00@mail.com","john_n@mail.com","john_newyork@mail.com"],
  ["Mary","mary@mail.com"]
]
Explanation: The first two "John" accounts share john00@mail.com / john_n@mail.com, so they merge.
```

**Example 2:**

```
Input: accounts = [["Alex","a@mail.com"],["Alex","b@mail.com"]]
Output: [["Alex","a@mail.com"],["Alex","b@mail.com"]]
Explanation: Same name but no shared email means these are two different people, so they stay separate.
```

**Constraints:**

- Up to ~1000 accounts, each with up to ~10 emails.

**Approach hint:** Use Union-Find where each email is a node; union all emails within the same account, then group emails by their root parent and attach the corresponding account's name to each group.

---

### 19. Evaluate Division

**Problem:** You are given a list of variable pairs and corresponding division results, e.g. `a / b = 2.0`, representing equations. You are also given a list of queries `c / d` to evaluate using the given equations (through chains of substitution if needed). Return the result of each query, or -1.0 if it cannot be determined (unknown variables or no connecting path).

**Example 1:**

```
Input: equations = [["a","b"],["b","c"]], values = [2.0,3.0],
       queries = [["a","c"],["b","a"],["a","e"],["x","x"]]
Output: [6.0, 0.5, -1.0, -1.0]
Explanation: a/b=2, b/c=3, so a/c = a/b * b/c = 6.0. "e" and "x" never appear, so those queries can't be resolved (x/x is also -1 since x is unknown).
```

**Example 2:**

```
Input: equations = [["a","b"]], values = [0.5], queries = [["a","b"],["b","a"]]
Output: [0.5, 2.0]
```

**Constraints:**

- Up to a few hundred equations and queries; values are positive reals.

**Approach hint:** Build a weighted directed graph where an edge a->b has weight (a/b) and b->a has weight (b/a), then answer each query with a DFS/BFS between the two variables multiplying edge weights along the path (or use weighted Union-Find for an O(1)-ish amortized version).

---

### 20. Minimum Height Trees

**Problem:** Given a tree with `n` nodes and n-1 undirected edges, find the node or nodes that, if chosen as root, minimize the overall height of the tree. Return all such nodes (there can be at most two).

**Example 1:**

```
Input: n = 4, edges = [[1,0],[1,2],[1,3]]
Output: [1]
Explanation: Rooting at node 1 gives the tree height 1, better than rooting at any leaf.
```

**Example 2:**

```
Input: n = 6, edges = [[3,0],[3,1],[3,2],[3,4],[5,4]]
Output: [3,4]
Explanation: Both node 3 and node 4 are "central enough" to give the same minimal height.
```

**Constraints:**

- 1 <= n <= ~20000.
- The edges are guaranteed to form a valid tree.

**Approach hint:** Repeatedly peel away leaf nodes (nodes with degree 1) layer by layer, similar to topological "onion peeling" — the last one or two nodes remaining are the tree's centroid(s), which are the minimum-height-tree roots.

---

### 21. Word Ladder

**Problem:** Given a starting word, an ending word, and a dictionary (word list), find the length of the shortest transformation sequence from the start word to the end word, where each step changes exactly one letter and every intermediate word (including the end word) must exist in the dictionary. Return 0 if no such sequence exists.

**Example 1:**

```
Input: beginWord = "hit", endWord = "cog", wordList = ["hot","dot","dog","lot","log","cog"]
Output: 5
Explanation: One shortest path is hit -> hot -> dot -> dog -> cog (5 words total, 4 transformations).
```

**Example 2:**

```
Input: beginWord = "hit", endWord = "cog", wordList = ["hot","dot","dog","lot","log"]
Output: 0
Explanation: "cog" is not in the word list, so it's unreachable as an endpoint.
```

**Constraints:**

- Word list has up to ~5000 words, all the same fixed length as beginWord/endWord, lowercase letters only.

**Approach hint:** Treat every word in the list as a graph node connected to any other word differing by exactly one letter, then run BFS from beginWord — since BFS explores level by level, the first time endWord is reached gives the shortest transformation length (generating neighbors by trying every letter substitution at every position, rather than comparing against all words directly, keeps it efficient).

---

## Advanced Graphs (10)

### 1. Path with Minimum Effort

**Problem:** You are given a 2D grid of elevations. You travel from the top-left cell to the bottom-right cell, moving only up/down/left/right between adjacent cells. The "effort" of a route is the maximum absolute elevation difference between any two consecutive cells on that route. Find the minimum possible effort over all valid routes.

**Example 1:**

```
Input: heights =
[[1, 2, 2],
 [3, 8, 2],
 [5, 3, 5]]
Output: 2
Explanation: The route 1 -> 3 -> 5 -> 3 -> 5 down the left/bottom edge has
consecutive differences of 2, 2, 2, 2 — max is 2, better than crossing the 8.
```

**Example 2:**

```
Input: heights = [[1, 2], [3, 4]]
Output: 2
Explanation: Both routes from (0,0) to (1,1) cross a difference of 2 — going
right then down (1 -> 2 -> 4) has consecutive diffs of 1 and 2 (max 2); going
down then right (1 -> 3 -> 4) has consecutive diffs of 2 and 1 (max 2). The
minimum possible effort is therefore 2.
```

**Constraints:**

- Grid dimensions each range from 1 to 100.
- Elevation values range from 0 to 10^6.

**Approach hint:** Binary search on the answer combined with BFS/DFS reachability check, or more directly a Dijkstra-like priority-queue search where the "distance" to a cell is the minimum possible maximum-edge-weight to reach it.

---

### 2. Network Delay Time

**Problem:** There are n network nodes labeled 1 to n. You're given a list of directed travel times between certain node pairs, and a starting node k. A signal is sent from node k; determine the minimum time for the signal to reach all n nodes. If it's impossible for some node to receive the signal, return -1.

**Example 1:**

```
Input: times = [[2,1,1],[2,3,1],[3,4,1]], n = 4, k = 2
Output: 2
Explanation: From node 2, node 1 and node 3 are reached at time 1, and node 4
(via node 3) is reached at time 2. The signal reaches all nodes by time 2.
```

```
    2 --1--> 1
    2 --1--> 3 --1--> 4
```

**Example 2:**

```
Input: times = [[1,2,1]], n = 2, k = 1
Output: 1
```

**Constraints:**

- 1 <= n <= 100
- Edge weights (times) are positive integers.
- No self-loops or duplicate directed edges.

**Approach hint:** Dijkstra's shortest-path algorithm from node k using a min-heap; the answer is the maximum shortest distance among all nodes (or -1 if any node is unreachable).

---

### 3. Min Cost to Connect All Points

**Problem:** Given the coordinates of n points on a 2D plane, connect all points together such that there is exactly one path between any two points (a spanning tree), where the cost of connecting two points is the Manhattan distance between them. Return the minimum total cost to connect all the points.

**Example 1:**

```
Input: points = [[0,0],[2,2],[3,10],[5,2],[7,0]]
Output: 20
```

```
Points plotted (not to scale):
(0,0)   (5,2)  (7,0)
      (2,2)
         (3,10)
Minimum spanning tree connects them via shortest total Manhattan edges.
```

**Example 2:**

```
Input: points = [[3,12],[-2,5],[-4,1]]
Output: 18
```

**Constraints:**

- 1 <= number of points <= 1000.
- Coordinates roughly range from -10^6 to 10^6.

**Approach hint:** Model every pair of points as a weighted edge (Manhattan distance) and build a Minimum Spanning Tree using Prim's algorithm (efficient with a min-heap for dense graphs) or Kruskal's algorithm with Union-Find.

---

### 4. Cheapest Flights Within K Stops

**Problem:** There are n cities connected by directed flights, each with a cost. Given a source city, a destination city, and a maximum number of stops (layovers) k allowed, find the cheapest total price to fly from source to destination using at most k stops. Return -1 if no such route exists.

**Example 1:**

```
Input: n = 4, flights = [[0,1,100],[1,2,100],[2,0,100],[1,3,600],[2,3,200]], src = 0, dst = 3, k = 1
Output: 700
Explanation: With at most 1 stop (at most 2 edges), the route 0 -> 1 -> 3 costs
100 + 600 = 700. The cheaper-looking route 0 -> 1 -> 2 -> 3 (cost 400) uses 2
stops, which exceeds the allowed k = 1, so it is not a valid option.
```

**Example 2:**

```
Input: n = 3, flights = [[0,1,100],[1,2,100],[0,2,500]], src = 0, dst = 2, k = 1
Output: 200
Explanation: Route 0 -> 1 -> 2 uses exactly 1 stop and costs 100 + 100 = 200,
cheaper than the direct 500 flight.
```

**Constraints:**

- 1 <= n <= 100
- 0 <= k <= n - 1
- Flight costs are positive integers.

**Approach hint:** Bellman-Ford style relaxation limited to k+1 rounds (edges), or BFS/Dijkstra variant where state includes the number of stops used so far, since a plain shortest-path algorithm ignores the stop-count constraint.

---

### 5. Reconstruct Itinerary

**Problem:** Given a list of airline tickets, each represented as a departure and arrival airport, reconstruct the itinerary in order starting from "JFK" that uses all the tickets exactly once. If multiple valid itineraries exist, return the one that is lexicographically smallest when read as a sequence of airport codes.

**Example 1:**

```
Input: tickets = [["MUC","LHR"],["JFK","MUC"],["SFO","SJC"],["LHR","SFO"]]
Output: ["JFK","MUC","LHR","SFO","SJC"]
```

```
JFK -> MUC -> LHR -> SFO -> SJC
```

**Example 2:**

```
Input: tickets = [["JFK","SFO"],["JFK","ATL"],["SFO","ATL"],["ATL","JFK"],["ATL","SFO"]]
Output: ["JFK","ATL","JFK","SFO","ATL","SFO"]
Explanation: Another itinerary ["JFK","SFO","ATL","JFK","ATL","SFO"] exists but
is lexicographically larger, so it's not chosen.
```

**Constraints:**

- 1 <= number of tickets <= 300.
- All airports are given as three-character uppercase codes.
- It is guaranteed that at least one valid itinerary exists using all tickets.

**Approach hint:** Hierholzer's algorithm for finding an Eulerian path — greedily traverse edges in sorted order using a min-heap/sorted adjacency list per node, and build the route via post-order backtracking (append node to result after exhausting its outgoing edges, then reverse).

---

### 6. Swim In Rising Water

**Problem:** You're given an n x n grid where each cell has an elevation. Starting at the top-left cell at time 0, water rises so that at time t, all cells with elevation <= t are submerged and passable. You may move between adjacent cells (up/down/left/right) only if both cells are currently submerged. Find the minimum time t at which you can swim from the top-left cell to the bottom-right cell.

**Example 1:**

```
Input: grid =
[[0, 2],
 [1, 3]]
Output: 3
Explanation: At t=3, all cells (0,1,2,3) are underwater, allowing a full path;
no smaller t connects both corners.
```

**Example 2:**

```
Input: grid =
[[0,1,2,3,4],
 [24,23,22,21,5],
 [12,13,14,15,16],
 [11,17,18,19,20],
 [10,9,8,7,6]]
Output: 16
```

**Constraints:**

- Grid is n x n with n between 1 and 50.
- Elevation values are a permutation of 0 to n*n - 1 (typically).

**Approach hint:** Dijkstra-like priority-queue search where the "cost" to reach a cell is the maximum elevation encountered along the path so far; alternatively binary search on t combined with BFS/DFS connectivity check.

---

### 7. Alien Dictionary

**Problem:** You're given a list of words from an alien language, sorted according to that language's unknown alphabetical order. Derive a valid ordering of the letters used, consistent with the given sorted word list. If no valid ordering exists (the constraints are contradictory), or the input order itself is invalid (e.g., a longer word appears before its own prefix), report that no ordering is possible.

**Example 1:**

```
Input: words = ["wrt", "wrf", "er", "ett", "rftt"]
Output: "wertf"
Explanation: Comparing adjacent words gives ordering constraints: t before f
(wrt vs wrf), w before e (wrt vs er), r before t (er vs ett), e before r
(ett vs rftt) — combined they yield w < e < r < t < f.
```

**Example 2:**

```
Input: words = ["abc", "ab"]
Output: ""
Explanation: "abc" cannot come before its own prefix "ab" in valid sorted
order, so the input is contradictory.
```

**Constraints:**

- 1 <= number of words <= 100.
- Words consist only of lowercase letters, total length up to 100.

**Approach hint:** Build a directed graph of "comes before" character constraints by comparing each pair of adjacent words, then perform a topological sort (via DFS with cycle detection, or Kahn's BFS with in-degrees) to derive letter order.

---

### 8. Find Critical and Pseudo Critical Edges in Minimum Spanning Tree

**Problem:** Given a weighted undirected connected graph, find all "critical" edges — edges whose removal increases the minimum spanning tree (MST) weight or disconnects the graph — and all "pseudo-critical" edges — edges that are not critical, but can still be included in some MST of minimum total weight (i.e., forcing them into the tree doesn't increase the MST weight beyond the true minimum).

**Example 1:**

```
Input: n = 5 nodes, edges = [[0,1,1],[1,2,1],[2,3,2],[0,3,2],[0,4,3],[3,4,3],[1,4,6]]
Output: criticalEdges = [0, 1], pseudoCriticalEdges = [2, 3, 4, 5]
Explanation: Edges 0 and 1 (weight 1 each) must be in every MST; several
weight-2/3 edges can be swapped in and out while keeping the same MST cost.
```

**Example 2:**

```
Input: n = 4 nodes, edges = [[0,1,1],[1,2,1],[2,3,1],[0,3,1]]
Output: criticalEdges = [], pseudoCriticalEdges = [0, 1, 2, 3]
Explanation: This is a 4-cycle of equal-weight edges; any 3 of the 4 edges
form a valid MST, so none is strictly required, but all can appear in some MST.
```

**Constraints:**

- 2 <= n <= 100
- Edge weights are distinct or near-distinct integers, graph is connected.

**Approach hint:** Compute the baseline MST weight (Kruskal's with Union-Find). For each edge: it's critical if excluding it forces a higher-cost MST (or disconnects the graph); it's pseudo-critical if forcing it into the MST first (union it before running Kruskal's on the rest) still achieves the baseline MST weight.

---

### 9. Build a Matrix With Conditions

**Problem:** Given the size k of a k x k matrix, and two lists of ordering conditions on the numbers 1 through k — one list of "must appear in a lower row" pairs and another of "must appear in a lower column" pairs — construct a k x k matrix containing each of 1..k exactly once (other cells are 0) that satisfies every given row and column ordering condition. If it's impossible to satisfy all conditions simultaneously, indicate that no valid matrix exists.

**Example 1:**

```
Input: k = 3, rowConditions = [[1,2],[2,3]], colConditions = [[2,1]]
Output: a valid 3x3 matrix, e.g.:
[[0, 1, 0],
 [2, 0, 0],
 [0, 0, 3]]  (1 is in row 0, 2 in row 1, 3 in row 2, satisfying 1 above 2
              above 3; 2 is in column 0 and 1 is in column 1, satisfying
              2 left of 1)
```

**Example 2:**

```
Input: k = 3, rowConditions = [[1,2],[2,3],[3,1]], colConditions = []
Output: [] (empty matrix / impossible)
Explanation: 1 before 2 before 3 before 1 again forms a cycle — no valid
row ordering can satisfy all three conditions.
```

**Constraints:**

- 2 <= k <= 400.
- Each condition list has up to 10^4 pairs.

**Approach hint:** Topologically sort the numbers 1..k independently according to row conditions and again according to column conditions (using Kahn's algorithm/DFS); if either topological sort is impossible due to a cycle, no matrix exists — otherwise place each number at (row rank, column rank).

---

### 10. Greatest Common Divisor Traversal

**Problem:** You have an array of positive integers. Two indices are considered directly connected if the GCD (greatest common divisor) of their values is greater than 1. Given a list of queries, each asking about a pair of indices, determine for each query whether the two indices are connected through a chain of such direct connections (not necessarily a direct edge — any path through intermediate indices counts).

**Example 1:**

```
Input: nums = [2, 3, 6], queries = [[0,1],[0,2],[1,2]]
Output: [true, true, true]
Explanation: gcd(2,6)=2>1 and gcd(3,6)=3>1, so all three indices are connected
through index 2 (value 6), even though gcd(2,3)=1 directly.
```

**Example 2:**

```
Input: nums = [3, 9, 5], queries = [[0,1],[0,2]]
Output: [true, false]
Explanation: 3 and 9 share factor 3 (connected); 5 shares no prime factor
with either, so it's isolated.
```

**Constraints:**

- 1 <= array length <= 10^5.
- Values are positive integers up to around 10^5.
- 1 <= number of queries <= 10^5.

**Approach hint:** Union-Find where instead of comparing every pair directly (too slow), you factor each number into its prime factors and union each index with a shared "prime" node — indices sharing any prime factor end up in the same component; answer queries by checking if both indices have the same root.

---

## 1-D Dynamic Programming (17)

### 1. Climbing Stairs

**Problem:** You are standing at the base of a staircase that has `n` steps. On each move you may advance either 1 step or 2 steps. Count the total number of distinct step-sequences that get you exactly to the top.

**Example 1:**

```
Input: n = 2
Output: 2
Explanation: The sequences are (1,1) and (2).
```

**Example 2:**

```
Input: n = 4
Output: 5
Explanation: (1,1,1,1), (1,1,2), (1,2,1), (2,1,1), (2,2)
```

**Constraints:**

- 1 <= n <= 45

**Approach hint:** This is Fibonacci in disguise — `ways(i) = ways(i-1) + ways(i-2)`, computed bottom-up with two rolling variables.

---

### 2. Min Cost Climbing Stairs

**Problem:** You're given an array where `cost[i]` is the price charged for stepping on stair `i`. You may begin the climb standing on step 0 or step 1, and from any step you can advance 1 or 2 steps. Find the cheapest total cost to get past the final stair (i.e., reach the "top" beyond the last index).

**Example 1:**

```
Input: cost = [10, 15, 20]
Output: 15
Explanation: Start on step 1 (cost 15), then jump 2 steps to the top, paying only 15 total.
```

**Example 2:**

```
Input: cost = [1, 100, 1, 1, 1, 100, 1, 1, 100, 1]
Output: 6
```

**Constraints:**

- 2 <= cost.length <= 1000
- 0 <= cost[i] <= 999

**Approach hint:** 1-D DP where `dp[i]` = cheapest cost to reach step `i`, using `dp[i] = cost[i] + min(dp[i-1], dp[i-2])`; answer is `min(dp[n-1], dp[n-2])`.

---

### 3. N-th Tribonacci Number

**Problem:** The Tribonacci sequence begins with T(0)=0, T(1)=1, T(2)=1, and every later term is the sum of the three terms before it. Given `n`, return T(n).

**Example 1:**

```
Input: n = 4
Output: 4
Explanation: Sequence: 0, 1, 1, 2, 4
```

**Example 2:**

```
Input: n = 6
Output: 13
Explanation: Sequence: 0, 1, 1, 2, 4, 7, 13
```

**Constraints:**

- 0 <= n <= 37

**Approach hint:** Keep three rolling variables and slide them forward each iteration — constant space, linear time.

---

### 4. House Robber

**Problem:** A row of houses each hold a certain amount of cash. A security system links any two directly adjacent houses, so if you rob both you'll get caught — you can never rob two houses next to each other. Determine the maximum total money you can steal.

**Example 1:**

```
Input: nums = [1, 2, 3, 1]
Output: 4
Explanation: Rob house 0 and house 2: 1 + 3 = 4.
```

**Example 2:**

```
Input: nums = [2, 7, 9, 3, 1]
Output: 12
Explanation: Rob houses 0, 2, 4: 2 + 9 + 1 = 12.
```

**Constraints:**

- 1 <= nums.length <= 100
- 0 <= nums[i] <= 400

**Approach hint:** 1-D DP: `dp[i] = max(dp[i-1], dp[i-2] + nums[i])`; can be reduced to two rolling variables.

---

### 5. House Robber II

**Problem:** Same rules as House Robber, except the houses are arranged in a circle — meaning the first and last houses are also considered adjacent to each other. Find the maximum amount stealable without robbing two neighboring houses.

**Example 1:**

```
Input: nums = [2, 3, 2]
Output: 3
Explanation: Robbing house 0 and house 2 is not allowed (they're adjacent in the circle), so the best is just house 1.
```

**Example 2:**

```
Input: nums = [1, 2, 3, 1]
Output: 4
Explanation: Rob houses 0 and 2 (not circularly adjacent here): 1 + 3 = 4.
```

**Constraints:**

- 1 <= nums.length <= 100

**Approach hint:** Run the linear House Robber DP twice — once excluding the last house, once excluding the first — and take the max of the two results.

---

### 6. Longest Palindromic Substring

**Problem:** Given a string, find the longest contiguous run of characters within it that reads identically forwards and backwards.

**Example 1:**

```
Input: s = "babad"
Output: "bab"
Explanation: "aba" is also a valid answer of the same length.
```

**Example 2:**

```
Input: s = "cbbd"
Output: "bb"
```

**Constraints:**

- 1 <= s.length <= 1000
- s consists of letters (commonly lowercase)

**Approach hint:** Expand-around-center for each index and each gap between indices (O(n²) time, O(1) space); alternatively a 2-D boolean DP table `dp[i][j]` = "is s[i..j] a palindrome" built from shorter palindromes outward.

---

### 7. Palindromic Substrings

**Problem:** Given a string, count how many of its contiguous substrings are palindromes. Substrings appearing at different positions are counted separately even if they contain identical text.

**Example 1:**

```
Input: s = "abc"
Output: 3
Explanation: "a", "b", "c" — no longer palindromic substrings exist.
```

**Example 2:**

```
Input: s = "aaa"
Output: 6
Explanation: "a","a","a","aa","aa","aaa"
```

**Constraints:**

- 1 <= s.length <= 1000

**Approach hint:** Same expand-around-center technique as Longest Palindromic Substring, but instead of tracking the longest, increment a counter every time a valid palindrome is found while expanding from each center.

---

### 8. Decode Ways

**Problem:** A string of digits was produced by mapping letters A–Z to the numbers 1–26 and concatenating them with no separators. Given such a digit string, count how many different letter sequences could have produced it (a leading zero in any group makes that grouping invalid).

**Example 1:**

```
Input: s = "12"
Output: 2
Explanation: Could be "AB" (1,2) or "L" (12).
```

**Example 2:**

```
Input: s = "226"
Output: 3
Explanation: "BBF" (2,2,6), "VF" (22,6), "BZ" (2,26)
```

**Constraints:**

- 1 <= s.length <= 100
- s contains only digits '0'-'9'

**Approach hint:** 1-D DP where `dp[i]` = number of ways to decode the first `i` characters, adding contributions from treating the last one digit and/or last two digits as a valid letter code.

---

### 9. Coin Change

**Problem:** Given a set of coin denominations (unlimited supply of each) and a target amount, determine the fewest coins needed to make exactly that amount. If it's impossible, report that.

**Example 1:**

```
Input: coins = [1, 2, 5], amount = 11
Output: 3
Explanation: 5 + 5 + 1 = 11, using 3 coins.
```

**Example 2:**

```
Input: coins = [2], amount = 3
Output: -1
Explanation: No combination of 2's can total an odd number like 3.
```

**Constraints:**

- 1 <= coins.length <= 12
- 0 <= amount <= 10,000

**Approach hint:** Bottom-up 1-D DP over every amount from 0 to target: `dp[a] = min(dp[a - c] + 1)` for each coin `c <= a`, initialized to infinity except `dp[0] = 0`.

---

### 10. Maximum Product Subarray

**Problem:** Given an array of integers (which may include negatives and zeros), find the contiguous subarray that produces the largest product, and return that product.

**Example 1:**

```
Input: nums = [2, 3, -2, 4]
Output: 6
Explanation: The subarray [2,3] has product 6, which is the max (the full array's product is negative).
```

**Example 2:**

```
Input: nums = [-2, 0, -1]
Output: 0
Explanation: Any subarray touching both negative numbers is blocked by the 0 between them.
```

**Constraints:**

- 1 <= nums.length <= 1000
- -10 <= nums[i] <= 10

**Approach hint:** Track both a running maximum and running minimum product ending at each index (since multiplying by a negative can flip a very negative product into the new maximum).

---

### 11. Word Break

**Problem:** Given a string and a dictionary of words, determine whether the string can be fully segmented into a sequence of one or more dictionary words placed back-to-back (words may be reused).

**Example 1:**

```
Input: s = "leetcode", wordDict = ["leet", "code"]
Output: true
Explanation: "leetcode" = "leet" + "code"
```

**Example 2:**

```
Input: s = "catsandog", wordDict = ["cats", "dog", "sand", "and", "cat"]
Output: false
```

**Constraints:**

- 1 <= s.length <= 300
- 1 <= wordDict.length <= 1000

**Approach hint:** 1-D boolean DP: `dp[i]` is true if some earlier valid break point `j` has `dp[j]` true and the substring from `j` to `i` is a dictionary word.

---

### 12. Longest Increasing Subsequence

**Problem:** Given an array of integers, find the length of the longest subsequence (elements need not be contiguous, but must keep their original order) in which every element is strictly greater than the one before it.

**Example 1:**

```
Input: nums = [10, 9, 2, 5, 3, 7, 101, 18]
Output: 4
Explanation: One such subsequence is [2, 3, 7, 101].
```

**Example 2:**

```
Input: nums = [0, 1, 0, 3, 2, 3]
Output: 4
Explanation: [0, 1, 2, 3]
```

**Constraints:**

- 1 <= nums.length <= 2500

**Approach hint:** Classic O(n²) DP where `dp[i]` = length of the longest increasing subsequence ending at index `i`; can be optimized to O(n log n) using a patience-sorting style array with binary search.

---

### 13. Partition Equal Subset Sum

**Problem:** Given an array of positive integers, determine whether it can be divided into two subsets whose sums are equal.

**Example 1:**

```
Input: nums = [1, 5, 11, 5]
Output: true
Explanation: [1, 5, 5] and [11] both sum to 11.
```

**Example 2:**

```
Input: nums = [1, 2, 3, 5]
Output: false
Explanation: Total sum is 11 (odd), so it can never split evenly.
```

**Constraints:**

- 1 <= nums.length <= 200
- 1 <= nums[i] <= 100

**Approach hint:** If the total sum is odd, immediately return false; otherwise this is a 0/1 subset-sum DP (boolean array) checking whether some subset sums to exactly half the total.

---

### 14. Combination Sum IV

**Problem:** Given a set of distinct positive numbers and a target, count how many ordered sequences (numbers may repeat, and different orderings count separately) sum exactly to the target.

**Example 1:**

```
Input: nums = [1, 2, 3], target = 4
Output: 7
Explanation: Sequences like (1,1,1,1), (1,1,2), (1,2,1), (2,1,1), (1,3), (3,1), (2,2) all sum to 4.
```

**Example 2:**

```
Input: nums = [9], target = 3
Output: 0
```

**Constraints:**

- 1 <= nums.length <= 200
- 1 <= target <= 1000

**Approach hint:** 1-D DP over target sums, `dp[t] = sum of dp[t - num]` for every num — since order matters here, the number loop must be the _inner_ loop (unlike Coin Change II).

---

### 15. Perfect Squares

**Problem:** Given a positive integer `n`, find the minimum number of perfect square numbers (1, 4, 9, 16, ...) that add up to exactly `n`.

**Example 1:**

```
Input: n = 12
Output: 3
Explanation: 4 + 4 + 4 = 12
```

**Example 2:**

```
Input: n = 13
Output: 2
Explanation: 4 + 9 = 13
```

**Constraints:**

- 1 <= n <= 10,000

**Approach hint:** 1-D DP: `dp[i] = 1 + min(dp[i - j*j])` over all `j` where `j*j <= i`, with `dp[0] = 0`.

---

### 16. Integer Break

**Problem:** Given an integer `n`, split it into a sum of two or more positive integers so that the product of those parts is as large as possible; return that maximum product.

**Example 1:**

```
Input: n = 2
Output: 1
Explanation: Only possible split is 1 + 1, product = 1.
```

**Example 2:**

```
Input: n = 10
Output: 36
Explanation: 3 + 3 + 4 = 10, and 3 * 3 * 4 = 36.
```

**Constraints:**

- 2 <= n <= 58

**Approach hint:** 1-D DP: `dp[i] = max over j of max(j * (i - j), j * dp[i - j])`, trying every way to peel off a first piece `j`.

---

### 17. Stone Game III

**Problem:** Alice and Bob alternate turns (Alice first) removing 1, 2, or 3 piles from the _front_ of a row of stone piles, each having a (possibly negative) value; the sum of the values taken on a turn is added to that player's score. Both play optimally to maximize their own final score. Determine whether Alice wins, Bob wins, or the game ties.

**Example 1:**

```
Input: values = [1, 2, 3, 7]
Output: "Bob"
Explanation: With optimal play the final scores are Alice = 6, Bob = 7.
```

**Example 2:**

```
Input: values = [-1, -2, -3]
Output: "Tie"
Explanation: With optimal play both players end with a total of -3.
```

**Constraints:**

- 1 <= values.length <= 50,000
- -1000 <= values[i] <= 1000

**Approach hint:** DP from the end backward: `dp[i]` = the best score _difference_ (current player's take minus opponent's) achievable starting from pile `i`, trying takes of 1, 2, or 3 piles: `dp[i] = max over k in {1,2,3} of (sum of piles[i..i+k-1] - dp[i+k])`.

---

## 2-D Dynamic Programming (16)

### 1. Unique Paths

**Problem:** A robot sits at the top-left corner of an `m x n` grid and can only move right or down at each step. Count how many distinct paths lead it to the bottom-right corner.

**Example 1:**

```
Input: m = 3, n = 7
Output: 28
```

**Example 2:**

```
Input: m = 3, n = 3
Output: 6
```

**Constraints:**

- 1 <= m, n <= 100

**Approach hint:** 2-D DP grid where `dp[i][j] = dp[i-1][j] + dp[i][j-1]`, with the first row and first column initialized to 1.

DP table for the 3x3 example (rows/cols index the grid, each cell = number of ways to reach it):

```
1  1  1
1  2  3
1  3  6
```

Bottom-right cell = 6, matching the answer.

---

### 2. Unique Paths II

**Problem:** Same setup as Unique Paths — a robot moving only right or down across a grid — except now some cells contain obstacles that the robot cannot enter. Count the distinct paths from top-left to bottom-right that avoid every obstacle.

**Example 1:**

```
Input: grid = [[0,0,0],
               [0,1,0],
               [0,0,0]]
Output: 2
Explanation: The obstacle in the center forces the robot around it via one of two routes.
```

**Example 2:**

```
Input: grid = [[1,0]]
Output: 0
Explanation: The robot's starting cell is itself blocked.
```

**Constraints:**

- 1 <= rows, cols <= 100
- grid values are 0 (open) or 1 (obstacle)

**Approach hint:** Same accumulation DP as Unique Paths, but any obstacle cell is forced to `dp[i][j] = 0` regardless of what feeds into it.

---

### 3. Minimum Path Sum

**Problem:** Given a grid of non-negative integers, find a path from the top-left cell to the bottom-right cell — moving only right or down — that minimizes the sum of the numbers along the way.

**Example 1:**

```
Input: grid = [[1,3,1],
               [1,5,1],
               [4,2,1]]
Output: 7
Explanation: Path 1 -> 3 -> 1 -> 1 -> 1 totals 7.
```

**Example 2:**

```
Input: grid = [[1,2,3],
               [4,5,6]]
Output: 12
Explanation: Path 1 -> 2 -> 3 -> 6 totals 12.
```

**Constraints:**

- 1 <= rows, cols <= 200
- 0 <= grid[i][j] <= 200

**Approach hint:** 2-D DP: `dp[i][j] = grid[i][j] + min(dp[i-1][j], dp[i][j-1])`, with the first row/column filled by simple running sums.

DP table for Example 1:

```
1  4  5
2  7  6
6  8  7
```

Bottom-right cell = 7, matching the answer.

---

### 4. Longest Common Subsequence

**Problem:** Given two strings, find the length of their longest common subsequence — a sequence of characters that appears in both strings in the same relative order, though not necessarily contiguously.

**Example 1:**

```
Input: text1 = "abcde", text2 = "ace"
Output: 3
Explanation: The common subsequence "ace" has length 3.
```

**Example 2:**

```
Input: text1 = "abc", text2 = "def"
Output: 0
Explanation: No characters are shared at all.
```

**Constraints:**

- 1 <= text1.length, text2.length <= 1000

**Approach hint:** 2-D DP over prefixes of both strings: if the current characters match, `dp[i][j] = dp[i-1][j-1] + 1`; otherwise `dp[i][j] = max(dp[i-1][j], dp[i][j-1])`.

DP table for "abcde" vs "ace" (rows = "", a, b, c, d, e; columns = "", a, c, e):

```
      ""  a  c  e
  ""   0  0  0  0
  a    0  1  1  1
  b    0  1  1  1
  c    0  1  2  2
  d    0  1  2  2
  e    0  1  2  3
```

Bottom-right cell = 3, matching the answer.

---

### 5. Last Stone Weight II

**Problem:** You have a collection of stones with given weights. Repeatedly pick any two stones and smash them together: if their weights are equal, both vanish; otherwise the lighter is destroyed and the heavier remains with weight equal to the difference. Choose the smashing order to minimize the weight of the single stone (or zero, if none) left at the end.

**Example 1:**

```
Input: stones = [2, 7, 4, 1, 8, 1]
Output: 1
Explanation: One optimal sequence eventually leaves a stone of weight 1.
```

**Example 2:**

```
Input: stones = [31, 26, 33, 21, 40]
Output: 5
```

**Constraints:**

- 1 <= stones.length <= 30
- 1 <= stones[i] <= 100

**Approach hint:** This is equivalent to splitting the stones into two groups and minimizing the absolute difference of their sums — a subset-sum DP that finds the achievable subset total closest to half the overall sum.

---

### 6. Best Time to Buy And Sell Stock With Cooldown

**Problem:** Given a sequence of daily stock prices, you may perform as many buy/sell transactions as you like (never holding more than one share at once), but after selling a share you must wait one full day (a cooldown) before you're allowed to buy again. Maximize total profit.

**Example 1:**

```
Input: prices = [1, 2, 3, 0, 2]
Output: 3
Explanation: Buy at 1, sell at 2 (profit 1); cooldown; buy at 0, sell at 2 (profit 2). Total = 3.
```

**Example 2:**

```
Input: prices = [1]
Output: 0
```

**Constraints:**

- 1 <= prices.length <= 5000

**Approach hint:** State-machine DP tracked per day across three states — "holding a share," "just sold (must cool down next day)," and "free to buy" — each state's DP value derived from the previous day's states.

---

### 7. Coin Change II

**Problem:** Given a set of coin denominations (unlimited supply of each) and a target amount, count how many distinct _combinations_ of coins sum to the target — combinations differing only in order do not count separately.

**Example 1:**

```
Input: amount = 5, coins = [1, 2, 5]
Output: 4
Explanation: 5; 2+2+1; 2+1+1+1; 1+1+1+1+1
```

**Example 2:**

```
Input: amount = 3, coins = [2]
Output: 0
```

**Constraints:**

- 1 <= coins.length <= 300
- 0 <= amount <= 5000

**Approach hint:** Unbounded-knapsack style DP over amounts, but the _coin_ loop must be the outer loop and the _amount_ loop the inner loop, so that each combination is only counted once regardless of order.

---

### 8. Target Sum

**Problem:** Given an array of non-negative integers and a target value, assign either a plus or minus sign in front of every number so that the resulting sum equals the target. Count how many distinct sign assignments achieve this.

**Example 1:**

```
Input: nums = [1, 1, 1, 1, 1], target = 3
Output: 5
Explanation: Exactly one of the five 1's must be negative in each valid assignment; there are 5 ways to choose which one.
```

**Example 2:**

```
Input: nums = [1], target = 1
Output: 1
```

**Constraints:**

- 1 <= nums.length <= 20
- 0 <= nums[i] <= 1000

**Approach hint:** Reframe as subset-sum: if `P` is the sum of positively-signed numbers, `P - (total - P) = target`, so `P = (total + target) / 2`; then count subsets summing to `P` via DP.

---

### 9. Interleaving String

**Problem:** Given three strings s1, s2, and s3, determine whether s3 can be formed by interleaving the characters of s1 and s2 while preserving each string's internal character order.

**Example 1:**

```
Input: s1 = "aab", s2 = "axy", s3 = "aaxaby"
Output: true
Explanation: One valid interleaving takes 'a'(s2), 'a'(s1), 'x'(s2), 'a'(s1), 'b'(s1), 'y'(s2) — preserving s1="aab" and s2="axy" each in their original order.
```

**Example 2:**

```
Input: s1 = "abc", s2 = "def", s3 = "abcfed"
Output: false
Explanation: "fed" is s2 reversed, which breaks s2's required order.
```

**Constraints:**

- 0 <= s1.length, s2.length <= 100
- s3.length == s1.length + s2.length

**Approach hint:** 2-D boolean DP: `dp[i][j]` = whether the first `i` characters of s1 combined with the first `j` characters of s2 can interleave to form the first `i+j` characters of s3, checking whether the next character comes validly from either source string.

---

### 10. Stone Game

**Problem:** An even number of stone piles sit in a row. Alice and Bob alternate turns (Alice first), each turn taking the pile from either the very front or the very back of the remaining row and adding its value to their own score. Both play optimally to maximize their own score. Determine whether Alice (the first player) is guaranteed to win.

**Example 1:**

```
Input: piles = [5, 3, 4, 5]
Output: true
```

**Example 2:**

```
Input: piles = [3, 7, 2, 3]
Output: true
```

**Constraints:**

- 2 <= piles.length <= 500
- piles.length is even

**Approach hint:** Interval DP: `dp[i][j]` = the best score difference (current mover's score minus opponent's) achievable over the subarray from `i` to `j`, built up from smaller intervals by comparing taking the left end vs. the right end.

---

### 11. Stone Game II

**Problem:** Piles of stones sit in a row. Players alternate turns (Alice first); on a turn with current limit `M`, a player takes the first `X` piles where `1 <= X <= 2M`, adding their combined value to their own score, and then `M` updates to `max(M, X)` for the opponent's next turn (M starts at 1). Both play optimally to maximize their own total. Return the maximum number of stones Alice can accumulate.

**Example 1:**

```
Input: piles = [3, 9, 1, 2]
Output: 12
Explanation: Alice takes the first two piles (3+9=12) leaving [1,2] with M=2; Bob can then take all remaining stones, but Alice already secured the larger share.
```

**Example 2:**

```
Input: piles = [1, 2, 3]
Output: 3
Explanation: Alice takes the first two piles (1+2=3), raising M to 2; Bob then takes the last pile (3). Alice's total is 3.
```

**Constraints:**

- 1 <= piles.length <= 100

**Approach hint:** Memoized recursion / DP over the state `(index, M)`, using suffix sums to compute "total remaining minus opponent's best response" for each possible `X`.

---

### 12. Edit Distance

**Problem:** Given two strings, find the minimum number of single-character insertions, deletions, or substitutions needed to transform the first string into the second.

**Example 1:**

```
Input: word1 = "horse", word2 = "ros"
Output: 3
Explanation: horse -> rorse (replace h with r) -> rose (delete r) -> ros (delete e)
```

**Example 2:**

```
Input: word1 = "intention", word2 = "execution"
Output: 5
```

**Constraints:**

- 0 <= word1.length, word2.length <= 500

**Approach hint:** Classic 2-D DP over prefixes: if the current characters match, `dp[i][j] = dp[i-1][j-1]`; otherwise `dp[i][j] = 1 + min(dp[i-1][j], dp[i][j-1], dp[i-1][j-1])` (delete, insert, replace).

DP table for "horse" -> "ros" (rows = "", h, o, r, s, e; columns = "", r, o, s):

```
        ""  r  o  s
   ""    0  1  2  3
   h     1  1  2  3
   o     2  2  1  2
   r     3  2  2  2
   s     4  3  3  2
   e     5  4  4  3
```

Bottom-right cell = 3, matching the answer.

---

### 13. Longest Increasing Path In a Matrix

**Problem:** Given an `m x n` grid of integers, find the length of the longest path you can trace by moving between orthogonally adjacent cells (up, down, left, right — no diagonals) such that every step moves to a strictly larger value than the previous cell.

**Example 1:**

```
Input: matrix = [[9,9,4],
                  [6,6,8],
                  [2,1,1]]
Output: 4
Explanation: One longest path is 1 -> 2 -> 6 -> 9.
```

**Example 2:**

```
Input: matrix = [[3,4,5],
                  [3,2,6],
                  [2,2,1]]
Output: 4
Explanation: One longest path is 3 -> 4 -> 5 -> 6.
```

**Constraints:**

- 1 <= m, n <= 200

**Approach hint:** Depth-first search from every cell with memoization: `dp[i][j]` = the longest increasing path starting at that cell, computed as `1 + max(dp of any strictly-larger neighbor)`. Because values only increase along a path, there's no cycle, so memoized DFS behaves like DP over a DAG.

---

### 14. Distinct Subsequences

**Problem:** Given two strings `s` and `t`, count how many distinct ways you can pick characters out of `s` (keeping their relative order, but not requiring them to be contiguous) so that the picked characters spell out `t` exactly.

**Example 1:**

```
Input: s = "rabbbit", t = "rabbit"
Output: 3
Explanation: There are 3 ways to choose which one of the three 'b's to skip.
```

**Example 2:**

```
Input: s = "babgbag", t = "bag"
Output: 5
```

**Constraints:**

- 0 <= s.length, t.length <= 1000

**Approach hint:** 2-D DP: `dp[i][j]` = number of ways the first `i` characters of `s` can form the first `j` characters of `t`. If the last characters match, add both the "use it" and "skip it" counts; otherwise only the "skip it" count carries over.

---

### 15. Burst Balloons

**Problem:** A row of balloons each has a printed number. Bursting a balloon earns coins equal to the product of the numbers on its current left and right neighbors (treating anything past either end of the row as an invisible balloon valued 1). Determine the maximum total coins obtainable by bursting every balloon in some chosen order.

**Example 1:**

```
Input: nums = [3, 1, 5, 8]
Output: 167
```

**Example 2:**

```
Input: nums = [1, 5]
Output: 10
Explanation: Burst the "1" first (boundary * 1 * 5 = 5), then burst the "5" (boundary * 5 * boundary = 5); total 10.
```

**Constraints:**

- 1 <= nums.length <= 300
- 0 <= nums[i] <= 100

**Approach hint:** Think in reverse — for a subrange, decide which balloon is burst _last_ (not first). Interval DP `dp[l][r]` = max coins obtainable from bursting every balloon strictly between boundary balloons `l` and `r`, trying every possible "last burst" index `k` in between.

---

### 16. Regular Expression Matching

**Problem:** Implement pattern matching supporting `.` (matches any single character) and `*` (matches zero or more occurrences of the character immediately preceding it). Determine whether a given pattern matches an _entire_ input string.

**Example 1:**

```
Input: s = "aa", p = "a*"
Output: true
Explanation: "a*" can match "aa" since '*' allows repeating the preceding 'a'.
```

**Example 2:**

```
Input: s = "ab", p = ".*"
Output: true
Explanation: ".*" can match any sequence, including "ab".
```

**Example 3:**

```
Input: s = "mississippi", p = "mis*is*p*."
Output: false
```

**Constraints:**

- 1 <= s.length <= 20, 1 <= p.length <= 20
- p consists of lowercase letters, '.', and '*'

**Approach hint:** 2-D DP: `dp[i][j]` = whether the first `i` characters of `s` match the first `j` characters of `p`. A `*` in the pattern is handled by considering both "match zero of the preceding element" and, if the preceding element matches the current text character, "match one more and stay on the same pattern position."

---

## Greedy (14)

### 1. Lemonade Change

**Problem:** At a lemonade stand every drink costs $5. Customers line up and each pays with a $5, $10, or $20 bill, one at a time, in the order given. You start with no change on hand and must give correct change for every purchase (for example, a customer paying with $20 needs $15 back). Determine whether you can serve every customer in order without ever failing to provide correct change.

**Example 1:**

```
Input: bills = [5, 5, 5, 10, 20]
Output: true
Explanation: First three $5 bills build up change; the $10 customer gets one $5 back; the $20 customer gets a $5 and a $10 back.
```

**Example 2:**

```
Input: bills = [5, 5, 10, 10, 20]
Output: false
Explanation: After the two $10 customers you're out of $5 bills, so you can't make $15 change for the $20 customer (two $10s can't substitute for a $5+$10 combo).
```

**Constraints:**

- 1 <= bills.length <= 10^5
- bills[i] is one of 5, 10, or 20.

**Approach hint:** Greedily track only counts of $5 and $10 bills on hand; when giving change, always prefer breaking a $10 before two $5s (to conserve the more flexible $5 bills for future customers).

---

### 2. Maximum Subarray

**Problem:** Given an integer array (which may include negative numbers), find the contiguous subarray (containing at least one number) that has the largest possible sum, and return that sum.

**Example 1:**

```
Input: nums = [-2, 1, -3, 4, -1, 2, 1, -5, 4]
Output: 6
Explanation: The subarray [4, -1, 2, 1] has the largest sum, 6.
```

**Example 2:**

```
Input: nums = [-3, -1, -2]
Output: -1
Explanation: All numbers are negative, so the best "subarray" is just the single largest element, -1.
```

**Constraints:**

- 1 <= nums.length <= 10^5
- -10^4 <= nums[i] <= 10^4

**Approach hint:** Kadane's algorithm — keep a running sum, resetting it to the current element whenever the running sum would drop below the current element (i.e., discard a negative running prefix), tracking the best sum seen so far.

```
nums:      -2   1  -3   4  -1   2   1  -5   4
running:   -2   1  -2   4   3   5   6   1   5
best so far:              4   4   5   6   6   6
```

---

### 3. Maximum Sum Circular Subarray

**Problem:** Given a circular array of integers (where the end wraps around and connects to the beginning), find the maximum possible sum of a contiguous subarray, where the subarray is allowed to wrap around the end of the array back to the start.

**Example 1:**

```
Input: nums = [1, -2, 3, -2]
Output: 3
Explanation: Best subarray is just [3], no wraparound needed.
```

**Example 2:**

```
Input: nums = [5, -3, 5]
Output: 10
Explanation: Wrap-around subarray [5, 5] (last and first elements) sums to 10.
```

**Example 3:**

```
Input: nums = [-3, -2, -3]
Output: -2
Explanation: All negative; best is the single largest element, and taking the "whole array wrapped" would leave an empty complement which isn't allowed, so we must avoid the all-negative trap.
```

**Constraints:**

- 1 <= nums.length <= 3*10^4
- -3_10^4 <= nums[i] <= 3_10^4

**Approach hint:** Compute the normal (non-wrapping) Kadane's maximum, and separately compute total sum minus the minimum subarray sum (Kadane's on negated array) to get the best wrap-around case; take the larger of the two, but if every element is negative, the wrap-around formula would incorrectly yield an empty subarray, so fall back to the non-wrapping answer in that case.

---

### 4. Longest Turbulent Subarray

**Problem:** A subarray is called "turbulent" if the comparison sign between each pair of adjacent elements strictly alternates — that is, it goes up-down-up-down... or down-up-down-up... the whole way through (no two adjacent elements are equal, and the direction of inequality must flip at every step). Given an integer array, find the length of the longest turbulent contiguous subarray.

**Example 1:**

```
Input: arr = [9, 4, 2, 10, 7, 8, 8, 1, 9]
Output: 5
Explanation: The subarray [4, 2, 10, 7, 8] alternates down, up, down, up — length 5.
```

**Example 2:**

```
Input: arr = [4, 8, 12, 16]
Output: 2
Explanation: Every step goes strictly up with no alternation, so the best turbulent run is any adjacent pair, length 2.
```

**Constraints:**

- 1 <= arr.length <= 4*10^4
- 0 <= arr[i] <= 10^9

**Approach hint:** Sliding window / running counter — walk through the array tracking the current turbulent run length, extending it when the new comparison sign differs from the previous one (and resetting appropriately on equal adjacent values), updating a running maximum.

---

### 5. Jump Game

**Problem:** You are given an array of non-negative integers where each value represents the maximum number of positions you may jump forward from that index. Starting at index 0, determine whether it is possible to reach the last index of the array.

**Example 1:**

```
Input: nums = [2, 3, 1, 1, 4]
Output: true
Explanation: Jump 1 step from index 0 to 1, then 3 steps to the last index.
```

**Example 2:**

```
Input: nums = [3, 2, 1, 0, 4]
Output: false
Explanation: You always land on index 3, whose value is 0, so you get stuck and can never reach index 4.
```

**Constraints:**

- 1 <= nums.length <= 10^4
- 0 <= nums[i] <= 10^5

**Approach hint:** Greedily track the farthest reachable index seen so far while scanning left to right; if at any position the current index exceeds the farthest reach, it's impossible, and if the farthest reach ever covers the last index, it's possible.

```
index:   0   1   2   3   4
value:  [3,  2,  1,  0,  4]
reach:   3   3   3   3   3   <- never reaches index 4, stuck at reach=3
```

---

### 6. Jump Game II

**Problem:** Same setup as Jump Game — each array value is the max forward jump length from that position, and you start at index 0. This time, assuming it's always possible to reach the last index, find the minimum number of jumps needed to get there.

**Example 1:**

```
Input: nums = [2, 3, 1, 1, 4]
Output: 2
Explanation: Jump from index 0 to index 1 (length 1), then from index 1 to index 4 (length 3).
```

**Example 2:**

```
Input: nums = [2, 3, 0, 1, 4]
Output: 2
```

**Constraints:**

- 1 <= nums.length <= 10^4
- 0 <= nums[i] <= 1000
- It is guaranteed you can always reach the last index.

**Approach hint:** Greedy BFS-like "level" expansion — track the current jump's farthest boundary and the farthest reachable position seen while scanning; whenever you reach the current boundary, increment the jump count and update the boundary to the farthest reach found so far.

```
nums:     2    3    1    1    4
index:    0    1    2    3    4
jump1 boundary: reach index 2 (from nums[0]=2)
jump2 boundary: within jump1's range, farthest reach becomes index 4 -> done in 2 jumps
```

---

### 7. Jump Game VII

**Problem:** You are given a binary string s and two integers minJump and maxJump. Starting at index 0 (which is always '0'), you may jump from index i to any index j where i + minJump <= j <= i + maxJump, provided that s[j] is '0' (you can never land on a '1', and you must not skip the range check). Determine whether it's possible to reach the last index of the string this way.

**Example 1:**

```
Input: s = "011010", minJump = 2, maxJump = 3
Output: true
Explanation: From index 0, jump to index 3 (s[3]='0'), then from index 3 jump to index 5 (s[5]='0'), which is the last index.
```

**Example 2:**

```
Input: s = "01101110", minJump = 2, maxJump = 3
Output: false
```

**Constraints:**

- 2 <= s.length <= 10^5
- s[0] = s[s.length - 1] = '0'
- 1 <= minJump <= maxJump < s.length

**Approach hint:** This is really a reachability/BFS problem dressed as "greedy," best solved with a sliding-window count of reachable positions: maintain a running count of reachable indices within the last (maxJump - minJump + 1) window using a prefix-sum-like technique, marking each '0' position reachable if that count is positive, which keeps the whole scan O(n).

---

### 8. Gas Station

**Problem:** There are n gas stations arranged in a circle. You're given the amount of gas available at each station and the cost of gas needed to travel from that station to the next one. Starting with an empty tank, determine the single starting station index from which you can complete the entire circular trip in one direction without running out of gas, assuming a unique valid answer exists (or return -1 if no such start exists).

**Example 1:**

```
Input: gas = [1, 2, 3, 4, 5], cost = [3, 4, 5, 1, 2]
Output: 3
Explanation: Starting at station 3: tank=4-1=3, then +5-2=6, then +1-3=4, then +2-4=2, then +3-5=0 — you make it all the way around without going negative.
```

**Example 2:**

```
Input: gas = [2, 3, 4], cost = [3, 4, 3]
Output: -1
Explanation: Total gas (9) is less than total cost (10), so no starting point works.
```

**Constraints:**

- n == gas.length == cost.length
- 1 <= n <= 10^5
- 0 <= gas[i], cost[i] <= 10^4

**Approach hint:** If total gas is less than total cost, no answer exists; otherwise greedily scan once, tracking a running tank total, and whenever it goes negative, reset the candidate start to the next station (the previous stations are all provably unreachable-from starts) — the final candidate start is guaranteed to be the answer.

```
station:  0   1   2   3   4
net(gas-cost): -2  -2  -2  3   3
running tank starting at 0: -2 (fail, reset start to 1)
running tank starting at 1: -2 (fail, reset start to 2)
running tank starting at 2: -2 (fail, reset start to 3)
running tank starting at 3:  3, then 6 (never goes negative) -> answer = 3
```

---

### 9. Hand of Straights

**Problem:** You are given a hand of cards as an array of integers and a group size W. Determine whether the hand can be rearranged into groups of exactly W cards each, where every group consists of W consecutive integers (with no gaps).

**Example 1:**

```
Input: hand = [1, 2, 3, 6, 2, 3, 4, 7, 8], W = 3
Output: true
Explanation: Can be split into groups [1,2,3], [2,3,4], [6,7,8].
```

**Example 2:**

```
Input: hand = [1, 2, 3, 4, 5], W = 4
Output: false
Explanation: 5 cards can't be split evenly into groups of 4.
```

**Constraints:**

- 1 <= hand.length <= 10^4
- 0 <= hand[i] <= 10^9
- 1 <= W <= hand.length

**Approach hint:** If the hand size isn't divisible by W, immediately fail; otherwise use a frequency count (and a sorted set of distinct values, or a min-heap), and greedily always start a new group from the current smallest remaining card, consuming one of each of the next W consecutive values.

---

### 10. Dota2 Senate

**Problem:** In a Dota2-themed senate, senators belong to one of two parties, Radiant ('R') or Dire ('D'), given as a string in seating order. The voting proceeds in rounds: each senator, in turn, may either ban one senator from the opposing party (removing their voting rights for all future rounds) or, if no opponents remain active, announce victory for their own party. This repeats round after round (wrapping around) until only one party has active senators. Determine which party wins.

**Example 1:**

```
Input: senate = "RD"
Output: "Radiant"
Explanation: R (index 0) bans D (index 1); no Dire senators remain to vote, so Radiant wins.
```

**Example 2:**

```
Input: senate = "RDD"
Output: "Dire"
Explanation: R bans the first D; the second D then bans R; only Dire remains, so Dire wins.
```

**Constraints:**

- 1 <= senate.length <= 10^4
- senate consists only of characters 'R' and 'D'.

**Approach hint:** Use two queues holding the indices of active R and D senators; repeatedly pop the earliest senator from each queue, have the one with the smaller index eliminate the other (removing the loser), and push the winner back onto the end of their queue with index bumped by n (to preserve relative turn order across rounds), continuing until one queue is empty.

---

### 11. Merge Triplets to Form Target Triplet

**Problem:** You are given a list of integer triplets and one target triplet (each triplet is three numbers, representing values like [x, y, z]). You can "merge" any two triplets by taking the elementwise maximum of the two (e.g., merging [2,5,3] and [1,7,5] gives [2,7,5]). Determine whether, by choosing and merging some subset of the given triplets (in any order, any number of merges), you can produce exactly the target triplet.

**Example 1:**

```
Input: triplets = [[2,5,3],[1,8,4],[1,7,5]], target = [2,7,5]
Output: true
Explanation: Merge [2,5,3] and [1,7,5] to get [2,7,5], matching the target exactly.
```

**Example 2:**

```
Input: triplets = [[3,4,5],[4,5,6]], target = [3,2,5]
Output: false
Explanation: Every triplet has a value in some position that exceeds the target's value there, so any merge would overshoot the target in that position.
```

**Constraints:**

- 1 <= triplets.length <= 10^5
- 1 <= target[i] <= 1000
- Each triplet has exactly 3 positive integer values.

**Approach hint:** Discard any triplet that has a coordinate strictly greater than the corresponding target coordinate (it can never help and would only overshoot); among the remaining "usable" triplets, check whether each of the three target coordinates is achieved (as a maximum) by at least one of them.

---

### 12. Partition Labels

**Problem:** Given a string, split it into as many contiguous parts as possible such that each letter appears in at most one part (i.e., every occurrence of a given letter is confined entirely within a single part). Return the list of part lengths.

**Example 1:**

```
Input: s = "ababcbacadefegdehijhklij"
Output: [9, 7, 8]
Explanation: The string splits into "ababcbaca", "defegde", "hijhklij" — each letter's occurrences stay within one segment.
```

**Example 2:**

```
Input: s = "abc"
Output: [1, 1, 1]
Explanation: No letter repeats, so every character can be its own partition.
```

**Constraints:**

- 1 <= s.length <= 500
- s consists of lowercase English letters only.

**Approach hint:** First record the last occurrence index of every character; then scan left to right maintaining the farthest "last occurrence" seen among characters encountered so far as the current segment's boundary, cutting a new partition whenever the current index reaches that boundary.

```
s:            a  b  a  b  c  b  a  c  a
last index:   8  5  8  5  7  5  8  7  8
scan i=0..8, extend boundary to max(last[char]) so far, cut when i == boundary
```

---

### 13. Valid Parenthesis String

**Problem:** Given a string containing only the characters '(', ')', and '_', determine whether it can be considered a valid parentheses sequence, where each '_' may be treated as either a '(', a ')', or an empty string (your choice, independently for each '*').

**Example 1:**

```
Input: s = "()"
Output: true
```

**Example 2:**

```
Input: s = "(*)"
Output: true
Explanation: The '*' can act as an empty string, leaving a valid "()".
```

**Example 3:**

```
Input: s = "(*))"
Output: true
Explanation: Treating '*' as '(' turns the string into "(())", which is a valid balanced sequence.
```

**Constraints:**

- 1 <= s.length <= 100
- s consists only of '(', ')', and '*' characters.

**Approach hint:** Greedily track a range [low, high] of possible counts of unmatched open parentheses as you scan left to right — decrement both bounds on ')', increment both on '(', and widen the range (high up, low down but floored at 0) on '*'; the string is valid if `high` never goes negative and `low` ends at exactly 0.

---

### 14. Candy

**Problem:** There are children standing in a line, each with a rating value. You must give each child at least one candy, and any child with a strictly higher rating than an immediate neighbor must receive strictly more candies than that neighbor. Find the minimum total number of candies needed to satisfy these rules.

**Example 1:**

```
Input: ratings = [1, 0, 2]
Output: 5
Explanation: Minimum distribution is [2, 1, 2]: child 0 (rating 1) needs more than child 1 (rating 0); child 2 (rating 2) needs more than child 1. Total = 5.
```

**Example 2:**

```
Input: ratings = [1, 2, 2]
Output: 4
Explanation: Distribution [1, 2, 1]: the middle child gets more than the left (higher rating), but the two children with equal rating (indices 1 and 2) don't force any particular relative order between themselves. Total = 4.
```

**Constraints:**

- 1 <= ratings.length <= 2*10^4
- 0 <= ratings[i] <= 2*10^4

**Approach hint:** Two greedy left-to-right and right-to-left passes — first give everyone 1 candy and scan left to right, increasing a child's candy count if their rating beats the left neighbor's; then scan right to left similarly for the right neighbor, taking the max of the two passes' requirements at each position; sum the final per-child maximums.

```
ratings:     1   0   2
left->right: 1   1   2   (only rises considered going left to right)
right->left: 2   1   1   (only rises considered going right to left)
final (max): 2   1   2   -> total 5
```

## Intervals (7)

### 1. Meeting Rooms

**Problem:** Given a list of meeting time intervals, each with a start and end time, determine whether a single person could attend all of the meetings without any two overlapping.

**Example 1:**

```
Input: intervals = [[0,30],[5,10],[15,20]]
Output: false
Explanation: [0,30] overlaps with both [5,10] and [15,20].
```

```
Timeline:
0        5   10  15   20              30
|--------|---|   |----|               |
[0............................30]
        [5..10]
                  [15...20]
```

**Example 2:**

```
Input: intervals = [[7,10],[2,4]]
Output: true
Explanation: [2,4] ends before [7,10] begins — no overlap.
```

**Constraints:**

- 0 <= number of intervals <= 10^4.
- Start times are less than end times; times are non-negative integers.

**Approach hint:** Sort intervals by start time, then scan through checking whether each interval's start is >= the previous interval's end.

---

### 2. Insert Interval

**Problem:** Given a list of non-overlapping intervals already sorted by start time, and a new interval to add, insert the new interval into the list, merging any overlaps as needed so the result remains sorted and non-overlapping.

**Example 1:**

```
Input: intervals = [[1,3],[6,9]], newInterval = [2,5]
Output: [[1,5],[6,9]]
Explanation: [2,5] overlaps [1,3], merging into [1,5]; [6,9] stays separate.
```

```
Before:  [1..3]      [6....9]
New:        [2....5]
After:   [1......5]  [6....9]
```

**Example 2:**

```
Input: intervals = [[1,2],[3,5],[6,7],[8,10],[12,16]], newInterval = [4,8]
Output: [[1,2],[3,10],[12,16]]
Explanation: [4,8] overlaps [3,5], [6,7], and [8,10], merging all into [3,10].
```

**Constraints:**

- 0 <= number of intervals <= 10^4.
- Intervals are sorted by start and mutually non-overlapping before insertion.

**Approach hint:** Single linear scan in three phases — add all intervals ending strictly before the new one starts, merge all overlapping intervals into the new interval by expanding its bounds, then add all remaining intervals that start after the new one ends.

---

### 3. Merge Intervals

**Problem:** Given a list of intervals that may overlap, merge all overlapping intervals and return a new list of the resulting non-overlapping intervals covering the same total ranges.

**Example 1:**

```
Input: intervals = [[1,3],[2,6],[8,10],[15,18]]
Output: [[1,6],[8,10],[15,18]]
Explanation: [1,3] and [2,6] overlap and merge into [1,6].
```

```
[1...3]
   [2......6]        [8..10]      [15....18]
Merged:
[1........6]         [8..10]      [15....18]
```

**Example 2:**

```
Input: intervals = [[1,4],[4,5]]
Output: [[1,5]]
Explanation: Touching endpoints (4 meets 4) count as overlapping and merge.
```

**Constraints:**

- 1 <= number of intervals <= 10^4.

**Approach hint:** Sort intervals by start time, then sweep through, extending the current merged interval's end whenever the next interval's start is <= the current merged end; otherwise start a new merged interval.

---

### 4. Non Overlapping Intervals

**Problem:** Given a list of intervals, find the minimum number of intervals you must remove so that none of the remaining intervals overlap with each other.

**Example 1:**

```
Input: intervals = [[1,2],[2,3],[3,4],[1,3]]
Output: 1
Explanation: Removing [1,3] leaves [1,2],[2,3],[3,4], which don't overlap
(touching endpoints are allowed here).
```

```
[1..2]
      [2..3]
            [3..4]
[1........3]   <- this one gets removed
```

**Example 2:**

```
Input: intervals = [[1,2],[1,2],[1,2]]
Output: 2
Explanation: All three intervals are identical and overlap each other; keep
just one, remove the other two.
```

**Constraints:**

- 1 <= number of intervals <= 10^5.

**Approach hint:** Greedy interval scheduling — sort by end time, and greedily keep an interval only if its start is >= the end of the last kept interval, counting the rest as removals.

---

### 5. Meeting Rooms II

**Problem:** Given a list of meeting time intervals, determine the minimum number of meeting rooms required to hold all the meetings without any scheduling conflicts (meetings needing simultaneous rooms if their times overlap).

**Example 1:**

```
Input: intervals = [[0,30],[5,10],[15,20]]
Output: 2
Explanation: [5,10] and [15,20] both fall inside [0,30] but not simultaneously
with each other, so only 2 rooms are ever needed at once.
```

```
Room A: [0.................................30]
Room B:      [5..10]      [15..20]
```

**Example 2:**

```
Input: intervals = [[7,10],[2,4]]
Output: 1
Explanation: The two meetings don't overlap at all, so one room suffices.
```

**Constraints:**

- 0 <= number of intervals <= 10^4.

**Approach hint:** Sort start times and end times separately, then use a two-pointer sweep (or a min-heap of active end times) tracking how many meetings are simultaneously in progress, keeping the maximum count seen.

---

### 6. Meeting Rooms III

**Problem:** There are n meeting rooms numbered 0 to n-1. Given a list of meetings, each with a start and end time (no two meetings for the same room may overlap), meetings are assigned to rooms using this rule: when a meeting begins, use the lowest-numbered available room; if none are free, delay the meeting until a room frees up, always choosing the room that frees up soonest (breaking ties by lowest room number), and the meeting still takes its original duration once it actually starts. Return the number of the room that hosted the most meetings overall (lowest room number wins ties).

**Example 1:**

```
Input: n = 2, meetings = [[0,10],[1,5],[2,7],[3,4]]
Output: 0
Explanation: Room 0 hosts [0,10]. Room 1 hosts [1,5]. Since [2,7] and [3,4]
must wait, they queue for the next free room, and room 0 ends up hosting the
most meetings overall by the end of the process.
```

**Example 2:**

```
Input: n = 3, meetings = [[1,20],[2,10],[3,5],[4,9],[6,8]]
Output: 1
```

**Constraints:**

- 1 <= n <= 100.
- 1 <= number of meetings <= 10^5.
- No two input meetings share the exact same start time in some variants, but general overlaps are allowed.

**Approach hint:** Simulate with two min-heaps: one of free room numbers, and one of (end time, room number) for occupied rooms — process meetings sorted by start time, freeing up rooms whose meetings have ended by the current start time, delaying meetings when no room is free by jumping the clock to the earliest room-free time, and tallying a per-room meeting count.

---

### 7. Minimum Interval to Include Each Query

**Problem:** Given a list of intervals and a list of query points, for each query find the size (length) of the smallest interval from the list that fully contains that query point. If no interval contains a given query point, the answer for that query is -1.

**Example 1:**

```
Input: intervals = [[1,4],[2,4],[3,6],[4,4]], queries = [2,3,4,5]
Output: [3,3,1,4]
Explanation: For query 4, interval [4,4] has size 1 and contains 4 — the
smallest containing interval; for query 2, both [1,4] (size 4) and [2,4]
(size 3) contain it, so 3 is smaller and wins.
```

```
[1..........4]  size 4
   [2.......4]  size 3
      [3..........6]  size 4
            [4]        size 1
Query points:   2  3  4  5
```

**Example 2:**

```
Input: intervals = [[2,3],[2,5],[1,8],[20,25]], queries = [2,19,5,22]
Output: [2,-1,4,6]
Explanation: Query 19 falls in none of the intervals, so its answer is -1.
```

**Constraints:**

- 1 <= number of intervals <= 1.5 * 10^5.
- 1 <= number of queries <= 1.5 * 10^5.

**Approach hint:** Sort intervals by start and queries by value; sweep queries in increasing order, pushing all intervals whose start is <= the current query into a min-heap keyed by interval size, popping any intervals from the heap whose end is already less than the current query (no longer valid), and the heap's top gives the smallest valid interval size.

---

## Math & Geometry (13)

### 1. Excel Sheet Column Title

**Problem:** Given a positive integer that represents a column number in a spreadsheet (like Excel), convert it to its corresponding column letter label, where A=1, B=2, ..., Z=26, AA=27, AB=28, and so on (a base-26 system, but with no symbol for zero — it's 1-indexed).

**Example 1:**

```
Input: columnNumber = 28
Output: "AB"
```

**Example 2:**

```
Input: columnNumber = 701
Output: "ZY"
```

**Constraints:**

- 1 <= columnNumber <= ~2^31 - 1.

**Approach hint:** Repeatedly take `(columnNumber - 1) % 26` to get the current letter (subtracting 1 handles the lack of a zero digit), prepend the corresponding letter, then set `columnNumber = (columnNumber - 1) / 26` and repeat until columnNumber reaches 0.

---

### 2. Insert Greatest Common Divisors in Linked List

**Problem:** Given the head of a singly linked list of positive integers, insert a new node between every pair of adjacent original nodes, where the inserted node's value is the greatest common divisor (GCD) of the two values it sits between. Return the head of the modified list.

**Example 1:**

```
Input: list = 18 -> 6 -> 10 -> 3
Output: 18 -> 6 -> 6 -> 2 -> 10 -> 1 -> 3
Explanation: gcd(18,6)=6, gcd(6,10)=2, gcd(10,3)=1.
```

**Example 2:**

```
Input: list = 7
Output: 7
Explanation: A single node has no adjacent pair, so nothing is inserted.
```

**Constraints:**

- Number of nodes up to roughly 5000; node values positive integers up to ~1000.

**Approach hint:** Walk the list one node at a time, and between each current node and its next node, splice in a new node holding `gcd(current.val, next.val)` (computed via the Euclidean algorithm), then advance past both the original and inserted node.

---

### 3. Greatest Common Divisor of Strings

**Problem:** Given two strings, find the largest string `t` such that both input strings can be formed by repeating `t` some whole number of times (t "divides" both strings). Return an empty string if no such string exists.

**Example 1:**

```
Input: str1 = "ABCABC", str2 = "ABC"
Output: "ABC"
```

**Example 2:**

```
Input: str1 = "ABABAB", str2 = "ABAB"
Output: "AB"
Explanation: "AB" repeated 3 times gives str1, repeated 2 times gives str2; there is no longer common divisor.
```

**Example 3:**

```
Input: str1 = "LEET", str2 = "CODE"
Output: ""
Explanation: No non-empty string can generate both by repetition.
```

**Constraints:**

- String lengths up to roughly 1000, uppercase letters only.

**Approach hint:** A quick necessary-and-sufficient check is that `str1 + str2` must equal `str2 + str1`; if that holds, the answer is the prefix of length `gcd(len(str1), len(str2))`, otherwise no common divisor string exists.

---

### 4. Rotate Image

**Problem:** Given an `n x n` 2D matrix representing an image, rotate it 90 degrees clockwise in place (without allocating another full matrix).

**Example 1:**

```
Input:
[[1,2,3],
 [4,5,6],
 [7,8,9]]
Output:
[[7,4,1],
 [8,5,2],
 [9,6,3]]
```

```
Visual:
1 2 3        7 4 1
4 5 6   ->   8 5 2
7 8 9        9 6 3
```

**Example 2:**

```
Input: [[1,2],[3,4]]
Output: [[3,1],[4,2]]
```

**Constraints:**

- 1 <= n <= ~20 (matrix is square).
- Values are typical bounded integers.

**Approach hint:** Transpose the matrix (swap element [i][j] with [j][i]) and then reverse each row in place — the combination produces a 90-degree clockwise rotation without needing extra matrix storage.

---

### 5. Transpose Matrix

**Problem:** Given a 2D matrix (not necessarily square), return its transpose, i.e., the matrix where rows and columns are swapped (element at row i, column j moves to row j, column i).

**Example 1:**

```
Input:
[[1,2,3],
 [4,5,6]]
Output:
[[1,4],
 [2,5],
 [3,6]]
```

```
Visual:
1 2 3        1 4
4 5 6   ->   2 5
             3 6
```

**Example 2:**

```
Input: [[1,2],[3,4]]
Output: [[1,3],[2,4]]
```

**Constraints:**

- Matrix rows/columns each up to roughly 1000, need not be square.

**Approach hint:** Create a new matrix with swapped dimensions and set `result[j][i] = original[i][j]` for every cell — a direct index-swap copy, no in-place trick needed since it's usually not square.

---

### 6. Spiral Matrix

**Problem:** Given an `m x n` matrix, return all of its elements listed in spiral order — starting at the top-left, moving right across the top row, then down the right column, then left across the bottom row, then up the left column, and continuing to spiral inward.

**Example 1:**

```
Input:
[[1,2,3],
 [4,5,6],
 [7,8,9]]
Output: [1,2,3,6,9,8,7,4,5]
```

```
Visual path:
1 -> 2 -> 3
            |
4    5    6
            |
7 <- 8 <- 9
(then inward to 5)
```

**Example 2:**

```
Input: [[1,2,3,4],[5,6,7,8],[9,10,11,12]]
Output: [1,2,3,4,8,12,11,10,9,5,6,7]
```

**Constraints:**

- Matrix dimensions up to roughly 10 x 10, need not be square.

**Approach hint:** Maintain four shrinking boundaries (top, bottom, left, right); traverse along the current top row, right column, bottom row, and left column in order, tightening each boundary inward after traversing it, and stop once the boundaries cross.

---

### 7. Happy Number

**Problem:** A number is "happy" if, when you repeatedly replace it with the sum of the squares of its digits, you eventually reach 1. If instead the process enters an infinite loop that never reaches 1, the number is not happy. Given a positive integer, determine whether it's happy.

**Example 1:**

```
Input: n = 19
Output: true
Explanation: 19 -> 1^2+9^2=82 -> 8^2+2^2=68 -> 6^2+8^2=100 -> 1^2+0^2+0^2=1.
```

**Example 2:**

```
Input: n = 2
Output: false
Explanation: The digit-square-sum sequence from 2 enters a repeating cycle that never includes 1.
```

**Constraints:**

- 1 <= n <= ~2^31 - 1.

**Approach hint:** Use Floyd's cycle-detection (slow/fast pointer) or a hash set of previously seen values to detect whether the sequence of digit-square sums starts repeating before it reaches 1 — a repeat means it's not happy.

---

### 8. Set Matrix Zeroes

**Problem:** Given an `m x n` matrix, if any element is 0, set its entire row and its entire column to 0. Do this in place, and try to use as little extra memory as possible (ideally O(1) beyond the input).

**Example 1:**

```
Input:
[[1,1,1],
 [1,0,1],
 [1,1,1]]
Output:
[[1,0,1],
 [0,0,0],
 [1,0,1]]
```

**Example 2:**

```
Input: [[0,1,2,0],[3,4,5,2],[1,3,1,5]]
Output: [[0,0,0,0],[0,4,5,0],[0,3,1,0]]
```

**Constraints:**

- Matrix dimensions up to roughly 200 x 200.

**Approach hint:** Use the first row and first column of the matrix itself as marker storage for which rows/columns need zeroing (tracking separately whether the first row/column themselves originally contained a zero), then make a second pass applying the zeros — this avoids allocating a separate visited structure.

---

### 9. Plus One

**Problem:** Given a non-negative integer represented as an array of its digits (most significant digit first), add one to the number and return the resulting array of digits.

**Example 1:**

```
Input: digits = [1,2,3]
Output: [1,2,4]
```

**Example 2:**

```
Input: digits = [9,9,9]
Output: [1,0,0,0]
Explanation: Adding one causes a carry all the way through, requiring an extra leading digit.
```

**Constraints:**

- 1 <= number of digits <= ~100.
- No leading zeros in the input except for the number 0 itself.

**Approach hint:** Start from the last digit and add 1 with carry propagation, similar to elementary addition; if a carry remains after processing the first digit, prepend a new leading 1 to the array.

---

### 10. Pow(x, n)

**Problem:** Implement a function that computes `x` raised to the integer power `n`, without using a built-in power function, and efficiently enough to handle very large exponents.

**Example 1:**

```
Input: x = 2.0, n = 10
Output: 1024.0
```

**Example 2:**

```
Input: x = 2.0, n = -2
Output: 0.25
Explanation: A negative exponent means take the reciprocal of x raised to the positive exponent.
```

**Constraints:**

- -100.0 < x < 100.0.
- n can range roughly from -2^31 to 2^31 - 1.

**Approach hint:** Use fast (binary) exponentiation — recursively or iteratively square the base and halve the exponent each step (`x^n = (x^(n/2))^2`, adjusting for odd exponents), reducing the work from O(n) multiplications to O(log n); handle negative n by inverting x first.

---

### 11. Multiply Strings

**Problem:** Given two non-negative integers represented as strings, return their product, also as a string, without converting the entire strings directly into built-in big-integer types.

**Example 1:**

```
Input: num1 = "2", num2 = "3"
Output: "6"
```

**Example 2:**

```
Input: num1 = "123", num2 = "456"
Output: "56088"
```

**Constraints:**

- Each string length up to roughly 200 digits.
- No leading zeros except the number "0" itself; digits only.

**Approach hint:** Simulate grade-school long multiplication using an integer array sized `len(num1) + len(num2)` to accumulate partial products at the correct digit positions (multiplying digit i of num1 by digit j of num2 contributes to position i+j), then handle carries and strip leading zeros at the end.

---

### 12. Detect Squares

**Problem:** Design a data structure that supports adding points (with possible duplicates) on a 2D plane, and given a query point, counts how many axis-aligned squares can be formed where three of the square's four corners are existing added points and the query point serves as the fourth corner.

**Example 1:**

```
Input: add points (3,10), (11,2), (3,2); then query (11,10)
Output: 1
Explanation: (3,10), (11,2), (3,2), and the query (11,10) together form an axis-aligned square of side 8.
```

**Example 2:**

```
Input: query a point with no matching corners available
Output: 0
```

**Constraints:**

- Up to ~1000-3000 add/query operations; coordinates bounded (e.g., 0 to ~1000).
- Duplicate points are allowed and each counts separately.

**Approach hint:** Keep a frequency count of every added point in a hash map; for a query point (x, y), look for existing points sharing the same x (potential vertical partners at (x, y2)) and, for each such y2, check whether the two horizontal corners (x + d, y) and (x + d, y2) or (x - d, y) and (x - d, y2) (where d = y2 - y) also exist, multiplying their frequencies to count all matching squares.

---

### 13. Roman to Integer

**Problem:** Roman numerals are built from symbols I=1, V=5, X=10, L=50, C=100, D=500, M=1000, normally combined by addition, except that a smaller-value symbol placed immediately before a larger one indicates subtraction (e.g., IV = 4, IX = 9). Given a valid Roman numeral string, convert it to its integer value.

**Example 1:**

```
Input: s = "III"
Output: 3
```

**Example 2:**

```
Input: s = "LVIII"
Output: 58
Explanation: L=50, V=5, III=3, summed normally (no subtractive pairs here).
```

**Example 3:**

```
Input: s = "MCMXCIV"
Output: 1994
Explanation: M=1000, CM=900 (subtractive), XC=90 (subtractive), IV=4 (subtractive).
```

**Constraints:**

- 1 <= length of s <= ~15.
- s is guaranteed to represent a valid Roman numeral within the range 1 to 3999.

**Approach hint:** Scan left to right, mapping each symbol to its value; whenever the current symbol's value is less than the value of the symbol immediately following it, subtract it instead of adding it (this single rule naturally handles all the subtractive cases like IV, IX, XL, XC, CD, CM).

## Bit Manipulation (10)

### 1. Single Number

**Problem:** Given an array of integers where every element appears exactly twice except for one element that appears only once, find that single element. Aim for linear time and constant extra space.

**Example 1:**

```
Input: nums = [4,1,2,1,2]
Output: 4
```

**Example 2:**

```
Input: nums = [2,2,1]
Output: 1
```

**Constraints:**

- 1 <= array length <= ~30000 (odd length since exactly one element is unpaired).
- Values fit comfortably in a 32-bit signed integer.

**Approach hint:** XOR every element together — matching pairs cancel out to 0 since `x ^ x = 0`, leaving only the unique element.

---

### 2. Sum of Two Integers

**Problem:** Compute the sum of two integers without using the `+` or `-` operators.

**Example 1:**

```
Input: a = 1, b = 2
Output: 3
```

**Example 2:**

```
Input: a = -5, b = 7
Output: 2
```

**Constraints:**

- Values fit within standard 32-bit signed integer range.
- Inputs may be negative.

**Approach hint:** Use `XOR` to compute the sum of bits ignoring carry, and `AND` shifted left by 1 to compute the carry, then repeat combining these two results until there is no carry left (careful bit-masking is needed in languages without native fixed-width signed overflow behavior).

---

### 3. Number of 1 Bits

**Problem:** Given an unsigned integer, return the number of '1' bits it has in its binary representation (its Hamming weight).

**Example 1:**

```
Input: n = 11 (binary: 00000000000000000000000000001011)
Output: 3
```

**Example 2:**

```
Input: n = 128 (binary: 00000000000000000000000010000000)
Output: 1
```

**Constraints:**

- n is treated as a 32-bit unsigned integer.

**Approach hint:** Repeatedly clear the lowest set bit using `n & (n - 1)` and count how many times this can be done until n becomes 0 — this loop runs once per set bit rather than once per bit position.

---

### 4. Reverse Integer

**Problem:** Given a signed 32-bit integer, reverse its digits. If reversing causes the value to fall outside the signed 32-bit integer range, return 0 instead.

**Example 1:**

```
Input: x = 123
Output: 321
```

**Example 2:**

```
Input: x = -456
Output: -654
```

**Example 3:**

```
Input: x = 1563847412
Output: 0
Explanation: Reversed digits would be 2147483651, which exceeds the max 32-bit signed value (2147483647), so 0 is returned instead.
```

**Constraints:**

- x fits within a signed 32-bit integer (roughly -2^31 to 2^31 - 1).

**Approach hint:** Repeatedly pop the last digit off using modulo/division and build the reversed number digit by digit, checking before each multiply-and-add step whether the running result would overflow the 32-bit signed range.

---

### 5. Counting Bits

**Problem:** Given a non-negative integer `n`, return an array of length n+1 where the value at each index `i` is the number of set (1) bits in the binary representation of `i`.

**Example 1:**

```
Input: n = 2
Output: [0,1,1]
Explanation: 0 -> 0 bits, 1 -> 1 bit, 2 (binary 10) -> 1 bit.
```

**Example 2:**

```
Input: n = 5
Output: [0,1,1,2,1,2]
Explanation: 3 = 011 (2 bits), 4 = 100 (1 bit), 5 = 101 (2 bits).
```

**Constraints:**

- 0 <= n <= ~100000.

**Approach hint:** Use dynamic programming: the bit count of `i` equals the bit count of `i >> 1` (i.e., `i` with its lowest bit dropped) plus whatever `i`'s lowest bit is (`i & 1`), letting you fill the whole answer array in one linear pass.

---

### 6. Bitwise AND of Numbers Range

**Problem:** Given two integers `m` and `n` representing an inclusive range `[m, n]`, return the bitwise AND of all integers in that range.

**Example 1:**

```
Input: m = 5, n = 7
Output: 4
Explanation: 5 & 6 & 7 = 101 & 110 & 111 = 100 = 4.
```

**Example 2:**

```
Input: m = 0, n = 1
Output: 0
Explanation: Any AND involving 0 is 0.
```

**Constraints:**

- 0 <= m <= n <= 2^31 - 1.

**Approach hint:** As soon as m and n differ, at least one number in between will flip any differing lower bit to 0 eventually, so the answer is just the common binary prefix of m and n — repeatedly right-shift both numbers until they're equal, then shift the result back left by the same amount.

---

### 7. Add Binary

**Problem:** Given two binary strings, return their sum, also expressed as a binary string.

**Example 1:**

```
Input: a = "11", b = "1"
Output: "100"
```

**Example 2:**

```
Input: a = "1010", b = "1011"
Output: "10101"
```

**Constraints:**

- Each string has length up to roughly 10000 and contains only '0' and '1' characters, with no leading zeros (except the string "0" itself).

**Approach hint:** Simulate elementary-school binary addition from the rightmost digit leftward, tracking a carry bit at each step, and prepend a leading '1' at the end if a carry remains after the last column.

---

### 8. Minimum Array End

**Problem:** You need to construct a strictly increasing array of `n` positive integers such that the bitwise AND of every element in the array equals a given value `x`. Among all arrays satisfying this, return the smallest possible value for the last (largest) element.

**Example 1:**

```
Input: n = 3, x = 4
Output: 6
Explanation: One valid array is [4,5,6]: 4 & 5 & 6 = 4, and 6 is the smallest possible last value.
```

**Example 2:**

```
Input: n = 2, x = 7
Output: 15
Explanation: [7, 15] works (7 & 15 = 7); the bit positions already set in x=7 must stay set in every element, so extra "free" bits from n-1 have to be placed into x's zero-bit slots, and here that pushes the last value up to 15.
```

**Constraints:**

- 1 <= n <= ~10^8.
- 0 <= x <= ~10^8.

**Approach hint:** Every element must retain all bits already set in x, so treat x's 1-bits as "locked"; take the binary representation of (n - 1) and slot its bits, from least significant upward, into the positions where x currently has 0-bits, then OR that result with x to get the final answer.

---

### 9. Reverse Bits

**Problem:** Given a 32-bit unsigned integer, return the integer obtained by reversing the order of its bits.

**Example 1:**

```
Input: n = 00000010100101000001111010011100 (binary)
Output: 00111001011110000010100101000000 (binary), i.e. 964176192 in decimal
```

**Example 2:**

```
Input: n = 00000000000000000000000000000001 (binary), i.e. 1
Output: 10000000000000000000000000000000 (binary), i.e. 2147483648 in decimal
```

**Constraints:**

- Input and output are treated as 32-bit unsigned integers.

**Approach hint:** Iterate through all 32 bit positions, at each step shifting the result left and OR-ing in the current lowest bit of n, while shifting n right — effectively building the answer bit by bit in reverse order.

---

### 10. Missing Number

**Problem:** Given an array containing `n` distinct numbers taken from the range 0 to n (inclusive), find the one number in that range that is missing from the array.

**Example 1:**

```
Input: nums = [3,0,1]
Output: 2
Explanation: Range is [0,3]; 2 is the only number not present.
```

**Example 2:**

```
Input: nums = [0,1]
Output: 2
Explanation: n = 2 (array length), so the full range is [0,2], and 2 is missing.
```

**Constraints:**

- Array length n roughly 0 to 10000, all values distinct and within [0, n].

**Approach hint:** XOR every index 0..n together with every array value — matching pairs cancel out, leaving exactly the missing number (alternatively, subtract the array's sum from the expected sum n*(n+1)/2).

---