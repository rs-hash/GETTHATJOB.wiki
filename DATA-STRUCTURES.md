

# 🧠 Data Structures & Algorithms — Core Patterns & Identification Guide

> A practical reference for engineers to quickly recognize which **data structure** or **algorithmic pattern** fits a problem.

---

<details>
<summary>🧱 Data Structure Patterns</summary>

| # | Data Structure | When to Use / How to Identify | Common Problems / Examples |
|---|----------------|-------------------------------|-----------------------------|
| **1** | **Stack (LIFO)** | Problem involves **reversing**, **nested structures**, **matching pairs**, or **undo/redo** logic. | Valid Parentheses, Min Stack, Decode String, Next Greater Element, Simplify Path |
| **2** | **Queue (FIFO)** | Problem involves **processing in order** or **first come, first served** behavior. | Implement Stack using Queues, Rotten Oranges, Sliding Window, BFS |
| ... | ... | ... | ... |

</details>

---

<details>
<summary>⚙️ Algorithmic Pattern Quick Reference</summary>

| # | Algorithm Type | When to Think of It | Core Logic / Idea |
|---|----------------|---------------------|--------------------|
| **1** | **DFS** | Explore all paths deeply. | Use recursion or stack. |
| **2** | **BFS** | Shortest path or minimum steps. | Use queue; level-by-level. |
| ... | ... | ... | ... |

</details>

---

<details>
<summary>🧩 Problem Recognition by Keyword Clues</summary>

| Keyword or Phrase | Likely Pattern |
|--------------------|----------------|
| “balanced”, “matching”, “valid” | Stack |
| “shortest path”, “levels” | BFS |
| “window”, “substring” | Sliding Window |

</details>

> A practical reference for engineers to quickly recognize which **data structure** or **algorithmic pattern** fits a problem.

---

## 🧱 Data Structure Patterns

| # | Data Structure | When to Use / How to Identify | Common Problems / Examples |
|---|----------------|-------------------------------|-----------------------------|
| **1** | **Stack (LIFO)** | Problem involves **reversing**, **nested structures**, **matching pairs**, or **undo/redo** logic. | Valid Parentheses, Min Stack, Decode String, Next Greater Element, Simplify Path |
| **2** | **Queue (FIFO)** | Problem involves **processing in order** or **first come, first served** behavior. | Implement Stack using Queues, Rotten Oranges, Sliding Window, BFS |
| **3** | **Deque (Double-ended Queue)** | Need to **add/remove from both ends** efficiently (often in sliding window problems). | Sliding Window Maximum, Moving Average |
| **4** | **Linked List** | Dynamic data with frequent insertions/deletions, or when traversal/sequence manipulation is needed. | Reverse Linked List, Detect Cycle, Merge Two Sorted Lists, Reorder List |
| **5** | **Hash Map / Hash Set** | Fast **lookup**, **counting**, or **duplicate detection**. | Two Sum, Group Anagrams, LRU Cache, Longest Substring Without Repeating Characters |
| **6** | **Heap / Priority Queue** | Need to **find min/max quickly** or **process by priority/order**. | Kth Largest Element, Merge K Sorted Lists, Top K Frequent Elements, Median Finder |
| **7** | **Tree (Binary Tree, BST)** | Problems about **hierarchy**, **recursion**, or **relationships** (parent-child). | Traversals (Inorder/Preorder/Postorder), Lowest Common Ancestor, Validate BST |
| **8** | **Graph** | Problems involving **connections**, **paths**, or **networks**. | DFS, BFS, Dijkstra’s Algorithm, Topological Sort, Detect Cycle |
| **9** | **Trie (Prefix Tree)** | **Word/prefix search**, **autocomplete**, or **dictionary**-like problems. | Implement Trie, Word Search II, Replace Words |
| **10** | **Union-Find (Disjoint Set)** | Need to **track connected components** or **merge sets efficiently**. | Number of Islands, Kruskal’s MST, Redundant Connection |
| **11** | **Array / Two Pointers** | Linear data, often **sorted** or requiring **in-place** transformation. | Two Sum II, Move Zeroes, Container With Most Water, Remove Duplicates |
| **12** | **Matrix / Grid** | 2D traversal, spatial movement, or game board problems. | Number of Islands, Game of Life, Spiral Matrix |
| **13** | **String** | Pattern matching, substring search, or character frequency analysis. | Longest Palindrome, Anagrams, KMP Algorithm, Sliding Window Substring |
| **14** | **Dynamic Programming (DP Table / Memoization)** | Problem has **overlapping subproblems** and **optimal substructure**. | Fibonacci, Climbing Stairs, Coin Change, Longest Common Subsequence |
| **15** | **Greedy Algorithms** | Choose the **best local option** at each step — often optimization or scheduling problems. | Interval Scheduling, Jump Game, Huffman Encoding |
| **16** | **Backtracking / Recursion** | Problem requires **exploring all possibilities** or **building combinations/permutations**. | Subsets, Permutations, N-Queens, Sudoku Solver |
| **17** | **Divide and Conquer** | Problem can be **split into independent subproblems**, then combined. | Merge Sort, Quick Sort, Binary Search |
| **18** | **Binary Search (on array or answer)** | Input is **sorted**, or you can phrase question as “find smallest/largest X satisfying condition”. | Search in Rotated Array, Find Peak Element, Minimum in Rotated Sorted Array |
| **19** | **Sliding Window** | Find **subarray/substring** that satisfies a condition (sum, unique chars, etc.). | Longest Substring Without Repeating, Minimum Window Substring |
| **20** | **Topological Sort** | Ordering tasks with **dependencies** (DAGs). | Course Schedule, Build Order, Dependency Resolution |

