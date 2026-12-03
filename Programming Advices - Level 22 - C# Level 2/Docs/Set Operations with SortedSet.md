# Set Operations with SortedSet

## 1. Overview

All set operations available on `HashSet<T>` (Union, Intersection, Difference, Subset, Superset) **<mark>are also available</mark>** on `SortedSet<T>`. 

**<mark>The key difference</mark>** is that `SortedSet<T>` **<mark><u>maintains</u> the tree structure</mark>**, so the resulting set will always be sorted.

---

## 2. The Two Ways to Perform Set Operations

**<mark>A common trap</mark>** is confusing the mutating instance methods (ending in `With`) with the non-mutating LINQ extension methods.

As the pasted comment correctly points out, you can perform these operations in two ways:

### Way 1: The Mutating Way (Instance Methods)

**<mark>This <u>modifies the set</u> it is called on</mark>**. To avoid modifying the original `set1`, **<mark>you <u>must clone it</u> first</mark>**.

```csharp
SortedSet<int> unionSet = new SortedSet<int>(set1); // Clone
unionSet.UnionWith(set2); // Mutates the clone
// unionSet is now a SortedSet<int>
```

### Way 2: The Non-Mutating Way (LINQ)

**<mark>This <u>creates a brand new sequence</u> <u>without modifying either set</u></mark>**. It returns `IEnumerable<T>`.

```csharp
IEnumerable<int> unionSet = set1.Union(set2);
// set1 and set2 remain unchanged
```

---

## 3. Full Example

```csharp
using System;
using System.Collections.Generic;
using System.Linq;

class Program
{
    static void Main(string[] args)
    {
        SortedSet<int> set1 = new SortedSet<int>() { 1, 2, 3, 4, 5 };
        SortedSet<int> set2 = new SortedSet<int>() { 3, 4, 5, 6, 7 };

        // Union
        SortedSet<int> unionSet = new SortedSet<int>(set1);
        unionSet.UnionWith(set2);
        Console.WriteLine("\nUnion:");
        foreach (int item in unionSet)
            Console.Write(item + " ");

        // Intersection
        SortedSet<int> intersectSet = new SortedSet<int>(set1);
        intersectSet.IntersectWith(set2);
        Console.WriteLine("\nIntersection:");
        foreach (int item in intersectSet)
            Console.Write(item + " ");

        // Difference
        SortedSet<int> differenceSet = new SortedSet<int>(set1);
        differenceSet.ExceptWith(set2);
        Console.WriteLine("\nDifference (set1 - set2):");
        foreach (int item in differenceSet)
            Console.Write(item + " ");

        // Subset and Superset
        Console.WriteLine("\n\nSubset:");
        if (set1.IsSubsetOf(set2))
            Console.WriteLine("Set1 is a subset of Set2");
        else
            Console.WriteLine("Set1 is not a subset of Set2");

        Console.WriteLine("\nSuperset:");
        if (set1.IsSupersetOf(set2))
            Console.WriteLine("Set1 is a superset of Set2");
        else
            Console.WriteLine("Set1 is not a superset of Set2");

        Console.ReadKey();
    }
}
```

**Output**

```
Union:
1 2 3 4 5 6 7 

Intersection:
3 4 5 

Difference (set1 - set2):
1 2 

Subset:
Set1 is not a subset of Set2

Superset:
Set1 is not a superset of Set2
```

---

## 4. The `SymmetricExceptWith` Exception

The comment mentions that **<mark>`SymmetricExceptWith` <u>cannot be done</u> via LINQ</mark>**. 

**<mark>This is <u>correct</u></mark>**. LINQ has `Union()`, `Intersect()`, and `Except()`, but it does **not** have a `SymmetricExcept()`. 

**<mark>To achieve the symmetric difference <u>without mutating</u> the sets</mark>**, **<mark>you <u>must chain</u> LINQ methods</mark>**:

```csharp
// (set1 - set2) U (set2 - set1)
var symmetricDiff = set1.Except(set2).Union(set2.Except(set1));
```

Alternatively, **<mark>use <u>the instance method</u> on <u>a clone</u></mark>**:

```csharp
SortedSet<int> symDiff = new SortedSet<int>(set1);
symDiff.SymmetricExceptWith(set2);
```

---

📌 **Summary**

| Operation      | Mutating Method             | Non-Mutating LINQ                            |
| -------------- | --------------------------- | -------------------------------------------- |
| Union          | `UnionWith(set2)`           | `set1.Union(set2)`                           |
| Intersection   | `IntersectWith(set2)`       | `set1.Intersect(set2)`                       |
| Difference     | `ExceptWith(set2)`          | `set1.Except(set2)`                          |
| Symmetric Diff | `SymmetricExceptWith(set2)` | `set1.Except(set2).Union(set2.Except(set1))` |
| Subset         | `IsSubsetOf(set2)`          | N/A (returns bool)                           |
| Superset       | `IsSupersetOf(set2)`        | N/A (returns bool)                           |
