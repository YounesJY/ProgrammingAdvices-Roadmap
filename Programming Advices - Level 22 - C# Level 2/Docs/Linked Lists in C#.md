# Linked Lists in C#

## 1. Singly Linked List

### 1.1 Definition

A **Singly Linked List** is a linear data structure where each element (called a **<mark>Node</mark>**) contains two things:

1. **Data**: The actual value.
2. **Next**: A reference (pointer) to the next node in the sequence.

Unlike arrays, the elements are **<mark><u>not</u> stored contiguously in memory</mark>**. They are **<mark>scattered across <u>the heap</u></mark>**, connected only by the `Next` pointers.

### 1.2 Structure

```text
[Head] -> [Data | Next] -> [Data | Next] -> [Data | Next] -> [null]
```

### 1.3 Time Complexities

- **Access (by index):** O(n) — You must start at the Head and walk through the nodes.
- **Search:** O(n)
- **Insert at Head:** O(1) — Just point the new node's `Next` to the current Head.
- **Insert at Tail:** O(n) — You must traverse to the end to find the last node (unless you keep a `Tail` reference).
- **Delete at Head:** O(1)
- **Delete by Value:** O(n) — You must find the node first, then update the previous node's `Next` pointer.

### 1.4 C# Example

C# provides `LinkedList<T>`, which is actually **<mark>a doubly linked list</mark>** (covered below). To understand the singly linked list concept, here is a manual implementation:

```csharp
public class Node<T>
{
    public T Data { get; set; }
    public Node<T>? Next { get; set; }
    
    public Node(T data) => Data = data;
}

public class SinglyLinkedList<T>
{
    public Node<T>? Head { get; private set; }

    public void AddFirst(T data)
    {
        var newNode = new Node<T>(data);
        newNode.Next = Head;
        Head = newNode;
    }

    public void Print()
    {
        var current = Head;
        while (current != null)
        {
            Console.Write(current.Data + " -> ");
            current = current.Next;
        }
        Console.WriteLine("null");
    }
}
```

---

## 2. Doubly Linked List

### 2.1 Definition

A **Doubly Linked List** is a linked list where each node contains **<mark>two pointers</mark>**: one to the next node, and one to the previous node.

### 2.2 Structure

```text
[null] <- [Prev | Data | Next] <-> [Prev | Data | Next] <-> [Prev | Data | Next] -> [null]
```

### 2.3 Advantages over Singly Linked List

- You can traverse the list **<mark><u>backwards</u></mark>**.
- Deleting a node is faster (O(1) if you already have a reference to the node) because you don't need to search for the previous node. The node itself knows who the previous node is.

### 2.4 C# Implementation (`System.Collections.Generic.LinkedList<T>`)

The C# BCL provides **<mark>a <u>built-in</u> doubly linked list</mark>**. The nodes are of type `LinkedListNode<T>`.

```csharp
using System;
using System.Collections.Generic;

class Program
{
    static void Main()
    {
        LinkedList<string> list = new LinkedList<string>();
        
        // Add to the end
        list.AddLast("Middle");
        
        // Add to the beginning
        list.AddFirst("First");
        
        // Add after a specific node
        var middleNode = list.Find("Middle");
        list.AddAfter(middleNode, "Last");

        foreach (var item in list)
        {
            Console.Write(item + " <-> ");
        }
        // Output: First <-> Middle <-> Last <->
    }
}
```

---

## 3. Circular Linked List

### 3.1 Definition

A **Circular Linked List** is a linked list where the **<mark>last node <u>points back</u> to the first node</mark>** (the Head) instead of pointing to `null`. This creates a continuous loop.

### 3.2 Structure

```text
[Data | Next] -> [Data | Next] -> [Data | Next]
      ^                                  |
      |__________________________________|
```

**<mark>It can be <u>singly circular</u> or <u>doubly circular</u></mark>**.

### 3.3 Use Cases