---

## ⚙️ Algorithmic Pattern Quick Reference

| # | Algorithm Type | When to Think of It | Core Logic / Idea |
|---|----------------|---------------------|--------------------|
| **1** | **DFS (Depth First Search)** | Explore all paths deeply (trees, graphs, recursion). | Use stack or recursion; go deep before wide. |
| **2** | **BFS (Breadth First Search)** | Shortest path or minimum steps. | Use queue; level-by-level traversal. |
| **3** | **Binary Search** | Sorted data or monotonic condition. | Divide range in half each step. |
| **4** | **Two Pointers** | Compare/move through sorted arrays or strings. | One pointer moves ahead, one lags or scans. |
| **5** | **Sliding Window** | Optimize contiguous subarray/substring problems. | Expand & shrink window to meet condition. |
| **6** | **Recursion** | Nested structure (tree, DFS). | Base case + smaller subproblem call. |
| **7** | **Dynamic Programming** | Optimal substructure + overlapping subproblems. | Cache previous results to avoid recomputation. |
| **8** | **Greedy** | Always pick best immediate option. | Local choices lead to global optimum. |
| **9** | **Backtracking** | Try all possible combinations with pruning. | Recursive search + undo step (pop). |
| **10** | **Union-Find / DSU** | Detect connectivity, grouping, or cycles. | Union sets + find representative parent. |

---

## 🧩 Problem Recognition by Keyword Clues

| Keyword or Phrase | Likely Pattern |
|--------------------|----------------|
| “balanced”, “matching”, “valid” | Stack |
| “undo”, “redo”, “back” | Stack / History |
| “first come, first served” | Queue |
| “shortest path”, “levels” | BFS |
| “deep”, “recursive”, “traverse” | DFS / Recursion |
| “next greater/smaller” | Monotonic Stack |
| “subarray”, “substring”, “window” | Sliding Window |
| “sorted”, “min/max”, “binary condition” | Binary Search |
| “connected components”, “islands” | DFS / Union-Find |
| “prefix”, “dictionary”, “autocomplete” | Trie |
| “dependencies”, “order” | Topological Sort |
| “maximize/minimize” | Greedy / DP |
| “ways”, “count”, “longest/shortest” | Dynamic Programming |
| “combinations”, “permutations”, “all possibilities” | Backtracking |
| “merge”, “split”, “half” | Divide and Conquer |

---

## 🧩 Example Mapping: Common Problems → Core Pattern

| Problem | Pattern | Key DS/Algo |
|----------|----------|--------------|
| Valid Parentheses | Matching | Stack |
| Two Sum | Lookup | Hash Map |
| Reverse Linked List | Traversal | Linked List |
| Level Order Traversal | Layered | BFS + Queue |
| Binary Tree Inorder | Recursive / Iterative | Stack or Recursion |
| Course Schedule | Dependency | Topological Sort |
| Longest Substring Without Repeating | Window | Sliding Window + Hash Map |
| Kth Largest Element | Priority | Heap |
| Merge Intervals | Sorting + Merge | Greedy |
| Coin Change | Optimal | Dynamic Programming |
| Subsets / Permutations | Explore All | Backtracking |
| Number of Islands | Connected Components | DFS / BFS |
| Trapping Rain Water | Boundary Logic | Monotonic Stack |
| Search in Rotated Array | Divide Range | Binary Search |
| Word Search II | Prefix Search | Trie + Backtracking |

