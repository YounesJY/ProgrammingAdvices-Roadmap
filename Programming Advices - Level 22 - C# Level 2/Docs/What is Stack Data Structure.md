# What is Stack Data Structure?

## 1. Definition

A **Stack** is a linear data structure that follows the **<mark>LIFO (Last-In, First-Out)</mark>** principle. The last element added to the stack is the first one to be removed.

Think of it like a stack of plates: you add a plate to the top, and you take a plate from the top. You cannot access the plates at the bottom without removing the ones above them first.

---

## 2. Core Operations

| Operation   | Description                                              | Complexity |
| ----------- | -------------------------------------------------------- | ---------- |
| **Push**    | Adds an element to the top of the stack.                 | O(1)       |
| **Pop**     | Removes and returns the element at the top of the stack. | O(1)       |
| **Peek**    | Returns the top element without removing it.             | O(1)       |
| **IsEmpty** | Checks if the stack has no elements.                     | O(1)       |

---

## 3. Stack in C#

C# provides **<mark>two implementations</mark>**:

- `System.Collections.Generic.Stack<T>` (**<mark>The modern, generic standard</mark>**)
- `System.Collections.Stack` (**<mark>Legacy, non-generic, uses `object`</mark>**)

### Basic Example

```csharp
using System;
using System.Collections.Generic;

class Program
{
    static void Main()
    {
        Stack<int> stack = new Stack<int>();

        // Push (Add to top)
        stack.Push(10);
        stack.Push(20);
        stack.Push(30);

        // Peek (Look at top)
        Console.WriteLine($"Top element: {stack.Peek()}"); // 30

        // Pop (Remove from top)
        Console.WriteLine($"Popped: {stack.Pop()}"); // 30
        Console.WriteLine($"Popped: {stack.Pop()}"); // 20

        // Count
        Console.WriteLine($"Elements left: {stack.Count}"); // 1
    }
}
```

---

## 4. Internal Implementation

`Stack<T>` **<mark>is <u>backed</u> by an <u>array</u></mark>** (`T[] _array`).

- **Push** adds to the end of the array. **<mark>If</mark>** the array is full, it doubles in capacity.
- **Pop** removes from the end of the array.
- **<mark>It is <u>highly efficient</u> because it <u>never has to shift elements</u></mark>** (unlike `List<T>.RemoveAt(0)`).

---

## 5. Real-World Use Cases

- **<mark>Undo/Redo mechanisms</mark>:** Every action is pushed onto an undo stack. Undo pops the last action.
- **<mark>Browser History</mark>:** "Back" pops the last visited URL. (Real browsers actually use two stacks—Back and Forward—or a doubly linked list, because you also need to go forward again).
- **<mark>Call Stack</mark>:** The runtime uses a stack to track function calls and local variables.
- **<mark>Expression Evaluation</mark>:** Compilers use stacks to evaluate mathematical expressions (e.g., converting Infix to Postfix).
- **<mark>Backtracking Algorithms</mark>:** Navigating mazes, solving puzzles (like Sudoku), or DFS (Depth-First Search) in graphs.

---

📌 **Summary**

| Question           | Answer                                            |
| ------------------ | ------------------------------------------------- |
| Principle          | LIFO (Last-In, First-Out)                         |
| Namespace          | `System.Collections.Generic`                      |
| Internal Structure | Array                                             |
| Add element        | `Push(item)`                                      |
| Remove element     | `Pop()`                                           |
| View top           | `Peek()`                                          |
| Complexity         | O(1) for Push, Pop, and Peek                      |
| Use Cases          | Undo/Redo, Call Stack, DFS, Expression Evaluation |
