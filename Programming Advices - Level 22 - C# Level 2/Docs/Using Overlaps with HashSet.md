# Using Overlaps with HashSet

## 1. Basic Example

```csharp
using System;
using System.Collections.Generic;

class Program
{
    static void Main()
    {
        HashSet<int> set1 = new HashSet<int> { 1, 2, 3 };
        HashSet<int> set2 = new HashSet<int> { 3, 4, 5 };
        HashSet<int> set3 = new HashSet<int> { 6, 7, 8 };

        Console.WriteLine("set1 overlaps set2: " + set1.Overlaps(set2));
        Console.WriteLine("set1 overlaps set3: " + set1.Overlaps(set3));
        
        Console.ReadKey();
    }
}
```

**Output**

```
set1 overlaps set2: True
set1 overlaps set3: False
```

`Overlaps` returns `true` if the two sets **<mark>share <u>at least</u> one common element</mark>**. It is the "does an intersection exist?" check.

---

## 2. Notes

- **Complexity:** O(n), where *n* is the number of elements in the smaller set. The implementation iterates the smaller set and calls `Contains` on the larger one.
- **Short-circuits:** It returns `true` as soon as it finds the first common element. **<mark>It <u>does not</u> scan the whole set</mark>**.
- **Target type:** Accepts any `IEnumerable<T>`, not just `HashSet<T>`.
- **Not `IntersectWith`:** `IntersectWith` **<mark>mutates the set and produces the full intersection</mark>**. `Overlaps` does not mutate, does not produce a result, **<mark><u>only answers</u> the yes/no question</mark>**.