- **<mark>Round-Robin Scheduling</mark>:** CPU scheduling algorithms where processes take turns in a loop.
- **<mark>Music Playlists</mark>:** Repeating a playlist endlessly.
- **<mark>Buffering</mark>:** Circular buffers for streaming data.
- **<mark>Multiplayer Board Games</mark>:** Turning taking in a circle.

> **Sorting large datasets**
>
> Linked lists **<mark>are <u>terrible</u></mark>** for sorting large datasets because **<mark>they <u>do not</u> support random access</mark>** (O(n) traversal). Sorting algorithms like QuickSort and MergeSort **<mark>rely heavily on <u>jumping to specific indices</u></mark>** or dividing arrays in half, which is O(1) in arrays but O(n) in linked lists. 
>
> While you *can* sort a linked list (MergeSort is the most efficient way to do it), it is never the *preferred* data structure for sorting large datasets. 
>
> The other three are common use cases:
>
> - **<mark>Dynamic data structures</mark>:** Linked lists are the foundational concept for building custom stacks, queues, and graphs.
> - **<mark>Memory allocation</mark>:** Many OS-level memory managers use linked lists (or variants) to track free memory blocks.
> - **<mark>Hash tables</mark>:** The standard textbook way to resolve hash collisions is "separate chaining" which uses a linked list at each bucket index (though real C# `Dictionary` uses arrays for this, it is a standard academic use case).

### 3.4 Implementation (Manual)

```csharp
public class CircularLinkedList<T>
{
    public Node<T>? Head { get; private set; }

    public void Add(T data)
    {
        var newNode = new Node<T>(data);
        if (Head == null)
        {
            Head = newNode;
            newNode.Next = Head; // Points to itself
        }
        else
        {
            var current = Head;
            while (current.Next != Head) // Stop before looping back
            {
                current = current.Next;
            }
            current.Next = newNode;
            newNode.Next = Head; // Point back to Head
        }
    }
}
```

---

## 4. The Performance Comparison: Linked Lists vs Arrays (`List<T>`)

Since you already know `List<T>` (**<mark>which is <u>array-backed</u></mark>**), here is why you would choose a Linked List:

| Aspect                      | Array / `List<T>`                           | `LinkedList<T>`                                        |
| --------------------------- | ------------------------------------------- | ------------------------------------------------------ |
| **Memory Layout**           | Contiguous                                  | Scattered (Heap)                                       |
| **Access by Index**         | **<mark>O(1)</mark>** (Fast)                | O(n) (Slow)                                            |
| **Insert/Remove at Middle** | O(n) (Requires shifting)                    | **<mark>O(1)</mark>** (If you have the node reference) |
| **Insert/Remove at Ends**   | O(1) (Amortized)                            | O(1)                                                   |
| **Memory Overhead**         | **<mark><u>Low</u></mark>** (just the data) | High (Data + 2 Pointers per node)                      |
| **CPU Cache**               | **<mark><u>Cache-friendly</u></mark>**      | Cache-unfriendly (Cache misses)                        |

### The "Why use a Linked List?" Rule

Despite what computer science classes teach, `LinkedList<T>` is **<mark><u>rarely used</u> in modern C# enterprise development</mark>**. 

Because arrays are contiguous, iterating over a `List<T>` is **<mark><u>incredibly fast</u> due to <u>CPU caching</u></mark>**. Linked lists **<mark>cause "<u>Cache Misses</u>"</mark>** because the nodes **<mark>are <u>scattered randomly</u> in memory</mark>**. 

**Use `LinkedList<T>` <mark><u>only</u></mark> when:**

1. You are constantly inserting and removing items in the middle of a massive collection.
2. You already hold a reference to the node you want to remove.

**<mark>For <u>99%</u> of C# applications, `List<T>` is <u>the better choice</u></mark>**.

---

📌 **Summary**

| Type         | Pointers                     | Traversal            |
| ------------ | ---------------------------- | -------------------- |
| **Singly**   | `Next` only                  | Forward only         |
| **Doubly**   | `Prev` and `Next`            | Forward and backward |
| **Circular** | `Next` (last points to head) | Loops infinitely     |
