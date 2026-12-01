# Using IsSubsetOf with HashSet

## 1. Basic Example

```csharp
using System;
using System.Collections.Generic;

class Program
{
    static void Main()
    {
        HashSet<int> set1 = new HashSet<int> { 1, 2 };
        HashSet<int> set2 = new HashSet<int> { 1, 2, 3, 4, 5 };

        Console.WriteLine("set1 is a subset of set2: " + set1.IsSubsetOf(set2));
        Console.WriteLine("set2 is a subset of set1: " + set2.IsSubsetOf(set1));

        Console.ReadKey();
    }
}
```

**Output**

```
set1 is a subset of set2: True
set2 is a subset of set1: False
```

`IsSubsetOf` checks if **<mark>every element</mark>** in the current set **<mark><u>exists</u></mark>** in the target collection.

---

## 2. The Three Rules of `IsSubsetOf`

### 2.1 Order is Irrelevant

As the pasted comments debate, **<mark>ordering does not matter</mark>**. `IsSubsetOf` simply checks existence. `{1, 2}` is a subset of `{2, 1, 3}`. The commenter who suggested sorting both sets before comparing was incorrect.

### 2.2 A Set is a Subset of Itself

If `set1` and `set2` contain the exact same elements, `set1.IsSubsetOf(set2)` returns `true`. 
(In mathematics, this is denoted as $A \subseteq B$). **<mark>If you want</mark>** to check if a set is a subset but *not* equal to the other set (a "proper subset", $A \subset B$), you must combine it with `SetEquals`:

```csharp
if (set1.IsSubsetOf(set2) && !set1.SetEquals(set2))
{
    // set1 is a proper subset of set2
}
```

### 2.3 It Works on Any Collection

`IsSubsetOf` does not require the target to be a `HashSet<T>`. **<mark>It accepts any `IEnumerable<T>`</mark>**. 

```csharp
int[] array = { 1, 2, 3, 4, 5 };
bool isSubset = set1.IsSubsetOf(array); // True
```

---

## 3. How It Works Internally (and Complexity)

The pasted comment suggesting a nested loop with a counter is incorrect for a `HashSet`. A nested loop would result in **O(n * m)** time complexity.

**<mark>The actual implementation of `IsSubsetOf` is <u>much faster</u></mark>**:

1. It checks if the current set has more elements than the target collection. If it does, it immediately returns `false`.
2. It loops through the current set and calls `Contains()` on the target collection for each element.

Because `HashSet.Contains` is an O(1) lookup, the entire operation runs in **O(n)** time (where *n* is the number of elements in the smaller set). 

If you were to build it from scratch without using `Contains`, you would still use a `HashSet` internally to store the second collection, rather than using nested loops.

---

📌 **Summary**

| Question                            | Answer                                                        |
| ----------------------------------- | ------------------------------------------------------------- |
| What does `IsSubsetOf` do?          | Checks if all elements of the current set exist in the target |
| Does it care about order?           | No                                                            |
| Is a set a subset of itself?        | Yes (returns `true` if identical)                             |
| Can the target be an Array/List?    | Yes, it accepts any `IEnumerable<T>`                          |
| Complexity                          | O(n) — uses hash lookups internally                           |
| How to check for a "proper subset"? | `set1.IsSubsetOf(set2) && !set1.SetEquals(set2)`              |

---