---

## 🧭 Quick Rule of Thumb

| Problem Type | Think Of |
|---------------|-----------|
| **Nested / Balanced** | Stack |
| **Sequential / Order-Based** | Queue |
| **Relationships / Hierarchy** | Tree |
| **Connections / Networks** | Graph |
| **Optimal Choice / State** | Dynamic Programming |
| **Exploring All Paths** | Backtracking |
| **Finding Boundaries / Min/Max** | Binary Search or Greedy |
| **Sorted + Fast Lookup** | Binary Search Tree / Heap |
| **Prefix or Text Search** | Trie |
| **Disjoint Groups** | Union-Find |

---

✅ **Tip:**  
When you read a new problem, ask yourself:  
> “What is the *core relationship* between elements — sequence, hierarchy, or connection?”  

That answer almost always points to the **right data structure** and **pattern**.

<details>
<summary><h2> 1. 🧠 Stack — Complete Guide</h2></summary>

---

## 🚀 1. What Is a Stack?

A **Stack** is a **linear data structure** that follows the principle:

> **LIFO** — *Last In, First Out.*

**Analogy:** Think of a stack of plates — you can only remove (pop) the top plate first.

---

## ⚙️ 2. Core Operations

| Operation | Description |
|------------|--------------|
| `push(x)` | Add element to top |
| `pop()` | Remove element from top |
| `peek()` | View top element |
| `isEmpty()` | Check if empty |
| `size()` | Number of elements |

```js
class Stack {
  constructor() {
    this.items = [];
  }

  push(element) {
    this.items.push(element);
  }

  pop() {
    if (this.isEmpty()) throw new Error("Stack Underflow");
    return this.items.pop();
  }

  peek() {
    return this.items[this.items.length - 1];
  }

  isEmpty() {
    return this.items.length === 0;
  }

  size() {
    return this.items.length;
  }
}


```
## 🧩 3. Why Stacks Matter (Front-End Context)

| Use Case | Description |
|-----------|-------------|
| **Undo/Redo** | Editor actions stored in stack |
| **Browser History** | Back/forward navigation stacks |
| **Call Stack (JS runtime)** | Function execution management |
| **Bracket Matching** | Syntax/validation |
| **DOM Traversal (DFS)** | Recursive tree rendering |

---

## 🧠 4. JavaScript Call Stack Example

```js
function first() {
  console.log('First');
  second();
  console.log('Back to first');
}

function second() {
  console.log('Second');
}

first();
```

**Call Stack sequence:**
* push first()
* push second()
* pop second()
* pop first()


---

## 💡 5. Common Stack Interview Problems

### 🔁 Reverse a String

```js
function reverseString(str) {
  const stack = [];
  for (let ch of str) stack.push(ch);
  let reversed = '';
  while (stack.length) reversed += stack.pop();
  return reversed;
}

console.log(reverseString("hello")); // "olleh"
```

---

### ✅ Valid Parentheses

```js
function isValidParentheses(s) {
  const stack = [];
  const map = { ')': '(', ']': '[', '}': '{' };

  for (let ch of s) {
    if (['(', '[', '{'].includes(ch)) stack.push(ch);
    else if (stack.pop() !== map[ch]) return false;
  }

  return stack.length === 0;
}

console.log(isValidParentheses("([{}])")); // true
```

---

### 📉 Min Stack
```js
class MinStack {
  constructor() {
    this.stack = [];
    this.minStack = [];
  }

  push(x) {
    this.stack.push(x);
    const min = this.minStack.length ? Math.min(x, this.getMin()) : x;
    this.minStack.push(min);
  }

  pop() {
    this.stack.pop();
    this.minStack.pop();
  }

  top() {
    return this.stack[this.stack.length - 1];
  }

  getMin() {
    return this.minStack[this.minStack.length - 1];
  }
}
```

---

