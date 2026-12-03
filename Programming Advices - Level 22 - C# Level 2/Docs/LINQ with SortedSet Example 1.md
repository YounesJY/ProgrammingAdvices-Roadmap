# LINQ with SortedSet Example 1

## 1. Basic Example

```csharp
using System;
using System.Collections.Generic;
using System.Linq;

class Program
{
    static void Main(string[] args)
    {
        SortedSet<int> sortedSet = new SortedSet<int>() { 1, 2, 3, 4, 5 };

        // Filtering elements greater than 2
        var filteredSet = sortedSet.Where(x => x > 2);
        Console.WriteLine("Filtered Set:");
        foreach (var item in filteredSet)
            Console.Write(item + " ");

        // Sum of all elements
        var sum = sortedSet.Sum();
        Console.WriteLine("Sum of all elements: " + sum);

        // Maximum and minimum elements
        var maxElement = sortedSet.Max();
        var minElement = sortedSet.Min();
        Console.WriteLine("Maximum element: " + maxElement);
        Console.WriteLine("Minimum element: " + minElement);

        // Sorting the set in descending order
        var descendingSet = sortedSet.OrderByDescending(x => x);
        Console.WriteLine("Descending Sorted Set:");
        foreach (var item in descendingSet)
            Console.Write(item + " ");
        
        Console.ReadKey();
    }
}
```

**Output**

```
Filtered Set:
3 4 5 
Sum of all elements: 15
Maximum element: 5
Minimum element: 1
Descending Sorted Set:
5 4 3 2 1 
```

---

## 2. Notes

- **`Where` returns `IEnumerable<T>`.** Just like every other LINQ operator, the result of `.Where()` **<mark>is <u>a deferred sequence</u></mark>**, not a `SortedSet<int>`. If you need a set back, use `.ToHashSet()` or create a new `SortedSet` from the result.
- **`Max()` and `Min()` are O(1) on `SortedSet<T>`.** Because **<mark>the underlying Red-Black tree is <u>already sorted</u></mark>**, the minimum is the leftmost node and the maximum is the rightmost node. However, the LINQ `Min()` and `Max()` methods **<mark><u>do not know this</u></mark>** — **<mark>they <u>iterate</u> the sequence</mark>**. For a `SortedSet`, **<mark>it is <u>faster to use the instance properties</u> `sortedSet.Min` and `sortedSet.Max` (no parentheses)</mark>**.
- **`OrderByDescending` is O(n log n).** Even though the set is already sorted ascending, **<mark>LINQ <u>has no way</u> to know that</mark>**, so it **<mark><u>completely re-sorts</u></mark>** the sequence in descending order.
- **`Sum()` is immediate.** It runs the aggregation at the call site, not on enumeration.
