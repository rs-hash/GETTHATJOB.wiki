# Arrays & Hashing
## 1. [Contains Duplicate](https://leetcode.com/problems/contains-duplicate/description/) - [solution](https://neetcode.io/solutions/contains-duplicate)

```bash
Example
Input: nums = [1, 2, 3, 3]
Output: true

Input: nums = [1, 2, 3, 4]
Output: false
```

### Recommended Time & Space complexity
```bash
O(n) time and O(n) space, where n is the size of the input array
We can use a hash data structure like a hash set or hash map to store elements we've already seen
```

```javascript

 hasDuplicate(nums) {
        const seen = new Set();
        for (const num of nums) {
            if (seen.has(num)) {
                return true;
            }
            seen.add(num);
        }
        return false;
    }

Time complexity: O(n)
Space complexity: O(n)

```

```javascript

hasDuplicate(nums) {
        return new Set(nums).size < nums.length;
    }

Time complexity: O(n)
Space complexity: O(n)
```
## 2. [valid-anagram](https://leetcode.com/problems/valid-anagram/description/) -[solutions/valid-anagram](https://neetcode.io/solutions/valid-anagram)
```bash
Example 1:

Input: s = "anagram", t = "nagaram"

Output: true

Example 2:

Input: s = "rat", t = "car"

Output: false
```

### Recommended Time & Space Complexity
```bash
You should aim for a solution with O(n + m) time and O(1) space, where n is the length of the string s and m is the length of the string t.
```

```javascript

```

<details>
  <summary>Click to expand</summary>

  This is the hidden content that shows when the section is expanded.

  - You can add lists
  - Or even code blocks:

  ```javascript
  console.log("Hello, world!");
</details> ```