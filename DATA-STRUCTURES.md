# 📚 Data Structures for Senior Front-End Engineers

<details>
<summary><h2>🧠 Stack — Complete Guide</h2></summary>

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

<pre><code class="language-js">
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
</code></pre>

---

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

<pre><code class="language-js">
function first() {
  console.log('First');
  second();
  console.log('Back to first');
}

function second() {
  console.log('Second');
}

first();
</code></pre>

**Call Stack sequence:**
* push first()
* push second()
* pop second()
* pop first()


---

## 💡 5. Common Stack Interview Problems

### 🔁 Reverse a String
<pre><code class="language-js">
function reverseString(str) {
  const stack = [];
  for (let ch of str) stack.push(ch);
  let reversed = '';
  while (stack.length) reversed += stack.pop();
  return reversed;
}

console.log(reverseString("hello")); // "olleh"
</code></pre>

---

### ✅ Valid Parentheses
<pre><code class="language-js">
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
</code></pre>

---

### 📉 Min Stack
<pre><code class="language-js">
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
</code></pre>

---

### 🧮 Evaluate Postfix Expression
<pre><code class="language-js">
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
</code></pre>

---

### ⚡ Next Greater Element
<pre><code class="language-js">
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
</code></pre>

---

### 🌐 Browser History Simulation
<pre><code class="language-js">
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
</code></pre>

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
<pre><code class="language-js">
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
</code></pre>

---

## 🧱 8. React Example — Undo/Redo Stack

<pre><code class="language-js">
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
</code></pre>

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


