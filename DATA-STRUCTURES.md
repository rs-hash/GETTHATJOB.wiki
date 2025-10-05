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
