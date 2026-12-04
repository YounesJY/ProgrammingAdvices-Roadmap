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

> The phrase "iterate through them in parallel" means walking through two collections at the same time using two pointers (or iterators), comparing their current elements step-by-step, rather than checking every item of one set against the other.
>
> Here is the breakdown of why this works for `SortedSet` and not for `HashSet`.
>
> ### 1. The Math (Subset Check)
>
> To check if Set A is a subset of Set B (`A.IsSubsetOf(B)`):
> Every element in A must exist in B.
>
> ### 2. The "Parallel" Algorithm (SortedSet)
>
> Because both `SortedSet` objects are perfectly sorted (using a Red-Black Tree), you can use two pointers/iterators:
>
> 1. Point to the smallest element in A.
> 2. Point to the smallest element in B.
> 3. Compare them:
>    - If A's element is **smaller**, it means A has an element that B doesn't have yet. **Return `false`**.
>    - If A's element **equals** B's element, both are valid. Move both pointers forward.
>    - If A's element is **larger**, it means B is missing this element in its current position. Move B's pointer forward (keeping A's pointer where it is).
> 4. Repeat until A runs out of elements (which means `true`).
>
> This is exactly how you merge two sorted arrays. It runs in **O(n + m)** time, where *n* and *m* are the number of elements in each set. You walk through the tree in sorted order (In-order traversal).
>
> ### 3. Why `HashSet` cannot do this
>
> A `HashSet` does not have a sorted order. The elements are scattered across buckets based on their hash codes.
> You cannot compare two `HashSet` iterators step-by-step because the "next" element in `HashSet` is effectively random compared to the "next" element in another `HashSet`.
>
> Therefore, `HashSet.IsSubsetOf` must do this:
>
> 1. Loop through every element in A.
> 2. Check if A's element exists in B using `B.Contains(x)` (which is a hash lookup).
>
> While this is also **O(n)** time, it uses random memory access (jumping around the hash table) for every single element, whereas `SortedSet` just moves two pointers forward sequentially through memory.

---

📌 **Summary**

| Question                                                        | Answer                                                       |
| --------------------------------------------------------------- | ------------------------------------------------------------ |
| Does `SortedSet` have the same comparison methods as `HashSet`? | Yes (`SetEquals`, `IsSubsetOf`, `IsSupersetOf`, `Overlaps`). |
| Does order matter for `SetEquals`?                              | No.                                                          |
| Are these methods mutating?                                     | No, they return `bool`.                                      |
