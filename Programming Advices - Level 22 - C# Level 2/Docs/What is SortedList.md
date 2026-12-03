# What is SortedList?

## 1. Overview

`SortedList<TKey, TValue>` is a collection that **<mark>stores key-value pairs</mark>**, **<mark><u>automatically sorted</u> by the key</mark>**. 

Despite its name, it is **<mark><u>not a list</u></mark>** in the traditional sense. **<mark>It is <u>a dictionary-like collection</u></mark>** (key-value pairs) that is internally backed by **<mark><u>two sorted arrays</u></mark>**—one for the keys and one for the corresponding values.

It exists in **<mark>two forms</mark>**:

- `System.Collections.Generic.SortedList<TKey, TValue>` (Modern, strongly typed)
- `System.Collections.SortedList` (Legacy, non-generic, uses `object`)

---

## 2. Key Characteristics

- **Automatically Sorted:** Elements are kept sorted by the key at all times.
- **No Hashing:** Unlike `Dictionary`, **<mark>it <u>does not</u> use a hash function</mark>**. It uses **<mark><u>binary search</u></mark>** (`Array.BinarySearch`) to find items.
- **Unique Keys:** Duplicate keys **<mark><u>throw</u></mark>** an `ArgumentException`.
- **Indexable:** Because it is backed by arrays, you can access items by their **<mark>integer index</mark>** (e.g., `sortedList.Keys[0]` or `sortedList.Values[0]`).

---

## 3. Performance (The Critical Difference)

When evaluating `SortedList`, you must be precise about the time complexities. The course text says "Faster for Search", **<mark>which is misleading</mark>** when compared to a `Dictionary` or `HashSet`. 

Here is the exact breakdown:

| Operation              | `Dictionary<TKey,TValue>`           | `SortedList<TKey,TValue>`                        |
| ---------------------- | ----------------------------------- | ------------------------------------------------ |
| **Lookup by Key**      | O(1) average                        | **<mark>O(log n)</mark>** (Binary search)        |
| **Insertion (`Add`)**  | O(1) average                        | **<mark>O(n)</mark>** (Requires shifting arrays) |
| **Removal (`Remove`)** | O(1) average                        | **<mark>O(n)</mark>** (Requires shifting arrays) |
| **Memory**             | Higher (hash buckets, linked lists) | **<mark>Lower</mark>** (just two arrays)         |

### Why is Insertion O(n)?

Because `SortedList` uses arrays, adding a new key requires finding the correct sorted position (O(log n)) and then **<mark><u>shifting</u> all larger elements one slot to the right</mark>** to make room. If you insert at the beginning, every single element in the list moves.

### Why is Lookup O(log n)?

It does not know where the key is in memory. It guesses the middle of the array, compares the key, and cuts the search space in half repeatedly until it finds it.

### The Hash Collision Debate

A pasted comment asks: *"How is it faster than a HashSet if binary search is O(log n) and HashSet is O(1)?"*
The answer is: **<mark>It is not faster.</mark>** The course text is wrong to imply it is faster in general. `Dictionary` and `HashSet` are O(1) *average case*. (Note: A commenter incorrectly **<mark>claimed</mark>** `HashSet` lookup is O(n) on average. The average is O(1); O(n) is the absolute worst-case if every key collides).

---

## 4. The Main Advantage: Memory and Indexing

If `Dictionary` is faster at everything, why use `SortedList`?

1. **Low Memory Footprint:** A `Dictionary` allocates an array of buckets and an array of entries (structs containing hash code, next index, key, and value). **<mark>A `SortedList` just allocates <u>two simple arrays</u></mark>**. It is much lighter in memory.
2. **Index Access:** If you need the 5th item in sorted order, `SortedList` gives it to you instantly via `list.Keys[4]` (O(1)). A `Dictionary` would require sorting it first.
3. **Iteration Performance:** **<mark><u>Iterating</u> a `SortedList` is faster</mark>** because the data is contiguous in memory (**<mark>cache-friendly</mark>**).

---

## 5. Code Example (Indexing)

```csharp
using System;
using System.Collections.Generic;

class Program
{
    static void Main()
    {
        SortedList<string, int> sorted = new SortedList<string, int>();

        sorted.Add("Coconut", 5);
        sorted.Add("Banana", 5);
        sorted.Add("Grapes", 5);
        sorted.Add("Apple", 5);

        // Accessing by index (only possible because it's backed by arrays)
        for (int i = 0; i < sorted.Count; i++)
        {
            Console.WriteLine($"Key: {sorted.Keys[i]}, Value: {sorted.Values[i]}");
        }
        
        Console.ReadKey();
    }
}
```

**Output**

```
Key: Apple, Value: 5
Key: Banana, Value: 5
Key: Coconut, Value: 5
Key: Grapes, Value: 5
```

---

📌 **Summary**

| Question           | Answer                                           |
| ------------------ | ------------------------------------------------ |
| Is it a List?      | No, it's a Dictionary-like key-value collection. |
| How does it sort?  | Automatically, by key.                           |
| Internal structure | Two sorted arrays (Keys and Values).             |
| Lookup             | O(log n) via Binary Search.                      |
| Insert/Remove      | O(n) due to array shifting.                      |
| Advantages         | Low memory usage, index access, fast iteration.  |
| Disadvantages      | Slow insertion/removal compared to `Dictionary`. |

---

**Correction Note:** The course text claims `SortedList` is "Faster for Search". This is false when compared to a `Dictionary` or `HashSet`. It is only faster than a `List`, because a `List` search is O(n) while `SortedList` is O(log n). I corrected this in section 3. Additionally, a commenter incorrectly claimed `HashSet` average lookup is O(n); I corrected that to O(1) average.
