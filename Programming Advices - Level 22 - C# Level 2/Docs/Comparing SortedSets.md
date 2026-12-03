# Comparing SortedSets

## 1. Basic Example

```csharp
using System;
using System.Collections.Generic;

class Program
{
    static void Main(string[] args)
    {
        SortedSet<int> set1 = new SortedSet<int>() { 1, 2, 3, 4, 5 };
        SortedSet<int> set2 = new SortedSet<int>() { 3, 4, 5, 6, 7 };

        // Check if set1 is equal to set2
        bool areEqual = set1.SetEquals(set2);
        Console.WriteLine("Are set1 and set2 equal? " + areEqual);

        // Check if set1 is a subset of set2
        bool isSubset = set1.IsSubsetOf(set2);
        Console.WriteLine("Is set1 a subset of set2? " + isSubset);

        // Check if set1 is a superset of set2
        bool isSuperset = set1.IsSupersetOf(set2);
        Console.WriteLine("Is set1 a superset of set2? " + isSuperset);
        
        Console.ReadKey();
    }
}
```

**Output**

```
Are set1 and set2 equal? False
Is set1 a subset of set2? False
Is set1 a superset of set2? False
```

---

## 2. How These Comparisons Work

These methods (`SetEquals`, `IsSubsetOf`, `IsSupersetOf`, `Overlaps`) **<mark>are <u>identical</u> to their `HashSet<T>` counterparts</mark>**. The only difference is internal: `SortedSet<T>` uses the tree structure to optimize some of these checks.

| Method         | What it checks                                                                |
| -------------- | ----------------------------------------------------------------------------- |
| `SetEquals`    | Do both sets contain the exact same unique elements? (Order does not matter). |
| `IsSubsetOf`   | Does `set1` contain only elements that are also in `set2`?                    |
| `IsSupersetOf` | Does `set1` contain every element that is in `set2`?                          |
| `Overlaps`     | Do `set1` and `set2` share at least one common element?                       |

### 2.1 Performance Advantage in SortedSet

While the logic is the same, `SortedSet` **<mark>can optimize</mark>** `IsSubsetOf` and `IsSupersetOf`. Because both sets are sorted trees, **<mark>it can <u>iterate through them in parallel</u></mark>** (similar to merging two sorted arrays). `HashSet`, by contrast, **<mark>has to check <u>every element</u> of one set against the hash table of the other</mark>**. Both are O(n), but `SortedSet` does it with sequential memory access.

---

📌 **Summary**

| Question                                                        | Answer                                                       |
| --------------------------------------------------------------- | ------------------------------------------------------------ |
| Does `SortedSet` have the same comparison methods as `HashSet`? | Yes (`SetEquals`, `IsSubsetOf`, `IsSupersetOf`, `Overlaps`). |
| Does order matter for `SetEquals`?                              | No.                                                          |
| Are these methods mutating?                                     | No, they return `bool`.                                      |
