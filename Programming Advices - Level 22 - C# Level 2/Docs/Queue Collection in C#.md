# Queue Collection in C#

## 1. Definition

A **Queue** is a linear data structure that follows the **<mark>FIFO (First-In, First-Out)</mark>** principle. The first element added is the first one removed. It resembles a line of people waiting for service.

---

## 2. Core Operations

| Method          | Description                                    | Complexity     |
| --------------- | ---------------------------------------------- | -------------- |
| `Enqueue(item)` | Adds an element to the end.                    | O(1) amortized |
| `Dequeue()`     | Removes and returns the element at the front.  | O(1)           |
| `Peek()`        | Returns the front element without removing it. | O(1)           |
| `Clear()`       | Removes all elements.                          | O(n)           |
| `Count`         | Returns the number of elements.                | O(1)           |

`Dequeue()` and `Peek()` **<mark>throw</mark>** `InvalidOperationException` if the queue is empty. Use `TryDequeue(out T item)` and `TryPeek(out T item)` **<mark>for <u>safe</u> access</mark>**.

---

## 3. Full Example

```csharp
using System;
using System.Collections.Generic;

class Program
{
    static void Main(string[] args)
    {
        Queue<string> queue = new Queue<string>();

        queue.Enqueue("Alice");
        queue.Enqueue("Bob");
        queue.Enqueue("Charlie");

        Console.WriteLine("First in line: " + queue.Peek());

        Console.WriteLine("Served: " + queue.Dequeue());
        Console.WriteLine("Served: " + queue.Dequeue());

        if (queue.Count == 0)
        {
            Console.WriteLine("Queue is empty.");
        }
        else
        {
            Console.WriteLine("First in line: " + queue.Peek());
        }

        queue.Clear();
        
        Console.ReadKey();
    }
}
```

**Output**

```
First in line: Alice
Served: Alice
Served: Bob
First in line: Charlie
```

---

## 4. Internal Implementation: Circular Array

The C# `Queue<T>` is backed by a **<mark><u>circular array</u></mark>**, **<mark><u>not</u> a normal array or a linked list</mark>**. 

If it used a normal array, `Dequeue()` (removing the first element) **<mark><u>would require</u> <u>shifting</u> <u>every subsequent element</u></mark>** one slot to the left, making it O(n). 

To achieve O(1) `Dequeue()`, it uses a `_head` index and a `_tail` index:

- `Enqueue` increments `_tail` and places the item.
- `Dequeue` simply increments `_head` (logically removing the item).
- When `_tail` reaches the end of the array, it wraps around to index `0` if there is space at the front.

This makes it a "circular" array without physically shifting any memory.

---

## 5. Queue vs Linked List

A pasted comment asks: *"Isn't it better to use a Linked List instead of an array?"*

While a `LinkedList<T>` also provides O(1) enqueue and dequeue, an array-backed `Queue<T>` is **<mark>generally <u>faster</u> in practice</mark>**:

- **Cache Locality:** **<mark>Arrays store elements <u>contiguously</u> in memory</mark>**, making **<mark>CPU cache lookups <u>extremely fast</u></mark>**. Linked lists **<mark>scatter nodes <u>across the heap</u></mark>**, **<mark>causing cache <u>misses</u></mark>**.
- **Memory Overhead:** Each node in a linked list **<mark>requires <u>extra memory</u></mark>** for the `Next` (and `Previous`) pointers. An array only stores the elements.
- **Garbage Collection:** A `Queue<T>` (array-based) **<mark>puts <u>less pressure</u> on the GC</mark>** compared to a `LinkedList<T>`, which allocates a new node object for every single `Enqueue`.

---

## 6. Real-World Use Cases

- **<mark>Breadth-First Search (BFS)</mark>:** Traversing graphs level by level.
- **<mark>Task Scheduling</mark>:** Managing jobs in the exact order they were received.
- **<mark>Resource Sharing</mark>:** Managing access to a shared resource (like a printer) among multiple threads.
- **<mark>Message Queues</mark>:** Buffering messages between producers and consumers.

---

📌 **Summary**

| Question                | Answer                              |
| ----------------------- | ----------------------------------- |
| Principle               | FIFO (First-In, First-Out)          |
| Internal Structure      | Circular Array                      |
| Add element             | `Enqueue(item)`                     |
| Remove element          | `Dequeue()`                         |
| View front              | `Peek()`                            |
| Complexity              | O(1) for Enqueue, Dequeue, and Peek |
| Safe alternatives       | `TryDequeue`, `TryPeek`             |
| Thread-safe alternative | `ConcurrentQueue<T>`                |
