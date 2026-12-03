# SortedList vs List

## 1. Fundamental Difference

**<mark>They <u>do not</u> solve the same problem.</mark>** 

| Feature                  | `List<T>`                            | `SortedList<TKey, TValue>`                |
| ------------------------ | ------------------------------------ | ----------------------------------------- |
| **Purpose**              | A sequence of items                  | A dictionary (key-value pairs)            |
| **Ordering**             | Insertion order (or manual `Sort()`) | Always sorted by Key                      |
| **Access**               | By integer index (`list[0]`)         | By Key (`list["apple"]`) or integer index |
| **Underlying structure** | Single dynamic array                 | Two parallel sorted arrays (Keys, Values) |
| **Duplicate keys**       | N/A (allows duplicate items)         | Throws `ArgumentException`                |

---

## 2. Performance Comparison

| Operation          | `List<T>`                   | `SortedList<TKey, TValue>`                         |
| ------------------ | --------------------------- | -------------------------------------------------- |
| **Add at end**     | O(1) amortized              | N/A                                                |
| **Add (anywhere)** | O(n) if inserting in middle | **O(n)** (finds spot O(log n), then shifts arrays) |
| **Remove**         | O(n)                        | **O(n)** (shifts arrays)                           |
| **Find by Index**  | O(1)                        | O(1)                                               |
| **Find by Key**    | O(n) (linear search)        | **O(log n)** (binary search)                       |

### 2.1 Why the Course Text is Wrong

The course text claims `SortedList<TKey, TValue>` is *"a combination of an array and a hashtable"*. 

**<mark>This is factually incorrect.</mark>** `SortedList` does not use a hash table at all. It is **<mark>purely <u>backed by two arrays</u></mark>** (one for keys, one for values). 

Because it has no hash table, it does not have O(1) lookups. When you search for a key, it uses **<mark>Binary Search</mark>** on the sorted keys array, which is O(log n). A `Dictionary` uses a hash table and gives O(1) lookups. A `List` requires a linear scan, O(n). 

The confusion likely stems from the non-generic `SortedList` (from .NET 1.0), **<mark>which <u>did internally</u> use a `Hashtable` alongside an array</mark>** for fast lookups. But the modern generic `SortedList<TKey, TValue>` (from .NET 2.0) **<mark><u>abandoned</u> the hash table entirely <u>to save memory</u></mark>**. 

---

## 3. When to Use Which

### Use `List<T>` when:

- You just need an ordered collection of items (not key-value pairs).
- You mostly add to the end and iterate.
- You don't care about sorting automatically.

### Use `SortedList<TKey, TValue>` when:

- You need a dictionary, but you **must have the keys sorted at all times**.
- You need to access elements by integer index as well as by key.
- **Memory is tight:** `SortedList` uses significantly less memory than `Dictionary` because it doesn't maintain hash buckets.
- You read far more often than you insert/remove (since insertion is O(n) due to array shifting).

---

## 4. Code Example

```csharp
using System;
using System.Collections.Generic;

class Program
{
    static void Main()
    {
        // List: Insertion order
        List<string> list = new List<string> { "Banana", "Apple", "Cherry" };
        Console.WriteLine("List:");
        foreach (var item in list) Console.WriteLine(item);

        // SortedList: Automatically sorted by key
        SortedList<string, int> sorted = new SortedList<string, int>();
        sorted.Add("Banana", 2);
        sorted.Add("Apple", 1);
        sorted.Add("Cherry", 3);

        Console.WriteLine("\nSortedList:");
        foreach (var kvp in sorted)
        {
            Console.WriteLine($"{kvp.Key}: {kvp.Value}");
        }
        
        Console.ReadKey();
    }
}
```

**Output**

```
List:
Banana
Apple
Cherry

SortedList:
Apple: 1
Banana: 2
Cherry: 3
```

---

📌 **Summary**

| Question                            | Answer                                                            |
| ----------------------------------- | ----------------------------------------------------------------- |
| Is `SortedList` a `List`?           | No. It is a sorted dictionary.                                    |
| Does `SortedList` use a Hash Table? | No. The generic `SortedList<TKey,TValue>` uses two arrays.        |
| How does it find keys?              | Binary Search (O(log n)).                                         |
| Why is insertion O(n)?              | Because it has to shift elements in the arrays to maintain order. |
| When to use?                        | When you need sorted keys, index access, and low memory usage.    |

---

**Correction Note:** The source text claimed `SortedList<TKey, TValue>` is a combination of an array and a hash table. This is false. The generic version uses two arrays and Binary Search. Only the legacy non-generic `System.Collections.SortedList` used a hybrid approach involving a hash table, which is why the source text (and the argumentative comments) got confused.
