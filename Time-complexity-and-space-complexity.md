## TIME COMPLEXITY
Big-O | Name | Example Algorithm Type
-- | -- | --
O(1) | Constant Time | Hash lookup, simple arithmetic
O(log n) | Logarithmic Time | Binary search
O(n) | Linear Time | Single loop, linear scan
O(n log n) | Linearithmic Time | Merge sort, quicksort (average)
O(n²) | Quadratic Time | Nested loops (e.g., bubble sort)
O(n³) | Cubic Time | Triple nested loops
O(2ⁿ) | Exponential Time | Brute-force recursion, subsets
O(n!) | Factorial Time | Permutations (e.g., traveling salesman)

## Space complexity

Big-O | Name | Example Scenario
-- | -- | --
O(1) | Constant Space | In-place sorting, two-pointer techniques
O(log n) | Logarithmic Space | Recursion (e.g., binary search stack)
O(n) | Linear Space | Arrays, hash maps, etc.
O(n log n) | Linearithmic Space | Merge sort (non-in-place)
O(n²) | Quadratic Space | 2D arrays, dynamic programming tables
O(2ⁿ) | Exponential Space | Storing all subsets
O(n!) | Factorial Space | Storing all permutations

## Data Structures Time Complexity

| Data Structure      | Access     | Search     | Insert     | Delete     |
|---------------------|------------|------------|------------|------------|
| Array               | O(1)       | O(n)       | O(n)       | O(n)       |
| Linked List (Singly/Doubly) | O(n)   | O(n)       | O(1)       | O(1)       |
| Stack               | O(n)       | O(n)       | O(1)       | O(1)       |
| Queue               | O(n)       | O(n)       | O(1)       | O(1)       |
| Hash Table / Hash Map | N/A     | O(1)*      | O(1)*      | O(1)*      |
| Binary Search Tree (BST) | O(log n) | O(log n) | O(log n) | O(log n) |
| Balanced BST (AVL, Red-Black) | O(log n) | O(log n) | O(log n) | O(log n) |
| Heap (Min/Max)      | O(1)       | O(n)       | O(log n)   | O(log n)   |
| Trie (Prefix Tree)  | N/A        | O(k)       | O(k)       | O(k)       |
| Set                 | N/A        | O(1)*      | O(1)*      | O(1)*      |

