# Linked List Collection in C#

## 1. Basic Example

```csharp
using System;
using System.Collections.Generic;

class Program
{
    static void Main(string[] args)
    {
        LinkedList<int> linkedList = new LinkedList<int>();

        // Insertion
        linkedList.AddLast(1);
        linkedList.AddLast(2);
        linkedList.AddLast(3);

        // Traversal
        Console.WriteLine("Linked List:");
        foreach (var item in linkedList)
            Console.WriteLine(item);

        // Deletion
        linkedList.Remove(2);

        // Search
        if (linkedList.Contains(3))
            Console.WriteLine("Element 3 found.");
        else
            Console.WriteLine("Element 3 not found.");
        
        Console.ReadKey();
    }
}
```

**Output**

```
Linked List:
1
2
3
Element 3 found.
```

---

## 2. Core Operations

C#'s `LinkedList<T>` is a **<mark><u>doubly linked list</u></mark>**.

| Method                  | Description                                        | Complexity |
| ----------------------- | -------------------------------------------------- | ---------- |
| `AddFirst(item)`        | Inserts at the head.                               | O(1)       |
| `AddLast(item)`         | Inserts at the tail.                               | O(1)       |
| `AddAfter(node, item)`  | Inserts after a specific `LinkedListNode`.         | O(1)       |
| `AddBefore(node, item)` | Inserts before a specific `LinkedListNode`.        | O(1)       |
| `Remove(item)`          | Removes the first occurrence of the value.         | O(n)       |
| `Remove(node)`          | Removes a specific `LinkedListNode`.               | O(1)       |
| `Find(item)`            | Returns the first `LinkedListNode` with the value. | O(n)       |
| `Contains(item)`        | Checks if the value exists.                        | O(n)       |

*Note: `AddAfter` and `Remove(node)` are O(1) because <mark>the node itself holds the pointers to its neighbors</mark>. You never have to search the list to find where to insert or what to update.*

---

## 3. Advantages and Disadvantages

### 3.1 Advantages

- **Dynamic Size:** Grows and shrinks **<mark>automatically</mark>** (though `List<T>` does this too).
- **O(1) Insertion/Deletion in the middle:** If you hold a reference to a `LinkedListNode`, inserting or deleting next to it is O(1). `List<T>` **<mark>requires <u>shifting</u> the entire array</mark>** (O(n)).
- **Memory Allocation:** Allocates memory for nodes **<mark>exactly as needed</mark>**, rather than allocating a large contiguous block.

### 3.2 Disadvantages

- **No Random Access:** You **<mark>cannot say</mark>** `linkedList[5]`. To get to the 6th element, you must walk through the first 5 nodes (O(n)).
- **Memory Overhead:** Every element is wrapped in a `LinkedListNode<T>` object. This object has three fields: `Value`, `Next`, and `Previous`. This **<mark>overhead is <u>massive</u> compared to an array</mark>**.
- **Cache Unfriendliness:** Because nodes are scattered on the heap, iterating a linked list **<mark>causes CPU cache misses</mark>**, making it much slower than iterating a `List<T>` (which is contiguous in memory).

---

## 4. Why Learn This?

As the pasted comment notes, **in real C#, you almost never use `LinkedList<T>` directly.**

The standard library's `Stack<T>`, `Queue<T>`, and `Dictionary<TKey, TValue>` are not built on linked lists. 

- `Stack<T>` and `Queue<T>` are built on **<mark><u>arrays</u></mark>**.
- `Dictionary<TKey, TValue>` is built on **<mark><u>hash tables</u></mark>** (arrays of buckets).

You learn linked lists **<mark>to understand <u>the fundamental trade-offs</u> of memory management and pointers</mark>**. It is the foundation of understanding how structures like a custom LRU (Least Recently Used) cache are built. 

---

📌 **Summary**

| Question            | Answer                                                       |
| ------------------- | ------------------------------------------------------------ |
| Namespace           | `System.Collections.Generic`                                 |
| Type                | Doubly Linked List                                           |
| Access by Index     | Not supported (O(n) to traverse)                             |
| Insert at Head/Tail | O(1)                                                         |
| Insert at Middle    | O(1) (if you have the node reference)                        |
| Memory Overhead     | High (Node object with 2 pointers per element)               |
| Real-world use      | Rare. Usually used for custom data structures or LRU caches. |