### 🧮 Evaluate Postfix Expression
```js
function evaluatePostfix(expr) {
  const stack = [];
  const tokens = expr.split(' ');

  for (let token of tokens) {
    if (!isNaN(token)) stack.push(Number(token));
    else {
      const b = stack.pop();
      const a = stack.pop();
      switch (token) {
        case '+': stack.push(a + b); break;
        case '-': stack.push(a - b); break;
        case '*': stack.push(a * b); break;
        case '/': stack.push(a / b); break;
      }
    }
  }
  return stack.pop();
}

console.log(evaluatePostfix("2 3 1 * + 9 -")); // -4
```

---

### ⚡ Next Greater Element
```js
function nextGreaterElements(nums) {
  const result = Array(nums.length).fill(-1);
  const stack = [];

  for (let i = 0; i < nums.length; i++) {
    while (stack.length && nums[i] > nums[stack[stack.length - 1]]) {
      const idx = stack.pop();
      result[idx] = nums[i];
    }
    stack.push(i);
  }
  return result;
}

console.log(nextGreaterElements([2, 1, 2, 4, 3]));
// [4, 2, 4, -1, -1]
```

---

### 🌐 Browser History Simulation
```js
class BrowserHistory {
  constructor(homepage) {
    this.backStack = [];
    this.forwardStack = [];
    this.current = homepage;
  }

  visit(url) {
    this.backStack.push(this.current);
    this.current = url;
    this.forwardStack = [];
  }

  back() {
    if (!this.backStack.length) return this.current;
    this.forwardStack.push(this.current);
    this.current = this.backStack.pop();
    return this.current;
  }

  forward() {
    if (!this.forwardStack.length) return this.current;
    this.backStack.push(this.current);
    this.current = this.forwardStack.pop();
    return this.current;
  }
}
```

---

## 🧮 6. Complexity

| Operation | Time | Space |
|------------|------|--------|
| `push()` | O(1) | O(n) |
| `pop()` | O(1) | O(n) |
| `peek()` | O(1) | O(1) |
| `isEmpty()` | O(1) | O(1) |
| `size()` | O(1) | O(1) |

---

## ⚔️ 7. Advanced Concepts

| Concept | Description | Use Case |
|----------|--------------|----------|
| **Monotonic Stack** | Stack maintaining order (inc/dec) | Next Greater Element |
| **Double Stack** | Undo/Redo or Min/Max tracking | Editors, browsers |
| **Two-in-One Stack** | Shared memory for two stacks | Space optimization |
| **Simulating Recursion** | Iterative DFS | DOM tree traversal |

### Example — Monotonic Stack (Stock Span)
```js
function stockSpan(prices) {
  const stack = []; // [index, price]
  const result = [];

  for (let i = 0; i < prices.length; i++) {
    while (stack.length && stack[stack.length - 1][1] <= prices[i]) stack.pop();
    result[i] = stack.length === 0 ? i + 1 : i - stack[stack.length - 1][0];
    stack.push([i, prices[i]]);
  }

  return result;
}

console.log(stockSpan([100, 80, 60, 70, 60, 75, 85]));
// [1, 1, 1, 2, 1, 4, 6]
```

---

## 🧱 8. React Example — Undo/Redo Stack

```js
function useUndo(initialValue) {
  const [present, setPresent] = React.useState(initialValue);
  const past = React.useRef([]);
  const future = React.useRef([]);

  const undo = () => {
    if (!past.current.length) return;
    future.current.push(present);
    setPresent(past.current.pop());
  };

  const redo = () => {
    if (!future.current.length) return;
    past.current.push(present);
    setPresent(future.current.pop());
  };

  const set = (val) => {
    past.current.push(present);
    future.current = [];
    setPresent(val);
  };

  return { present, set, undo, redo };
}
```

---

## 🧠 9. Interview Checklist

✅ Understand LIFO principle  
✅ Implement Stack manually  
✅ Know stack operations & complexities  
✅ Practice real-world use cases  
✅ Learn call stack & recursion  
✅ Master monotonic stacks  
✅ Apply in React / UI problems  

---

## 🏁 10. Practice Problems

1. Reverse a string  
2. Valid parentheses  
3. Min stack  
4. Evaluate postfix  
5. Next greater element  
6. Daily Temperatures  
7. Decode string (`"3[a2[c]]"`)  
8. Simplify path (`"/a/./b/../../c/"`)  
9. Largest rectangle in histogram  
10. Undo/Redo system  

---

</details>


